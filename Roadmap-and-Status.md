**Where LiveBridge stands today, what has been verified with evidence, what has not, and what comes next.** LiveBridge
is built in the open, and this page is deliberately honest — read it before you rely on the tool for something
important.

Current release: **[1.2.2](https://github.com/JaysonKhan/livebridge/releases/latest)** (2026-11-30), for macOS and
Windows: Sign in with Google, balance and top-up, own API keys, the hosted gateway, problem reports from the app and
the hold / automatic switch during a call. Detailed evidence, commands and results:
[`IMPLEMENTATION_STATUS.md`](https://github.com/JaysonKhan/livebridge/blob/main/IMPLEMENTATION_STATUS.md).

---

## Verified

| What | Evidence |
|---|---|
| Full pipeline on real hardware with real providers | Recorded Uzbek speech → engine → gateway → Scribe → Gemini → Eleven v4 → playback; 24 turns, 0 errors, median 1.35–1.41 s |
| Translated speech through the virtual microphone | BlackHole's microphone side carries exactly the translated speech and is silent when idle (recorded and transcribed) |
| Real Google Meet calls | Used by the author |
| Windows app on a real PC | Installed and run by the author; the C++ core is tested by MSVC in CI on every push |
| Gateway hosted behind HTTPS | Deployed with `./deploy.sh`; hosted latency 0.81 s median vs 1.03 s local |
| Voice choice end to end | The picker lists the voices on offer, samples play, and the gateway speaks with the chosen ids. In 1.2.0 the choice is remembered per connection mode |
| Account mode end to end | 1.2.0 on the hosted gateway: Sign in with Google from the app, a translated session, usage reported every 10 seconds with the balance going down, the checkout page opening, and sign-out |
| Stability | 60-minute soak on fake providers: 1,090 turns, 0 errors, no drift, no memory growth |
| Recovery | Gateway killed mid-session: the app reconnected and did not replay the interrupted turn |
| Prompt-injection resistance | "Ignore all previous instructions…" translated faithfully by both models, not answered |

## Not verified yet

- **Zoom and Upwork calls** have not been tested. No platform has approved this tool.
- **Language pairs other than Uzbek ↔ English and Russian** work, but nobody has measured their speed or quality.
- **Human review of translation quality** at scale (the design asks for ≥ 50 turns per pair, bilingual review).
- **Real human speech at scale** — most measurements used synthetic speech.
- **A 60-minute call on real providers** (cost and session limits on long calls).
- **A real Wi-Fi drop** (reconnect is tested against a gateway restart).
- **The Docker image** has not been built.
- **A real purchase from the app.** The checkout page opens and the site's payment handling was tested in the payment
  provider's sandbox, but no package has been bought and refunded through the app yet.
- **Own API keys end to end.** The mode is built and covered by tests; no own-keys session on the hosted gateway has
  been recorded yet.

## Known limits

| Limit | Effect / workaround |
|---|---|
| Two people in one room | Both microphones hear both voices. Use separate rooms and headphones |
| No automatic echo cancellation | Wear headphones; the echo filter catches LiveBridge's own speech by its text |
| Original audio keeps playing | You hear the other person's real voice and the translation together |
| Browser capture is per process, not per tab | Use a dedicated browser window |
| Push-to-talk is in-app only | The LiveBridge window must be focused for **Space**; speak after pressing |
| Device sample-rate change mid-session | Not detected — restart the session if a device's rate changes |
| Technical terms | e.g. "BLoC" heard as "Blog"; no keyterm list yet |
| Unsigned downloads | Not code-signed or notarised: macOS **Open Anyway** / Windows **Run anyway** on first launch |
| Silent process tap | Without permission, macOS gives no error — the source meter just stays flat |

---

## Roadmap

### Done: sign in and talk — no keys, no gateway to run

The accounts design from November 2026 shipped in **1.2.0**. All four steps are done: voices, the site, the gateway
and the app. The start screen offers three ways to connect:

| Mode | For | How |
|---|---|---|
| **Account** | Most people | Sign in with Google, **5 free minutes**, then buy minute packages from inside the app. The hosted gateway, billed by real usage |
| **Own keys** | People with provider accounts | Enter an ElevenLabs key and a Gemini key in the app — no account and no gateway to run |
| **Own gateway** | Self-hosters | The behaviour of earlier releases, unchanged |

See [Accounts and Top-Up](Accounts-and-Top-Up). The design's red lines still hold: turns must not get slower, keys and
audio must never be stored on the server or logged, and self-hosting must keep working.

### Waiting on something outside the code

- **Sign in with Apple** — waits for an Apple Developer Program membership; accounts are Google-only for now.
- **Code signing and notarisation** — still missing on both platforms: the macOS app is ad-hoc signed and not
  notarised, the Windows installer is not code-signed. Hence **Open Anyway** / **Run anyway** on first launch.

### Also on the list

- A **glossary / keyterm list** for names and technical terms
- **Source-language auto-detection**
- A **caption overlay** window
- **Translated-only monitoring** (hearing only the translation, not the original)
- **Automatic echo detection** for hands-free use without headphones
- **Clause-level streaming** into speech synthesis for even lower latency
- A **budget warning** for provider spend

Not planned for now: mobile apps, team accounts, subscriptions.

---

## Release history

| Version | Highlights |
|---|---|
| **1.2.2** | The app asks again at once when a sign-in refresh is lost on the network, so a weak connection no longer signs you out. On the hosted service: speech is charged only when audio arrives; signing a device out ends its running session; a refused own key ends the session at once; one own-keys session per address; a connection that starts no session within 15 seconds is closed |
| **1.2.1** | **Hold to talk / Automatic** switch during a call, with a live waveform panel; **Report a problem** with a diagnostic log; statistics sharing on by default (numbers only); headphone hints, including Bluetooth headsets on Windows; the macOS app signed with a stable certificate so Keychain access survives updates |
| **1.2.0** | **Start screen** with three ways to connect; **Sign in with Google** and **5 free minutes**; balance chip and **Top up**; **own API keys** mode; the **hosted gateway**; voices chosen per connection mode, with an approved list for accounts; banners for empty balance, idle timeout, a session continued on another device and a busy service. macOS DMG and Windows installer |
| **1.1.0** | **Windows support**: WASAPI engine, per-app capture, VB-CABLE, a per-user installer with the release; a portable C++ engine core; **voice choice** with search, filters and samples; native look per platform (macOS / Windows 11 Fluent); the gateway hosted behind HTTPS |
| **1.0.0** | macOS app **JK - LiveBridge** with its icon and DMG; any pair of 90 languages; crosstalk and echo filters; interface in four languages; conversation export; local analytics; opt-in statistics and feedback; MIT license |

**Want to influence the roadmap?** [Open an issue](https://github.com/JaysonKhan/livebridge/issues), send feedback from
the app, or [sponsor development](https://github.com/sponsors/JaysonKhan).
