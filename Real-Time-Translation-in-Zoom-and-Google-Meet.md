**Use LiveBridge as a live AI interpreter in Zoom, Google Meet and other video calls: speak your language, and the other
participant hears a natural translated voice — with nothing installed on their side.** This page shows the one-time
setup, the meeting-app settings, and how to run a smooth translated call.

---

## The trick: a virtual microphone

LiveBridge does not join your meeting as a bot and does not touch the meeting app's code. Instead, it plays your
translated speech into a **virtual microphone**, and you tell the meeting app to use that as its microphone. To Zoom
or Meet it is just another microphone.

```mermaid
flowchart LR
    mic["Your real microphone"] --> lb["LiveBridge"]
    lb -- "your speech, translated" --> vmic["Virtual microphone<br/>BlackHole 2ch / VB-CABLE"]
    vmic --> app["Zoom · Google Meet · any meeting app"]
    app --> them["Other participant"]
    app -- "their voice (that app only)" --> lb
    lb -- "their speech, translated" --> phones["Your headphones"]
```

For the other direction, LiveBridge captures the audio of the meeting app you select — **only that app, never the
whole system** — translates it and plays it in your headphones with captions.

> Only need captions? **Captions only** mode works without a virtual microphone and without changing anything in the
> meeting app.

---

## 1. One-time setup: install the virtual microphone

| Platform | Install | Then |
|---|---|---|
| **macOS** | `brew install blackhole-2ch` (or the official installer from [existential.audio](https://existential.audio/blackhole/)) | Restart the Mac. *Audio MIDI Setup* should list **BlackHole 2ch** at 48,000 Hz |
| **Windows** | [VB-CABLE](https://vb-audio.com/Cable/) (free). Hearing the meeting app needs Windows 11 or Windows 10 build 20348+ | Restart the PC. It adds **CABLE Input** (LiveBridge plays into it) and **CABLE Output** (the meeting app listens to it) |

BlackHole (GPL-3.0) and VB-CABLE (donationware) are installed separately and are not bundled with LiveBridge.

---

## 2. Point the meeting app at the virtual microphone

| App | Where | Microphone | Speaker |
|---|---|---|---|
| **Zoom Desktop** | Settings → Audio | **BlackHole 2ch** (Windows: **CABLE Output**) | Your headphones |
| **Google Meet** | The call's audio settings in the browser | **BlackHole 2ch** (Windows: **CABLE Output**) | Your headphones |
| **Zoom in a browser** | The call's audio settings in the browser | **BlackHole 2ch** (Windows: **CABLE Output**) | Your headphones |
| **Other apps** | Their audio / device settings | The same virtual microphone | Your headphones |

Any app that lets you choose its microphone can work the same way — for example Microsoft Teams, Discord, Slack
huddles or Telegram Desktop. These have not been tested by the project yet; if you try one,
[tell us how it went](https://github.com/JaysonKhan/livebridge/issues).

> In **Captions only** mode, leave the meeting app's microphone unchanged.

---

## 3. Set up LiveBridge for the call

1. **Put on headphones.**
2. **My language / Their language** — choose from 90 languages (type to filter). The two must differ.
3. **Mode → Bidirectional speech.**
4. **Devices** — your real microphone and your headphones. LiveBridge confirms *Virtual microphone: … found*.
5. **Meeting source** — open the call first, press **Refresh**, then tick the meeting app.
   - In a browser, use a **dedicated browser window** and close other tabs that play sound: capture works per process,
     not per tab. If the source meter stays flat, also tick the browser's *Helper* process.
6. **Connection** — the header chip shows how you are connected. With an account, check that the balance is not empty
   ([Accounts and Top-Up](Accounts-and-Top-Up)). With your own gateway, enter its **Gateway URL** and **Access token**
   (the token from your `.env`); with your own keys there is nothing to enter here.
7. Optional: **Voices** — choose how you sound and how you hear them ([Choosing Voices](Choosing-Voices)).
8. Open **Test your devices**: the microphone meter should move when you talk, the source meter when they talk, and
   **Test headphones** / **Test virtual mic** should be audible where expected.

---

## 4. Consent first — always

When you press **Start session**, LiveBridge shows a disclosure sentence and will not start until you confirm the other
participants were told and agreed. Say it out loud or paste it into the chat — the app has **Copy English** and
**Copy Russian** buttons:

> "I use a live AI interpreter that translates my speech and speaks it in a synthesized voice. May I use it during
> this call?"

> «Я использую ИИ-переводчик в реальном времени: он озвучивает мой перевод синтезированным голосом. Вы не против?»

A capture indicator stays visible for the whole session. Covert use is not supported — by design.

---

## 5. During the call

| Action | How |
|---|---|
| **Speak (push-to-talk)** | Hold **Space** (or the big button), speak, release. The translation goes out when you release |
| **Mute my outgoing speech** | Nothing is sent to the call; anything queued is dropped |
| **Mute incoming audio** | Captions stay, the translated voice in your headphones goes quiet |
| **Panic stop** | **Esc** — drops everything queued, silences the virtual microphone, closes the session |
| **Original-mic bypass** | Your real, untranslated voice goes straight to the call (a large warning banner shows; no server used) |

The screen shows two lanes — **You → them** and **Them → you** — each with the original speech and its translation.
A direction works once its chip reads `OUT: ready` / `IN: ready`. The latency chip shows how long the last turn took,
stage by stage. On an account, a session also ends when the balance runs out, after 10 minutes without speech, or when
the account starts on another device; the app shows a message saying which.

### Tips for a natural conversation

- **Speak in complete thoughts.** Each turn is translated as one unit, which protects negation and meaning. Short,
  complete sentences translate best; isolated single words are a known weak spot.
- **Start with push-to-talk.** It is the most predictable mode. Switch to an automatic mode once you are comfortable.
- **Use headphones and separate rooms.** If both people share a room, both microphones hear both voices.
- **Pause for the translation.** Let the other person hear your translated sentence before you continue.
- **Expect to hear the original too.** The meeting app keeps playing the other person's real voice in your headphones
  alongside the translation.

### Built-in crosstalk filters

- Speech that is already in a lane's target language — usually the other person's voice leaking into your
  microphone — is captioned as *Not translated — already in the target language* and never spoken.
- LiveBridge's own synthesized voice coming back through a microphone is recognised and ignored (*echo*) instead of
  being translated again.

---

## 6. Back to normal

Switch the meeting app's microphone back to your real microphone. LiveBridge never changes your system's default
microphone or speakers, so there is nothing else to restore. If the app is closed or crashes, nothing is written to the
virtual microphone — the other side hears silence, never your untranslated voice.

---

## A note on platforms and Upwork

Follow each platform's rules and the law where you live: tell people an AI interpreter is in use, and remember that
recording and consent laws differ by country. No meeting platform has approved or endorsed this tool. Upwork
pre-contract conversations should stay inside Upwork's own meeting tools; if you start a Zoom call from Upwork
Messages, the Zoom settings above apply. Zoom and Upwork calls have not been formally verified yet.

**Related:** [Getting Started](Getting-Started) · [Accounts and Top-Up](Accounts-and-Top-Up) · [Troubleshooting](Troubleshooting) · [Privacy and Security](Privacy-and-Security)
