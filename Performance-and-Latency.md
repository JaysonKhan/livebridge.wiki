**How fast is LiveBridge? Translated speech starts a median 1.35–1.41 seconds after you stop talking on real
hardware — and 0.81 seconds with the gateway hosted next to the AI providers.** Every number on this page was measured,
and the method is published.

---

## Headline numbers

| What | Result |
|---|---|
| End of speech → translated speech audible (real hardware, real providers, 24 turns) | median **1.35–1.41 s**, slowest 1.81 s |
| Gateway benchmark, first translated audio (120 turns, 0 failed) | p50 **1.33 s**, p95 2.49 s, p99 3.15 s |
| End of speech → first translated audio, **hosted** gateway (6 turns) | median **0.81 s** (1.03 s with the gateway on the same computer) |
| Translation alone | about 0.5–0.65 s |
| Speech synthesis, first audio | about 0.2–0.3 s |
| LiveBridge's own overhead (capture → gateway → playback) | p50 19 ms, p95 27 ms |
| 60-minute stability run (fake providers) | 1,090 turns, 0 errors, no latency drift, no memory growth |
| Panic stop to idle | 87.8 ms (one run) |

The design target was **≤ 1.5 s p50 and ≤ 3 s p95** — met in these runs.

> **Method.** Synthetic speech for Uzbek ↔ English and Russian, real ElevenLabs and Gemini APIs, a MacBook Air M2 in
> Tashkent. Other language pairs work but have not been measured. Full report:
> [`docs/benchmark.md`](https://github.com/JaysonKhan/livebridge/blob/main/docs/benchmark.md).

## Where the time goes

```mermaid
flowchart LR
    a["You stop talking"] -->|"~0.15–0.3 s"| b["Final transcript<br/>(Scribe v3 Live)"]
    b -->|"~0.35–0.65 s"| c["First translated text<br/>(Gemini)"]
    c -->|"~0.08–0.25 s"| d["First synthesized audio<br/>(Eleven v4 Turbo)"]
    d -->|"~20 ms"| e["Audible in the call"]
```

Gateway benchmark, 120 turns, warm sockets:

| Stage | p50 | p95 | Max |
|---|---:|---:|---:|
| **End of speech → first audio** | **1333 ms** | **2490 ms** | 5741 ms |
| Speech to text: commit → committed transcript | 308 ms | 450 ms | 4436 ms |
| Translation: first text | 626 ms | 1377 ms | 2400 ms |
| Translation: complete | 745 ms | 1666 ms | 2573 ms |
| Text to speech: text sent → first audio | 251 ms | 402 ms | 748 ms |

86 of 120 turns were under 1.5 s; 118 of 120 under 3 s; none failed.

### By direction and sentence length

| Direction | p50 | p95 | | Sentence length | p50 | p95 |
|---|---:|---:|---|---|---:|---:|
| uz → en | 1323 | 1831 | | 1 word | 1263 | 2523 |
| uz → ru | 1474 | 2681 | | 5 words | 1302 | 1793 |
| en → uz | 1303 | 1694 | | 15 words | 1311 | 1824 |
| ru → uz | 1277 | 1524 | | 30 words | 1474 | 2989 |

## Hosted vs local gateway

The same six recorded turns (uz → en and en → uz, real providers) were sent through a gateway on the Mac and through
one on a server near the providers:

| | Local gateway | Hosted gateway |
|---|---:|---:|
| **End of speech → first translated audio** (median) | 1029 ms | **809 ms** |
| Per turn | 1004–1267 ms | 731–897 ms |
| Speech to text (median) | 261 ms | 150 ms |
| Translation, first text (median) | 484 ms | 366 ms |
| Text to speech, first audio (median) | 193 ms | 80 ms |

Every hosted turn was faster: the three provider hops leave from the server, a few milliseconds from the providers, and
only the audio crosses the long link. Six turns is a small sample — but the direction is clear.
→ [Deploy your own gateway](Gateway-Setup-and-Deployment)

### Account and own-keys modes

After accounts shipped (2026-11-26), the same fixtures were sent from the Mac to the hosted gateway in each connection
mode:

| | Static token | Account | Own keys |
|---|---:|---:|---:|
| Turns (failed) | 40 (0) | 20 (1) | 10 (0) |
| **End of speech → first translated audio** (median) | **984 ms** | **990 ms** | 798 ms |
| Session creation (median) | 616 ms | 477 ms | 538 ms |

Account mode adds one authorisation call when a session starts and an integer addition per audio frame; usage reports
go out every 10 s in the background and never sit on the audio path. The per-turn medians of token and account mode are
within noise of each other. The own-keys run covered uz → en only, so it is not directly comparable. Small samples:
read them as "no measurable cost", not as exact figures.

## How it got this fast

The first real benchmark was far slower — and the causes were in our code, not the providers':

| Run | Turns | Failed | First audio p50 | p95 |
|---|---:|---:|---:|---:|
| Before: new HTTPS connection per translation, no hedging | 90 | **13** | 1855 ms | 4424 ms |
| After: keep-alive, warm-up at speech start, hedged request | 120 | **0** | 1333 ms | 2490 ms |

What changed:

- **Keep-alive connections.** Node's `fetch` dropped idle connections after 4 s, so every turn paid a fresh TLS
  handshake — about 1 s. The gateway now keeps the connection alive and warms it the moment you start speaking.
- **Hedged requests.** If no translated text has arrived after 1.2 s, a second request on the same model starts, and
  whichever answers first wins. An attempt with no text by 4 s is abandoned.
- **Measured model choice.** Five Gemini models were sampled; `gemini-3.5-flash-lite` was the fastest and most
  available, with `gemini-3.8-flash` as the fallback. A circuit breaker skips a failing model for 60 s.
- **Warm provider sockets.** Speech-to-text and synthesis sockets stay open for the whole session instead of opening
  per turn.
- **Whole-turn synthesis with a reliable end marker.** The provider's end-of-turn marker is used as the real signal,
  so speech is never cut mid-word.

## Measure it yourself

```bash
npm run probe                                            # every provider call, with timings
npm run bench -- --rounds 3 --models gemini-3.5-flash-lite   # the 120-turn benchmark
npm run bench -- --gateway https://bridge.example.com --mode token   # the same fixtures through a running gateway
```

`--mode` is `token`, `account` or `keys`; credentials come from environment variables
([Building from Source](Building-from-Source#the-gateway)).

Inside the app, the session panel shows the latency of the last turn in each direction, broken down by stage, and the
**Analytics** section keeps averages and worst cases over time.

**Related:** [How It Works](How-It-Works) · [Roadmap and Status](Roadmap-and-Status)
