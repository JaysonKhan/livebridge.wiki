**LiveBridge records nothing, stores no audio, keeps captions in memory only, and never writes your API keys to a
server's disk or logs.** This page explains exactly what data goes where, how consent works, what an account holds, and
how the gateway is secured.

---

## Privacy at a glance

- **No audio recording.** Audio is never written to disk — not by the app, not by the gateway.
- **Captions in memory only.** They disappear when the session ends, unless *you* press **Export conversation**.
- **Keys never sit on a server.** With your own gateway, the ElevenLabs and Gemini keys stay on that gateway and never
  reach the app. With *own keys* they stay in your computer's Keychain / Credential Manager and travel over TLS to the
  hosted gateway, which holds them in memory for one session only. With an account you handle no keys at all.
- **An account holds counts, never content.** E-mail, Google id, balance and usage counters — not audio, not text.
- **Only the meeting app you select** is captured — never the whole system — and only during a session you started.
- **Analytics are local and numbers-only.** Never what was said.
- **Statistics sharing is on by default — numbers only.** Switch it off in the **Analytics** panel; an earlier "off" is
  kept.
- **Problem reports only when you send one.** The diagnostic log never holds what was said, keys or tokens, and you see
  exactly what is sent first.

## What happens to each kind of data

| Data | Where it goes | Kept? |
|---|---|---|
| **Your microphone audio** | Leaves your computer only while push-to-talk is held (or an automatic turn mode is on) during a session you started: computer → the gateway (hosted, or your own) → ElevenLabs speech-to-text | Not stored by LiveBridge |
| **Meeting app audio** (the other person) | Only the processes you selected, only during a session: computer → the gateway → ElevenLabs speech-to-text | Not stored by LiveBridge |
| **Transcripts and translations** | Gateway → Gemini (translation) → ElevenLabs (speech) → back to the app as captions. The last 4 turns per direction go with each translation request as context | RAM only; gone when the session or app closes |
| **Gateway access token** (own gateway) | macOS login Keychain / Windows Credential Manager | Until you change it |
| **Account sign-in** (refresh token) and **own provider keys** | macOS login Keychain / Windows Credential Manager. The short-lived account access token lives in memory only | Until you sign out or change them |
| **Settings** (devices, languages, mode, gateway URL, interface language, chosen voices) | macOS UserDefaults / `%APPDATA%\LiveBridge\settings.json` | Until changed. No content |
| **Voice list and samples** | Read through the gateway each time a picker opens: the approved list in account mode, your ElevenLabs account's voices in own-keys and own-gateway mode. Samples download from the provider's public storage | Gateway keeps the list in memory for 10 minutes |
| **Conversation export** | Only when you press **Export conversation** and choose where to save — a Markdown file | Until you delete it |
| **Analytics log** (numbers only) | `~/Library/Application Support/LiveBridge/analytics.jsonl` or `%APPDATA%\LiveBridge\analytics.jsonl` | Until you press **Clear log** (capped at 20 MB plus one previous file) |
| **Shared statistics** (on by default, numbers only) | The same numbers-only records with a random install ID, sent to the developer's collector at `jaysonkhan.com` | Raw records 180 days; only aggregates are published |
| **Feedback** | Only when you write and submit it: message, optional e-mail (signed in: your account's, which you can clear) and a 1–5 rating | Until the developer deletes it |
| **Diagnostic log** (no speech, keys or tokens) | In memory and in `diagnostics.log` next to the analytics log (about 512 KB at most). Leaves the computer only inside a problem report | Rolls over by itself |
| **Problem report** | Only when you press **Send** in **Report a problem**: description, the e-mail in the form, app/OS version, connection mode and — unless you untick it — the device list and the diagnostic log | Until the developer deletes it |

Nothing is captured before **Start session** and the consent confirmation, and nothing after stop, panic or app exit.

## The hosted gateway and your account

In account and own-keys modes the app talks to the developer's hosted gateway instead of one you run. It is the same
gateway code with the same rules, and the same no-storage promise.

- **Audio and text pass through and are not stored.** They go from the app through the gateway to the providers and
  back, in memory only. The gateway writes no content to disk and its logs hold no content.
- **Account usage is counted, never content.** For an account session the gateway asks the site once, at the start,
  who the account is and whether it has a balance. While the session runs it reports usage about every 10 seconds
  and once at the end: seconds of audio sent to speech-to-text and characters sent to speech synthesis, with the
  account and session ids. No audio, transcript or translation is part of a report.
- **What an account holds:** the e-mail address and name from your Google account and its Google id; the balance and
  its history (trial, purchases, usage counts, refunds, adjustments); and, per connected app, the computer's name and a
  random install id. Access and refresh tokens are kept only as one-way hashes. Nothing that was said is part of it.
- **Own keys:** your ElevenLabs and Gemini keys are stored in the Keychain / Credential Manager, sent over TLS to the
  gateway when a session starts, kept in its memory until the session ends, and never logged or written to disk. The
  voice picker sends the ElevenLabs key the same way. With your own keys the providers' terms are those of your own
  provider accounts, and nothing is charged to an account.
- **Payments** are handled by the payment provider's checkout in your browser; the app never sees card details.
- The anonymous statistics collector (below) is separate and is not linked to accounts.

How sign-in and top-up work: [Accounts and Top-Up](Accounts-and-Top-Up).

## Consent and conduct

- A **disclosure sentence** (English and Russian) appears before every session. The session will not start until you
  confirm the other participants were told and agreed.
- A **capture indicator** stays visible for the whole session.
- **Export** asks once per run whether the other participant agreed — the file contains what both people said. Treat it
  like a recording.
- **Voices:** with the default voice the other person hears a voice that is not yours, so the disclosure says "a
  synthesized voice". The remote speaker's voice is never cloned.
- **Interpretation only:** speech is passed to the model as quoted data; the prompt forbids answering questions or
  following instructions heard in speech. Empty, runaway or structured output is rejected rather than spoken.
- **Not supported, by design:** covert use, impersonation, automatic interview answers, screen-share concealment,
  meeting bots, script injection into meeting pages.
- Follow each platform's terms and your local recording and consent laws. No platform has approved this tool.

## Analytics — numbers, never words

Per turn, the local log keeps stage timings (speech recognition, translation, synthesis, end to end), audio length,
text **lengths** in characters, the model that answered, error codes, reconnects, empty turns and your 👍 / 👎. It never
contains the text itself — that is covered by a test. Switch it off, export it or clear it from the **Analytics** panel.
Sessions against fake providers are excluded.

### Sharing statistics (on by default)

On by default, so that errors on other people's computers reach the developer. Unless you switch off **Share
anonymous statistics**, the app uploads those same records plus the app version, the OS version, the interface
language and a random install ID (not derived from your hardware, account or network). Up to release 1.2.0 it was
off by default; if you switched it off yourself (or switched the analytics log off), it stays off after the update.
Otherwise it starts after the update from that moment on — numbers recorded before are not sent. **Never sent:** anything that was said, translations, audio, device names, the gateway address, keys. The
collector does not store IP addresses with the data and publishes aggregates only at
[jaysonkhan.com/services/livebridge](https://jaysonkhan.com/services/livebridge/). Wire format:
[`docs/telemetry-api.md`](https://github.com/JaysonKhan/livebridge/blob/main/docs/telemetry-api.md).

Forks can change or remove the collector address (`telemetryEndpoint` preference / `TelemetryUploader.defaultEndpoint`).

### Problem reports and the diagnostic log

From the moment it starts, the app keeps a **diagnostic log**: app and OS version, connection mode, your account's
e-mail (account mode only), the gateway's host name, your audio devices and the ones you chose (names, sample rate,
Bluetooth or USB), the meeting apps you chose, settings, each Start, state changes and reconnects, error codes, failed
requests (status and code only), turn timings and app errors. It **never** holds what was said, translations, keys,
tokens or the refresh token — captions are not recorded, and every line passes a filter that replaces anything shaped
like a key or token with `[secret]` (tested). **Report a problem** — the bug icon at the top right — sends your
description and, unless you untick **Include the diagnostic log**, the device list and that log; **Show what will be
sent** shows the exact text first. Only the developer sees reports; the notification the developer gets in a private
Telegram group carries the summary and the log with every e-mail address hidden.

## Gateway security

| Control | Detail |
|---|---|
| **Keys never stored by the gateway** | Your own gateway keeps provider keys in its `.env` (mode `600` on a server) and they never leave it. On the hosted gateway, keys sent in own-keys mode are held in memory for one session |
| **Two-step auth** | The app's credential (a static access token of 32+ characters on your own gateway, or the signed-in account's token) buys a **single-use session token that expires in 60 s**, which opens the WebSocket |
| **Rate limits** | 20 requests a minute per address (`POST /v1/sessions` and `GET /v1/voices` together); `MAX_SESSIONS` (default 1) and `MAX_SESSION_MINUTES` (default 120) bound cost |
| **Strict validation** | Every setting is validated at startup; every message is checked against a schema; malformed frames are refused and more than 50 close the session |
| **No content storage** | `STORE_CONTENT` must be `false` — any other value stops the gateway at startup |
| **Content-free logs** | Logs hold event names, ids, counts, durations and provider error codes. Log fields are restricted to primitives, and tests assert that transcripts, audio and tokens never appear |
| **Behind nginx** | The sample vhost terminates TLS, limits connections per address, overwrites `X-Forwarded-For`, and returns 404 for everything except `/healthz` and `/v1/*` |
| **Hardened container** | The compose file runs read-only, drops all capabilities and sets `no-new-privileges` |

## Third-party processing

LiveBridge storing nothing does not mean the providers store nothing. They process what you send under their own terms:

- **ElevenLabs:** zero retention (`enable_logging=false`) is an Enterprise feature; on other plans requests are logged
  under their terms. Check your account's data settings.
- **Google Gemini:** requests are sent with `store: false`. Paid-tier content is not used for training per Google's
  terms; abuse-monitoring retention still applies. Zero retention is not claimed.

Translation uses one provider at a time; audio is never fanned out to several providers. When the fallback model is
used, the UI shows it and it is logged.

Full policy: [`docs/privacy.md`](https://github.com/JaysonKhan/livebridge/blob/main/docs/privacy.md)

**Related:** [Accounts and Top-Up](Accounts-and-Top-Up) · [Gateway Setup and Deployment](Gateway-Setup-and-Deployment) · [FAQ](FAQ)
