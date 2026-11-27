**Under the hood of a real-time speech-to-speech translator:** a Flutter desktop app, native audio engines in Swift
and C++, and a Node.js gateway that streams audio through ElevenLabs speech-to-text, Google Gemini translation and
ElevenLabs text-to-speech — and back — in roughly one to one and a half seconds.

---

## Three parts

| Part | Technology | Job |
|---|---|---|
| **Desktop app** | Flutter (Dart), Riverpod | Controls, captions, settings, localisation. Sends low-rate commands only — **no audio ever crosses into Dart** |
| **Audio engine** | **Swift** on macOS (Core Audio HAL, process taps) · **C++17** on Windows (WASAPI, per-process loopback) | Captures, resamples, plays; owns the gateway WebSocket |
| **Gateway** | Node.js (`node:http`, `ws`, `zod`), TypeScript run directly | Sessions, the two pipelines, provider adapters, usage reporting. Holds the provider keys; in own-keys mode a caller's keys live in its memory for one session only |

```mermaid
flowchart TB
    subgraph pc["Your computer"]
        mic["Microphone"]
        meeting["Meeting app audio"]
        engine["Audio engine<br/>(Swift on macOS, C++ on Windows)"]
        app["Desktop app<br/>captions and controls"]
        phones["Your headphones"]
        virtual["Virtual microphone<br/>(BlackHole / VB-CABLE)"]
        mic --> engine
        meeting -- "per-app capture" --> engine
        engine --> app
        engine -- "their speech, translated" --> phones
        engine -- "your speech, translated" --> virtual
    end
    gateway["Gateway (Node.js)"]
    stt["ElevenLabs Scribe v3 Live<br/>speech to text"]
    llm["Google Gemini<br/>translation"]
    tts["ElevenLabs Eleven v4 Turbo<br/>text to speech"]
    remote["The call"]
    engine -- "audio" --> gateway
    gateway -- "captions and speech" --> engine
    gateway --> stt
    gateway --> llm
    gateway --> tts
    virtual --> remote
```

## Three ways to connect

The app starts a session by asking a gateway for a short-lived token (`POST /v1/sessions`,
[details](Realtime-Protocol#session-modes)). Who pays for the providers depends on how you connect:

- **Account** — you sign in with Google. The gateway asks the LiveBridge site to authorise your token, runs the session
  on the service's provider keys and reports usage (audio seconds and synthesised characters, never content) every 10
  seconds by default so the balance can be charged. When the balance reaches zero the session ends. See
  [Accounts and Top-Up](Accounts-and-Top-Up).
- **Own API keys** — you give the app an ElevenLabs key and a Gemini key. They travel over TLS to the hosted gateway,
  live in its memory for that one session and pay the providers directly.
- **Own gateway** — you [run the gateway yourself](Gateway-Setup-and-Deployment) and the app connects with its static
  access token. The account settings are not needed.

The pipeline below is the same in all three.

## One turn, step by step

```mermaid
sequenceDiagram
    participant You
    participant Engine as Audio engine
    participant Gateway
    participant STT as Speech to text
    participant LLM as Translation
    participant TTS as Text to speech
    participant Them as Other participant

    You->>Engine: speak
    Engine->>Gateway: 16 kHz audio frames
    Gateway->>STT: audio
    STT-->>Gateway: partial + final transcript
    Gateway->>LLM: transcript + recent context
    LLM-->>Gateway: translation
    Gateway->>TTS: translation
    TTS-->>Gateway: 24 kHz speech
    Gateway-->>Engine: speech frames + captions
    Engine->>Them: plays into the virtual microphone
```

1. **Capture.** The engine reads your microphone straight from the system (Core Audio / WASAPI) and resamples it to
   16 kHz mono. For the other direction it captures **only the meeting app you selected** — on macOS through a
   process tap on a private, tap-only aggregate device; on Windows through per-process loopback (the process and its
   children).
2. **Transport.** Audio travels over one WebSocket as small binary frames (20 ms, 640 bytes), each tagged with its
   direction, a sequence number and a turn id. Control messages are JSON. [Realtime Protocol →](Realtime-Protocol)
3. **Speech to text.** The gateway streams audio to ElevenLabs Scribe v3 Live. Partial transcripts become live
   captions; the final transcript of a turn moves on.
4. **Translation.** The whole turn is translated as one unit by Google Gemini, with the last four turns (up to 600
   characters) as context for names and terminology. The answer is checked before anything is spoken.
5. **Text to speech.** ElevenLabs Eleven v4 Turbo speaks the translation and streams 24 kHz PCM back.
6. **Playback.** Your translated speech goes to the virtual microphone; theirs goes to your headphones.

The two directions are completely separate pipelines that share nothing but the connection.

## Design decisions that matter

### Real-time audio done right

- **Nothing blocking on the audio thread.** HAL IO procs with lock-free single-producer/single-consumer ring buffers;
  no locks, allocation, logging or network on the IO thread. A worker polls every 10 ms.
- **PCM never crosses the Flutter bridge.** The app sends commands and receives captions, state and throttled meters
  only ([bridge contract](https://github.com/JaysonKhan/livebridge/blob/main/docs/bridge-contract.md)).
- **The app's own playback is excluded by construction** from capture, because only selected processes are tapped.
- **A portable C++ core.** The frame codec, ring buffer, JSON, analytics log, session logic, resampler, multi-source
  mixer and telemetry uploader are shared C++17, tested with clang (including address, UB and thread sanitizers) and
  MSVC.

### Translation that stays faithful

- **Whole turns, not fragments.** Translating each committed turn as a unit protects negation ("I do *not* agree") and
  meaning.
- **Prompt-injection resistant.** Speech is untrusted data: it only ever appears JSON-encoded inside the user message.
  The system instruction is built from validated language names alone and tells the model it is "a faithful
  simultaneous interpreter, not a conversation participant".
- **Output guard.** Empty output, runaway output (longer than five times the source or 240 characters, whichever is
  larger) and structured output (a code fence, or text that opens like JSON) are rejected and never spoken. Markdown
  marks are stripped before synthesis so they are not read aloud.
- **Crosstalk detection by the model.** If the speech is already in the target language, the model answers with a
  special mark and the turn is captioned but skipped — speech-to-text cannot do this reliably, because with a forced
  language it reports the forced one.
- **Echo detection.** The session's own synthesized speech coming back is recognised by its text and dropped.
- **Bracket stripping.** `[bracketed]` spans are removed before synthesis, because Eleven v4 reads them as audio tags.

### Fast and resilient

- **Warm sockets** for speech-to-text and synthesis for the whole session; HTTPS keep-alive to Gemini, warmed when
  speech starts.
- **Hedging:** a second translation request if no text arrives within 1.2 s; abandon an attempt at 4 s.
- **Fallback model + circuit breaker:** a failing model is skipped for 60 s.
- **Generation fencing:** cancelling or restarting a direction bumps its generation, and everything older is dropped
  on both sides — no stale audio ever plays after a cancel or reconnect. A transcript that arrives late from a
  cancelled turn is never translated.
- **Bounded queues everywhere,** with explicit errors on overflow ([backpressure table](Realtime-Protocol#backpressure)).
- **Automatic reconnect** (up to five attempts); the interrupted turn is never replayed.
- **Idle timeout:** a session with no recognised speech on either side for 10 minutes (`IDLE_TIMEOUT_MINUTES`) ends
  with `idle_timeout`, so a forgotten session does not keep running.
- **Short-tap padding:** turns shorter than the provider's 0.3 s minimum are padded with silence; an empty press is
  answered locally.

## Repository layout

```text
apps/desktop/                          Flutter app: UI, state, localisation, tests
apps/desktop/native/LiveBridgeAudio/   Swift audio engine for macOS (library + `lbaudio` CLI + tests)
apps/desktop/native/livebridge_core/   portable C++ engine core used by the Windows app (+ tests)
apps/desktop/windows/                  Windows runner: WASAPI audio, per-app capture, installer script
apps/desktop/macos/                    Xcode runner: links the engine, bridges it to Flutter
services/gateway/                      Node.js gateway: sessions, pipelines, provider adapters, probe, benchmark
packages/protocol/                     Wire protocol: binary audio frame, JSON messages, language table
tests/integration/                     Gateway tests against fake providers and local mock provider servers
infra/                                 Dockerfile, compose file, systemd unit, nginx sample
scripts/                               macOS DMG packaging
docs/                                  Setup guide, privacy, benchmark, contracts, deployment
```

**Related:** [Realtime Protocol](Realtime-Protocol) · [Performance and Latency](Performance-and-Latency) · [Building from Source](Building-from-Source)
