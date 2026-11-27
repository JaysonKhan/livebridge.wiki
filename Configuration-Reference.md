**Every LiveBridge gateway setting in one table.** Configuration lives in `.env` (git-ignored) and is validated when
the gateway starts: a missing or malformed value stops it with a clear message. Start from
[`.env.example`](https://github.com/JaysonKhan/livebridge/blob/main/.env.example).

**Self-hosting?** You need the *Server*, *ElevenLabs*, *Translation* and *Limits* settings below. The *Accounts* section
and the account-related limits belong to the hosted service; leave them empty and ignore them.

---

## Server

| Variable | Default | Meaning |
|---|---|---|
| `HOST` | `127.0.0.1` | Address to listen on. Use `0.0.0.0` to accept connections from your network |
| `PORT` | `8201` | Gateway port |
| `PROVIDER_MODE` | `real` | `real` = ElevenLabs + Gemini. `fake` = deterministic placeholder text and test tones (no keys needed, not a translation) |
| `GATEWAY_ACCESS_TOKEN` | *(empty)* | Long-lived client credential for a self-hosted gateway, **at least 32 characters**. Generate with `openssl rand -base64 36`. The app keeps it in the macOS Keychain or Windows Credential Manager. Empty switches token mode off (accounts and own keys, when enabled, still work) — so for a self-hosted gateway, set it |

## Accounts — hosted service only

Accounts are on only when **both** `SITE_SOCKET_PATH` and `LIVEBRIDGE_GATEWAY_SECRET` are set. Until then an account
session request gets `503 accounts_unavailable`. Self-hosters can leave all of these empty.

| Variable | Default | Meaning |
|---|---|---|
| `SITE_SOCKET_PATH` | *(empty)* | Local socket of the LiveBridge site, which authorises account tokens and charges usage. Empty = accounts off |
| `SITE_HOST` | `jaysonkhan.com` | Host header the gateway sends to the site |
| `LIVEBRIDGE_GATEWAY_SECRET` | *(empty)* | Shared secret that signs the gateway's calls to the site. At least 32 characters, or empty (accounts off) |
| `ACCOUNT_VOICE_IDS` | *(empty)* | Comma-separated voice ids an account session may use. Empty = the provider's stock voices. The two configured voices below are always allowed |

## ElevenLabs — speech to text and speech synthesis

| Variable | Default | Meaning |
|---|---|---|
| `ELEVENLABS_API_KEY` | — (required when `PROVIDER_MODE=real`) | Use a dedicated key with only *Speech to Text* + *Text to Speech* permissions and a monthly usage limit. Add `voices_read` to let the app list voices |
| `ELEVENLABS_OWNER_VOICE_ID` | `ehTFHBkERkWR22A3sR8M` | Voice of your translated speech (what the other participant hears) when none is chosen in the app. The default is the project author's own published voice; it may not exist in your ElevenLabs account — see [Choosing Voices](Choosing-Voices) |
| `ELEVENLABS_INCOMING_VOICE_ID` | `ehTFHBkERkWR22A3sR8M` | Voice of the other participant's translated speech (what you hear). May be the same voice. Never clone the remote participant |
| `VOICES_EXCLUDED_CATEGORIES` | *(empty)* | Voice categories left out of the app's picker, comma-separated (e.g. `cloned,generated`) |
| `ELEVENLABS_BASE_URL` | `https://api.elevenlabs.io` | Optional regional host, e.g. `https://api.eu.residency.elevenlabs.io` |
| `STT_MODEL` | `scribe_v3_live` | Realtime speech-to-text model |
| `STT_VAD_SILENCE_SECS` | `0.6` | Silence that ends a turn in *Auto: VAD* mode (0.192–3) |
| `TTS_MODEL` | `eleven_v4_turbo` | Speech synthesis model |
| `TTS_OUTPUT_FORMAT` | `pcm_24000` | Raw PCM only (`pcm_<rate>`). Run `npm run probe` to confirm which rates your plan accepts |

## Translation — Google Gemini

| Variable | Default | Meaning |
|---|---|---|
| `TRANSLATION_PROVIDER` | `gemini` | The only supported provider today |
| `GEMINI_API_KEY` | — (required when `PROVIDER_MODE=real`) | Your Gemini API key |
| `GEMINI_BASE_URL` | `https://generativelanguage.googleapis.com/v1beta` | API base URL |
| `TRANSLATION_MODEL` | `gemini-3.5-flash-lite` | Primary model — chosen by measurement as the fastest and most available |
| `TRANSLATION_FALLBACK_MODEL` | `gemini-3.8-flash` | Used when the primary fails. Same provider and privacy terms. Empty disables fallback |
| `TRANSLATION_ALLOWED_MODELS` | *(empty)* | Comma-separated models the app may select. Empty = primary + fallback |
| `TRANSLATION_THINKING_LEVEL` | `low` | `minimal`, `low`, `medium` or `high` |
| `TRANSLATION_TIMEOUT_MS` | `8000` | Overall timeout for a translation |
| `TRANSLATION_HEDGE_AFTER_MS` | `1200` | No translated text by then → start a second request in parallel and use whichever answers first (`0` = off) |
| `TRANSLATION_FIRST_TOKEN_TIMEOUT_MS` | `4000` | An attempt with no translated text by then is abandoned |

## Limits

| Variable | Default | Meaning |
|---|---|---|
| `MAX_SESSIONS` | `1` | Concurrent sessions, all modes together. A second client gets HTTP `429 session_limit` |
| `MAX_SESSION_MINUTES` | `120` | Maximum length of one session; then `session_expired` |
| `IDLE_TIMEOUT_MINUTES` | `10` | No recognised speech in either direction for this long ends the session (`idle_timeout`). `0` = off |
| `MAX_KEYS_SESSIONS` | `0` (off) | Cap on own-keys sessions, where callers bring their own ElevenLabs and Gemini keys. `0` or empty = own keys off. Set it only if you want others to use your gateway with their keys |
| `MAX_ACCOUNT_SESSIONS` | *(empty)* = `MAX_SESSIONS` | Hosted service: cap on account sessions |
| `PAID_RESERVED_SESSIONS` | `0` | Hosted service: slots held back for accounts that have bought minutes; a trial-only account is refused once no more than this many are free |
| `USAGE_REPORT_SECONDS` | `10` | Hosted service: how often an account session reports usage to the site (2–60) |
| `STORE_CONTENT` | `false` | Content persistence is not implemented — any other value is refused at startup |

## Deployment helper

| Variable | Meaning |
|---|---|
| `LIVEBRIDGE_SSH_HOST` | SSH host or alias used by `./deploy.sh` ([deployment](Gateway-Setup-and-Deployment#every-later-deploy)) |

## App-side settings

These are set in the desktop app, not in `.env`:

| Setting | Where it is stored |
|---|---|
| Gateway URL, devices, languages, mode, turn mode, interface language, chosen voices (remembered per connection mode) | macOS UserDefaults / `%APPDATA%\LiveBridge\settings.json` |
| Access token (own gateway), account sign-in token, own ElevenLabs and Gemini keys | macOS Keychain / Windows Credential Manager |
| Translation model (optional) | Must be one the gateway allows (`TRANSLATION_ALLOWED_MODELS`) |
| Statistics collector address (`telemetryEndpoint`) | A preference forks can change or remove |

## A minimal working `.env`

```dotenv
GATEWAY_ACCESS_TOKEN=<openssl rand -base64 36>
ELEVENLABS_API_KEY=<your key>
GEMINI_API_KEY=<your key>
```

Everything else has a sensible default. Never commit real values.

**Related:** [Gateway Setup and Deployment](Gateway-Setup-and-Deployment) · [Choosing Voices](Choosing-Voices)
