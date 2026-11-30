**The LiveBridge realtime protocol v1: HTTP endpoints, a 28-byte binary audio frame, JSON control messages, ordering
rules, backpressure and error codes.** Use it to understand the system, write a new client, or debug a session.

Source of truth: [`packages/protocol/src/frame.ts`](https://github.com/JaysonKhan/livebridge/blob/main/packages/protocol/src/frame.ts)
and [`messages.ts`](https://github.com/JaysonKhan/livebridge/blob/main/packages/protocol/src/messages.ts) (TypeScript,
used by the gateway), mirrored in Swift (`FrameCodec.swift`) and C++ (`frame_codec.cpp`). All codecs are tested against
the same byte-exact fixtures in `packages/protocol/fixtures/frames.json` (regenerate with `npm run fixtures`).

---

## Endpoints

| Endpoint | Auth | Purpose |
|---|---|---|
| `GET /healthz` | none | `{"ok":true}` — reveals nothing else |
| `POST /v1/sessions` | depends on the `mode` in the JSON body — see [Session modes](#session-modes) | → `201 {session_id, token, expires_in: 60, ws_path}` (account mode adds `account: {balance_units}`). `400 bad_request`, `429` (`rate_limited`: 20 requests/min per address; `session_limit`: no free slot) |
| `GET /v1/voices` | static token, account access token, or `X-ElevenLabs-Api-Key` — see [Voices](#voices) | → `200 {voices: [{id, name, gender?, age?, accent?, language?, use_case?, description?, category?, preview_url?, previews?}]}`, cached 10 minutes. `429 rate_limited` (shared limit), `502 {"error":"voices_unavailable"}` when the provider refuses and nothing is cached |
| `WSS /v1/realtime` | `Authorization: Bearer <session token>` | One socket per call, both directions multiplexed. The session token is single-use and expires after 60 s |

Tokens always travel in the `Authorization` header, never in the URL. (The one exception is own-keys mode, where the
provider keys are in the request body of `POST /v1/sessions`, never in a URL or a log.)

### Session modes

`POST /v1/sessions` takes an optional JSON body (at most 4 KB). No body means `{"mode":"token"}`.

| `mode` | Credentials | Notes |
|---|---|---|
| `token` | `Authorization: Bearer <GATEWAY_ACCESS_TOKEN>` | The static token of a self-hosted gateway. `401 unauthorized` if wrong, or if the gateway runs with an empty token (token mode off) |
| `account` | `Authorization: Bearer <account access token>` | The gateway asks the LiveBridge site to authorise the token, then reports usage in the background while the session runs. `401 invalid_token`, `402 balance_empty` (nothing left to spend), `503 accounts_unavailable` (this gateway has no accounts configured), `503 billing_unavailable` (the site could not be reached). See [Accounts and Top-Up](Accounts-and-Top-Up) |
| `keys` | `elevenlabs_api_key` and `gemini_api_key` in the body (16–256 printable ASCII characters each) | The caller's own provider keys, kept in memory for that one session. Off unless the gateway sets `MAX_KEYS_SESSIONS` above 0; until then → `429 session_limit` |

An account has at most one live session: starting another one (for example on a second device) ends the older one with
`session_replaced`. The same holds for own-keys sessions from one address: a newer one replaces the older one, so a
dropped connection can come back at once and one caller cannot hold every own-keys slot.

### Voices

`GET /v1/voices` answers by who asks:

- **Static token** (`Authorization: Bearer <GATEWAY_ACCESS_TOKEN>`) — the gateway's ElevenLabs account.
- **Account access token** — only the approved list: the two configured voices, plus either the ids in
  `ACCOUNT_VOICE_IDS` or, while that is empty, the provider's stock voices.
- **`X-ElevenLabs-Api-Key: <key>`** — every voice of that key's own ElevenLabs account. `401 invalid_key` if the key is
  refused; `401 unauthorized` when the gateway has own keys off.

`401 unauthorized` / `invalid_token` for a missing or refused credential.

## Binary audio frame

A 28-byte header in network byte order, followed by PCM signed 16-bit little-endian mono.

| Bytes | Field |
|---|---|
| 0 | version = `1` |
| 1 | kind: `1` capture (client → gateway), `2` synthesized (gateway → client) |
| 2 | direction: `0` out (owner → remote), `1` in (remote → owner) |
| 3 | flags: bit 0 `END_OF_TURN` (last synthesized frame of a turn; payload may be empty). Other bits must be 0 |
| 4–7 | generation, u32 |
| 8–11 | sequence, u32 — strictly increasing per kind + direction within a generation |
| 12–19 | sender's monotonic timestamp in microseconds, u64 (never compared across machines) |
| 20–23 | turn id, u32 (0 for capture) |
| 24–27 | payload size, u32 — must equal the remaining length, be even, and be ≤ 192,000 |
| 28… | PCM |

Capture is always **16 kHz mono in 20 ms frames (640 bytes)**. The synthesized sample rate is announced per direction in
`session.ready`. A frame that fails validation is answered with `bad_frame`; more than 50 invalid frames close the
session.

## JSON control messages

Every message has `"v": 1` and `"type"`.

| Direction | Messages |
|---|---|
| **Client → gateway** | `session.configure`, `capture.start`, `capture.pause`, `capture.stop`, `turn.commit`, `turn.cancel`, `playback.start`, `playback.end`, `ping` |
| **Gateway → client** | `session.ready`, `caption.partial`, `caption.final`, `translation.delta`, `translation.final`, `turn.skipped`, `metrics`, `account.balance`, `error`, `pong` |

- **Languages.** `source_lang` / `target_lang` per direction are codes from the
  [90-language table](Supported-Languages). A direction never translates a language into itself.
- **Voices.** `session.configure` may carry `voices: { out?, in? }`. An id must match `^[A-Za-z0-9]{10,40}$`, otherwise
  the message is refused as `bad_message`. An omitted direction uses the gateway's configured voice. In account mode
  the id must also be on the approved list (see [Voices](#voices)), otherwise `bad_message` and the session stays
  unconfigured.
- **Model and glossary.** `translation_model` must be on the gateway's allowed list (`TRANSLATION_ALLOWED_MODELS`),
  otherwise `bad_message`. `glossary` is an optional list of up to 50 `{source, target}` pairs.
- **Account balance.** `account.balance` (`balance_units`) is sent once right after the first `session.ready` and again
  after every successful usage report. Account mode only.
- **Skipped turns.** `turn.skipped` (`direction`, `turn_id`, `generation`, `reason`) follows a `caption.final` that is
  neither translated nor spoken: `same_language` (already in the target language) or `echo` (the session's own
  synthesized speech came back).

Exact fields: the zod schema `clientMessage` and the `ServerMessage` type in `messages.ts`.

## State and ordering rules

1. The first message must be `session.configure`, sent within 15 seconds of connecting — a socket that does not
   configure in time is closed with `session_expired`, so it cannot hold a session slot. Audio or any other control
   before `session.ready` → `bad_state`. A session is configured once.
2. `session.ready` (which also carries `max_session_seconds`) reports a direction as `ready` only when its provider sessions are really open, and is re-sent
   whenever that changes. `providers.mock: true` means fake providers.
3. Capture frames are accepted only between `capture.start` and `capture.pause`/`stop`, only for the current
   generation, and only with a higher sequence than the last accepted frame. Everything else is counted in
   `metrics.dropped_frames` and never reaches speech-to-text.
4. **Push-to-talk:** `capture.start` → frames → `turn.commit` → `capture.pause`, on one socket — so the commit always
   follows the last frame.
5. **Generation fencing.** The client owns the generation. `turn.cancel` (or `capture.start`) with a higher generation
   cancels everything in flight for that direction; the gateway tags everything later with the new generation, and the
   client drops anything older. Generations never go backwards.
6. **Turn ids** are assigned by the gateway, one per committed transcript, monotonically per direction. A partial caption
   carries the id the next commit will get. An empty commit produces no turn.
7. **Provider completion ≠ playback completion.** `END_OF_TURN` means the gateway has sent all audio;
   `playback.start` / `playback.end` are the client's own observations of its output device.
8. **After a reconnect nothing is replayed:** the client moves both directions to a new generation, clears its queues
   and opens a fresh session.

## Backpressure

| Queue | Bound | On overflow |
|---|---|---|
| Client capture → network | 25 frames (500 ms) in flight | new frames dropped, `capture_backlog` warning |
| Gateway → speech-to-text while (re)connecting | 500 ms | oldest audio dropped, `capture_overflow` error |
| Gateway → client synthesized audio | > 2 s of audio buffered for > 1.5 s | turn aborted, `synthesis_congested` |
| Client playback queue | 30 s per direction | turn cancelled, `playback_overflow` |

## Error codes

| Code | Meaning |
|---|---|
| `bad_message` | A control message failed schema validation |
| `bad_frame` | An audio frame failed validation |
| `bad_state` | A message arrived in the wrong state (e.g. audio before `session.ready`) |
| `unauthorized` | Bad or expired credentials |
| `session_limit` | The gateway's session limit is reached (on the HTTP side this is `429` from `POST /v1/sessions`) |
| `session_expired` | The session reached its maximum length (`MAX_SESSION_MINUTES`). Fatal |
| `capture_overflow` | Audio was dropped while speech-to-text was (re)connecting |
| `synthesis_congested` | Synthesized audio backed up; the turn was aborted |
| `translation_failed` | The translation could not be produced |
| `translation_rejected` | The model's output failed the guard and was not spoken |
| `tts_failed` | Speech synthesis failed |
| `voice_not_found` | A `tts_failed` with a known cause: the account has no usable voice with that id (unknown, or switched off by its owner). The caption and translation are still sent |
| `provider_unavailable` | A provider could not be reached. Fatal for an own-keys session once every direction has given up (a refused key, usually) |
| `balance_exhausted` | Account mode: the balance ran out during the session. Fatal; the last `account.balance` arrives first |
| `billing_unavailable` | Account mode: three usage reports in a row failed, so the session was ended. Fatal |
| `idle_timeout` | No recognised speech in either direction for `IDLE_TIMEOUT_MINUTES` (default 10). Fatal |
| `session_replaced` | The same account (or, for own keys, the same address) started a newer session. Fatal |
| `invalid_token` | Account mode: this device was signed out on the site while its session ran. Fatal; the app refreshes its token and signs out if the site refuses |

`fatal: true` means the gateway closes the socket after the message. The four account/idle codes above, `session_expired`
and `bad_frame` after too many invalid frames are always fatal; the others are not.

**Related:** [How It Works](How-It-Works) · [Gateway Setup and Deployment](Gateway-Setup-and-Deployment)
