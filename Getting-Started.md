**Install LiveBridge on macOS or Windows, connect it and hold your first real-time translated conversation — in about
ten minutes.** The quickest way is to sign in with Google and use your 5 free minutes; no keys and no gateway to run.
If you prefer, you can bring your own API keys or run your own gateway.

---

## What you need

| | Requirement |
|---|---|
| **Mac** | macOS 14.2 or newer (developed on Apple Silicon) |
| **Windows PC** | Windows 10 or 11, 64-bit. Hearing the meeting app (*Incoming audio* and *Bidirectional speech*) needs Windows 11 or Windows 10 build 20348+ |
| **Headphones** | Strongly recommended — speakers feed the translated voice back into your microphone |
| **A way to connect** | One of three: a **Google account** (hosted service, 5 free minutes), your own [ElevenLabs](https://elevenlabs.io) key (speech to text + text to speech) and [Google Gemini](https://ai.google.dev) key, or your own gateway |
| **Own gateway** | *Only if you self-host:* Node.js 22.18 or newer on your computer or a server. The gateway talks to the AI providers and holds the keys |
| **Virtual microphone** | Only for *Bidirectional speech*: [BlackHole 2ch](https://existential.audio/blackhole/) on macOS, [VB-CABLE](https://vb-audio.com/Cable/) on Windows |

> **Why a gateway?** The app does not call the AI providers itself. It talks to a small Node.js gateway, which calls
> ElevenLabs and Gemini on its behalf. With an account or your own keys, the app uses the hosted gateway, so there is
> nothing to run. You can also run a gateway yourself, on your own computer or on a server close to the providers for
> the lowest latency ([0.81 s median](Performance-and-Latency#hosted-vs-local-gateway)).

---

## Step 1 — Install the app

Download the latest build from the **[Releases page](https://github.com/JaysonKhan/livebridge/releases/latest)**.

### macOS

1. Open `JK-LiveBridge-<version>.dmg` and drag **JK - LiveBridge** to *Applications*. The DMG window shows an arrow to
   *Applications* and a reminder about *Open Anyway*.
2. The app is ad-hoc signed and not notarised, so the first launch is blocked. Open
   **System Settings → Privacy & Security** and press **Open Anyway**.
3. The app appears as **JK - LiveBridge** in the Dock, Finder and Spotlight (type "JK").

**Updating from an older version:** download the new DMG and replace the app in *Applications*. Your settings and
saved connection are kept. If macOS asks once whether the app may use its saved token in the Keychain, press
**Always Allow**.

### Windows

1. Run `JK-LiveBridge-<version>-windows-setup.exe`. It installs for your user — no administrator rights needed.
2. The installer is not code-signed, so SmartScreen asks first: **More info → Run anyway**.
3. Start **JK - LiveBridge** from the Start menu. Starting it a second time brings the running window to the front.

**Updating:** run the new installer; it replaces the old version for your user.

---

## Step 2 — Choose how to connect

The first launch opens a start screen with three ways to reach the translation service. Modes, languages and voices
are the same in all of them.

| Way | Choose it when | What you do |
|---|---|---|
| **Sign in with Google** (account) | You want to start now, with no keys | Press **Sign in with Google**. The app shows a short code and opens jaysonkhan.com in your browser. Sign in, check that the code on the page matches the one in the app, and approve. A new account gets **5 free minutes**; after that you top up. [Details →](Accounts-and-Top-Up) |
| **I have my own API keys** | You already pay ElevenLabs and Google Gemini | Enter an ElevenLabs key and a Gemini key. They are saved in the macOS Keychain or Windows Credential Manager and sent to the hosted gateway for one session at a time. Your provider accounts are charged; nothing is taken from an account balance |
| **Own gateway** (under *I have my own API keys*) | You self-host | Enter your gateway address and its access token. See *Step 4* below |

The setup panel shows the current connection on one line. **Change** (or **Change connection**) takes you back to the
start screen. An install that already had a saved gateway token opens straight on the main screen in the own-gateway
way.

> Apple sign-in is not available yet; accounts use Google.

---

## Permissions on first launch

- **macOS** asks for two permissions — allow both: **Microphone**, and **System Audio Recording** (used only for the
  meeting app you select, never the whole system).
- **Windows:** make sure **Settings → Privacy & security → Microphone → Let desktop apps access your microphone** is on.

---

## Step 3 — Your first session

1. Open **JK - LiveBridge** and connect as in Step 2.
2. Set the mode to **Captions only** — the safest way to start, and the cheapest on an account.
3. Press **Start session**. Read the disclosure, tick *The other participants have been informed and agreed*, confirm.
4. Hold **Space** (or the talk panel) and speak — the panel turns teal while your voice is sent. To speak without
   holding anything, switch **Hold to talk | Automatic** above the panel to **Automatic**; it works mid-session.

With an account, the header chip shows your balance as "≈ N min" for the current mode.

---

## Step 4 — Run your own gateway (optional)

Skip this step if you signed in or use your own keys. To self-host, first try the gateway with fake providers. They
return placeholder text and test tones, so you can watch the whole flow work before spending a cent on API calls.

```bash
git clone https://github.com/JaysonKhan/livebridge.git
cd livebridge
npm install
export LB_TOKEN=$(openssl rand -base64 36) && echo "access token: $LB_TOKEN"
PROVIDER_MODE=fake GATEWAY_ACCESS_TOKEN=$LB_TOKEN npm run gateway
```

The gateway now listens on `http://127.0.0.1:8201`. Keep this terminal open and copy the access token it printed.

> **Using the Windows app with a gateway on your Mac?** Start the gateway with `HOST=0.0.0.0` so it listens on your
> network, then enter `http://<your Mac's address>:8201` in the app. For anything beyond your home network, put the
> gateway behind HTTPS — see [Gateway Setup and Deployment](Gateway-Setup-and-Deployment).

In the app, choose **I have my own API keys → Own gateway** on the start screen, enter the gateway address `http://127.0.0.1:8201` and paste
the access token. Set the mode to **Captions only**, press **Start session**, confirm the disclosure and hold **Space**
to speak.

You will see placeholder text under a `MOCK PROVIDERS` banner. That banner means the gateway is in fake mode — it is
not a translation yet. Everything else — capture, transport, captions, controls — is the real thing.

### Turn on real translation

Stop the fake gateway (Ctrl + C) and configure the real providers:

```bash
cp .env.example .env     # then fill in ELEVENLABS_API_KEY, GEMINI_API_KEY and GATEWAY_ACCESS_TOKEN
npm run probe            # checks every provider call the gateway will make
npm run gateway
```

`npm run probe` tells you exactly which call fails and why — a missing permission, a rejected voice id, an
unsupported audio format — before you are in a call.

**Tips for your ElevenLabs key (own keys or own gateway):** use a dedicated key with only *Speech to Text* and *Text to Speech* permissions and
a monthly usage limit. Add *Voices read* (`voices_read`) if you want to pick voices in the app.

---

## Step 5 — Use it in a real call

For two-way speech you need a virtual microphone so your translated voice can reach the meeting app. The full
walkthrough — Zoom, Google Meet, browsers, consent and in-call controls — is here:

**→ [Real-Time Translation in Zoom and Google Meet](Real-Time-Translation-in-Zoom-and-Google-Meet)**

---

## Choose the right mode

| Mode | What you get | Needs |
|---|---|---|
| **Captions only** | Live captions both ways, nothing is spoken | Nothing extra — the safest way to start |
| **Incoming audio** | Captions + the other person's speech translated in your headphones | A meeting source selected |
| **Bidirectional speech** | Everything above + your speech translated and spoken into the call | A virtual microphone |

| Turn mode | When your speech is sent |
|---|---|
| **Push-to-talk** | While you hold the button or **Space**. The most predictable option — recommended to start |
| **Auto: VAD** | When you pause |
| **Auto: turn prediction** | When the speech model predicts you have finished a thought |

Automatic modes keep the microphone open, so wear headphones. You can switch between holding and automatic during a
session with the switch above the talk panel.

---

## Next steps

- [Accounts and Top-Up](Accounts-and-Top-Up) — sign in, balance, top up, sign out
- [Features](Features) — everything LiveBridge can do
- [Supported Languages](Supported-Languages) — all 90 languages and their codes
- [Choosing Voices](Choosing-Voices) — pick how you sound, or use your own voice
- [Troubleshooting](Troubleshooting) — if something does not work
- [O'zbek tilidagi qo'llanma](LiveBridge-Sinxron-Tarjimon) — to'liq o'zbekcha ko'rsatma
