<p align="center">
  <img src="https://raw.githubusercontent.com/JaysonKhan/livebridge/main/docs/assets/logo.png" width="120" alt="LiveBridge AI — real-time AI speech interpreter logo">
</p>

<h1 align="center">LiveBridge AI</h1>

<p align="center">
  <b>Speak your language. Be heard in theirs.</b><br>
  The open-source, real-time AI speech interpreter for Zoom, Google Meet and any video call — on macOS and Windows.
</p>

<p align="center">
  <a href="https://github.com/JaysonKhan/livebridge/releases/latest"><img src="https://img.shields.io/github/v/release/JaysonKhan/livebridge?label=download" alt="Download the latest release"></a>
  <a href="https://github.com/JaysonKhan/livebridge/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/platform-macOS%2014.2%2B-black?logo=apple" alt="macOS 14.2 or newer">
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11-0078D4?logo=windows" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/languages-90-blue" alt="90 languages">
  <a href="https://github.com/JaysonKhan/livebridge/stargazers"><img src="https://img.shields.io/github/stars/JaysonKhan/livebridge?style=social" alt="GitHub stars"></a>
</p>

<p align="center">
  <a href="https://github.com/JaysonKhan/livebridge/releases/latest"><b>Download</b></a> ·
  <a href="Getting-Started"><b>Get started in 10 minutes</b></a> ·
  <a href="How-It-Works">How it works</a> ·
  <a href="FAQ">FAQ</a> ·
  <a href="LiveBridge-Sinxron-Tarjimon">O'zbek tilida</a>
</p>

---

## The language barrier, gone in 1.4 seconds

You know exactly what you want to say. The only thing in the way is the language.

**LiveBridge removes it.** You talk naturally in your own language. About **1.4 seconds** after you finish, the other
person hears you in *their* language — in a natural synthesized voice, through the meeting app they already use.
Their reply comes back to you as **live captions and speech in your language**.

They install nothing. No bot joins the call. To Zoom or Google Meet, LiveBridge is simply a microphone.

> **Pick any two of 90 languages** — Uzbek, English, Russian, Turkish, Arabic, Chinese, Spanish, Hindi, German,
> Japanese and 80 more. That is more than 4,000 possible language pairs from one free, open-source app.

## Why people choose LiveBridge

| | |
|---|---|
| **Two-way, not just captions** | Your speech is translated and *spoken* into the call; theirs is translated and played in your headphones. Both sides also appear as live captions. |
| **Fast enough for real conversation** | Median **1.35–1.41 s** from the end of your sentence to translated audio on real hardware — and **0.81 s** with the gateway hosted next to the AI providers. [See the measurements →](Performance-and-Latency) |
| **Works with the apps you already use** | Zoom, Google Meet, and any meeting app that lets you choose a microphone. The other participant needs nothing. |
| **Your voice, your choice** | Choose the voice you are heard in and the voice you hear them in — search, filter and preview samples, or use your own voice clone. [Choosing voices →](Choosing-Voices) |
| **Private by design** | No audio is recorded. Captions live in memory only. With an account you hold no provider keys at all; with your own keys, they stay in your system keychain. [Privacy →](Privacy-and-Security) |
| **Honest by design** | A session cannot start until you confirm the other participants know an AI interpreter is in use. |
| **Three ways to connect** | Sign in with Google and use the hosted service (**5 free minutes**, then you top up), bring your own ElevenLabs and Gemini keys, or run your own gateway. [Accounts and Top-Up →](Accounts-and-Top-Up) |
| **Open source** | The app and gateway are MIT licensed. Read every line and self-host the backend if you like. |

## How it works in one picture

```mermaid
flowchart LR
    you["🎙️ You speak<br/>(your language)"] --> engine["LiveBridge<br/>audio engine"]
    engine --> gw["Gateway"]
    gw --> stt["Speech to text<br/>ElevenLabs Scribe"]
    stt --> tr["Translation<br/>Google Gemini"]
    tr --> tts["Text to speech<br/>ElevenLabs Eleven v4"]
    tts --> gw
    gw --> engine
    engine --> vmic["Virtual microphone"]
    vmic --> call["📞 They hear you<br/>(their language)"]
```

The same pipeline runs in reverse for the other person: their voice is captured from the meeting app only — never the
whole system — translated, and played in your headphones with captions. Both directions run independently, so one side
being busy never delays the other. [Full architecture →](How-It-Works)

## Who it is for

- **Freelancers and remote professionals** who meet clients in a language they do not speak fluently.
- **Founders and small businesses** working with partners, suppliers and customers abroad.
- **Families and friends** separated by language as well as distance.
- **Developers** who want a clean, well-tested reference for low-latency speech-to-speech translation.

[Explore use cases →](Use-Cases)

## Get started

1. **Download the app** for [macOS (DMG) or Windows (installer)](https://github.com/JaysonKhan/livebridge/releases/latest).
2. **Choose how to connect** on the start screen: **Sign in with Google** (5 free minutes, no keys), **I have my own
   API keys**, or your own gateway.
3. **Start a session**, tell the other participant an AI interpreter is in use, and talk.

👉 **[Step-by-step Getting Started guide](Getting-Started)** · **[Accounts and Top-Up](Accounts-and-Top-Up)** · **[Set it up in Zoom and Google Meet](Real-Time-Translation-in-Zoom-and-Google-Meet)**

## Honest status

LiveBridge is a working tool, built in the open and used by its author in real Google Meet calls. The full pipeline is
verified end to end on real hardware with the real AI providers, and the Windows app runs on a real PC. Speed and
quality are measured for Uzbek ↔ English and Russian; other language pairs work but have not been benchmarked yet.
Zoom has not been formally tested. Sign in with Google, balance and top-up are new in 1.2.0. Read [Roadmap and Status](Roadmap-and-Status) before you rely on it for something
important.

## Wiki map

| Start here | Product | Self-hosting | Developers | Help |
|---|---|---|---|---|
| [Getting Started](Getting-Started) | [Features](Features) | [Gateway Setup and Deployment](Gateway-Setup-and-Deployment) | [How It Works](How-It-Works) | [Troubleshooting](Troubleshooting) |
| [Accounts and Top-Up](Accounts-and-Top-Up) | [Supported Languages](Supported-Languages) | [Configuration Reference](Configuration-Reference) | [Realtime Protocol](Realtime-Protocol) | [FAQ](FAQ) |
| [Zoom and Google Meet](Real-Time-Translation-in-Zoom-and-Google-Meet) | [Choosing Voices](Choosing-Voices) | | [Building from Source](Building-from-Source) | [Roadmap and Status](Roadmap-and-Status) |
| [Use Cases](Use-Cases) | [Performance and Latency](Performance-and-Latency) | | [Contributing](Contributing) | |
| [O'zbek tilida](LiveBridge-Sinxron-Tarjimon) | [Privacy and Security](Privacy-and-Security) | | | |

## Help LiveBridge grow

LiveBridge is free and built by one developer. Three things make a real difference:

- ⭐ **[Star the repository](https://github.com/JaysonKhan/livebridge)** — it helps other people find it.
- 💬 **Tell us what works and what does not** through the feedback form inside the app, or [open an issue](https://github.com/JaysonKhan/livebridge/issues).
- ❤️ **[Sponsor development on GitHub](https://github.com/sponsors/JaysonKhan)**.

<p align="center"><sub>Created by <a href="https://jaysonkhan.com">jaysonkhan.com</a> · <a href="https://jaysonkhan.com/services/livebridge/">jaysonkhan.com/services/livebridge</a></sub></p>
