**Something not working? Find the symptom below.** Most problems come down to a missing permission, a wrong device
in the meeting app, your account balance, or a provider key — and `npm run probe` diagnoses provider keys on your own
gateway in seconds.

---

## Quick checks first

1. **Which connection are you using?** The header chip shows it: your initial and "≈ N min" for an account, *Own keys*,
   or *Own gateway*. The checks below about the gateway and `npm run probe` apply to *Own gateway* only.
2. **Own gateway: is it running?** `curl -s http://127.0.0.1:8201/healthz` (or your HTTPS address) should print `{"ok":true}`.
3. **Own gateway: do the providers answer?** `npm run probe` tests every call the gateway makes and names the one that fails.
4. **Do the devices work?** Open **Test your devices** in the app: meters should move, test tones should be audible.
5. **Are both lanes ready?** The session chips should read `OUT: ready` / `IN: ready`.

---

## Common problems

| Symptom | Cause and fix |
|---|---|
| **I speak but nothing is translated; the talk panel stays grey** | In **Hold to talk** nothing is sent until you hold **Space** or the panel — it turns teal while you are heard. Prefer not to hold? Switch to **Automatic** above the panel. Grey with a crossed-out microphone means *Mute my outgoing speech* is on |
| **Windows: AirPods / a Bluetooth headset goes silent or sounds like a phone call** | The headset's own microphone is chosen as **Microphone**. Windows then switches the headset to Hands-Free: its stereo output goes silent and the sound drops to phone quality. Choose the laptop's built-in or a USB microphone and keep the headset as **Headphones** — the setup warns about this |
| **The translation plays on the laptop speakers, not in my headphones** | **Headphones** in the setup is not the device the system plays through (for example AirPods connected but the speakers chosen). Pick your headphones there — speakers next to the microphone also cause echo |
| **Balance is empty — top up** / *Your balance is empty. Top up to start.* | Account mode. The balance is zero, so **Start** is blocked, or a running session ended and captions stopped. Open the header chip → **Top up**, pay in the browser, and come back to the app; the balance refreshes when the window is active again. [Accounts and Top-Up](Accounts-and-Top-Up) |
| **The session ended after 10 minutes without speech** (`idle_timeout`) | The gateway ends a session when nobody has spoken on either side for 10 minutes. Press **Start** again |
| **The session continued on another device** (`session_replaced`) | The same account started a session on another computer. An account has one session at a time. Start again here if you want it back; that ends the other one |
| **The service is busy. Try again in a minute** (`session_limit`) | The hosted service is at its session limit right now. Wait a minute and press **Start** again |
| **Billing could not be reached. Try again** (`billing_unavailable`) | The service could not reach its billing. Try again; if it repeats, try later |
| **The code expired** / **Sign-in was declined in the browser** / **Too many attempts** | Sign-in is a short-lived code. Press **Sign in with Google** again and approve in the browser within a few minutes. After many tries in a row, wait a minute |
| **Could not reach the sign-in service / the site** | Check your internet connection. If the browser did not open, use the address the app shows (*Open this address in your browser*) or **Open again** |
| **You were signed out. Sign in again.** | The app could not keep your sign-in. Sign in with Google again |
| **The checkout page could not be opened / Could not load the packages** | Press **Try again**, or later. Packages and prices are on the account page on jaysonkhan.com |
| **Paid, but the balance did not change** | Return to the app window (it refreshes when it becomes active), or reopen **Top up**. If it still shows the old balance, send feedback from the app or open an issue — do not post payment details |
| **macOS asks whether LiveBridge may use its saved token (Keychain)** | After updating the app this is expected, once. Choose **Always Allow** so it does not ask again |
| **The service did not accept the format of your keys** | Own keys mode. Check both keys: press **Change** beside the connection and re-enter them |
| **The gateway rejected the access token** | Own gateway mode. Check the token: press **Change** beside the connection |
| **The voice list shows fewer voices than my ElevenLabs account** | Account mode offers only an approved list. With *Own keys* or *Own gateway* you see the voices of your ElevenLabs account |
| **`MOCK PROVIDERS` banner, placeholder text** | The gateway runs with `PROVIDER_MODE=fake`. Set `real` and add your keys |
| **`OUT: not ready` / `provider_unavailable`** | The gateway could not reach a provider. Own gateway: check `.env` keys, voice ids and your credit balance — `npm run probe` shows the exact reason. Own keys: check your ElevenLabs and Gemini keys and credit. Account: try again in a minute |
| **Start session is disabled** | The reason is written under the button — e.g. *Choose two different languages*, *Enter the access token*, the microphone and virtual microphone are the same device, or the virtual microphone is missing |
| **I see captions but the other person hears nothing** | In the meeting app, the microphone must be **BlackHole 2ch** (Windows: **CABLE Output**) and the mode must be **Bidirectional speech**. Press **Test virtual mic** |
| **The meeting source meter stays flat** | macOS: grant **System Audio Recording** (System Settings → Privacy & Security → Screen & System Audio Recording → *System Audio Recording Only*). Or the wrong process is ticked — for a browser, also tick its *Helper* process. Or the meeting app is not playing anything yet |
| **The microphone meter stays flat** | macOS: grant **Microphone** in Privacy & Security. Windows: turn on *Let desktop apps access your microphone* |
| **Incoming audio not available on Windows** | Per-app capture needs Windows 11 or Windows 10 build 20348+. On older builds, *Captions only* with your own microphone still works |
| **The voice list says it is not available** | The gateway's ElevenLabs key lacks the *voices read* permission (`502 voices_unavailable`). Sessions still use the configured voices |
| **`voice_not_found` during a turn** | The chosen voice is unknown to the ElevenLabs account in use or was switched off by its owner. Pick another voice or press **Default**. Library voices need a paid plan. With *Own keys*, **Default** uses the gateway's default voice, which may not be in your account — pick a voice of your own account |
| **`source_gone`** | The meeting app was closed or stopped playing audio. Restart the session and tick the source again |
| **`device_removed`** | Headphones or microphone were disconnected. LiveBridge does not switch devices on its own — pick the device and restart |
| **"Connection lost — reconnecting"** | The network dropped or the gateway restarted. The app retries up to five times. Anything said during the gap is not resent — repeat it |
| **Choppy or delayed speech** (`capture_backlog`, `synthesis_congested`) | The network is slow. Consider a gateway on a server closer to the providers ([why](Performance-and-Latency#hosted-vs-local-gateway)) |
| **The translation echoes or loops** | Use headphones. Speakers feed the translated voice back into the microphone. Automatic turn modes especially need headphones |
| **The other person's words land in my lane** | You are probably in the same room or on speakers. The crosstalk filter catches speech already in the target language, but test from separate rooms with headphones |
| **I hear the original voice and the translation together** | Expected: the meeting app keeps playing the other person's real voice. Lower the meeting app's volume if you prefer |
| **macOS asks for permissions again after a rebuild** | Ad-hoc signed local builds change signature on each rebuild. Expected |
| **macOS says the app cannot be opened** | It is not notarised. System Settings → Privacy & Security → **Open Anyway** |
| **Starting the app a second time did nothing on Windows** | A second launch brings the running window to the front. Look for it on the taskbar |
| **Windows SmartScreen blocks the installer** | It is not code-signed. **More info → Run anyway** |
| **A technical term is misheard** (e.g. "BLoC" as "Blog") | A known limit of speech recognition; a keyterm list is on the roadmap. Spell or rephrase the term |
| **Very short words are misheard** | Isolated single words are a known weak spot. Speak in complete sentences |
| **`translation_rejected`** | The model's answer failed the safety guard (empty, runaway or structured), so nothing was spoken. Repeat the sentence |
| **The gateway refuses to start** | A setting is missing or malformed — the message names it. `GATEWAY_ACCESS_TOKEN` needs 32+ characters; `STORE_CONTENT` must be `false` |
| **`429` from the gateway** | Own gateway: a session is already active (`MAX_SESSIONS`) or the per-address rate limit (20/min) was hit. On the hosted service it shows as *The service is busy* (`session_limit`) |

---

## Diagnose audio on macOS without the app

The `lbaudio` command-line tool drives the Swift engine directly:

```bash
cd apps/desktop/native/LiveBridgeAudio && swift build
.build/debug/lbaudio devices                          # device list
.build/debug/lbaudio processes                        # processes producing audio
.build/debug/lbaudio mic --seconds 2                  # microphone level
.build/debug/lbaudio tone --uid <UID> --db -20        # test tone on a device
.build/debug/lbaudio tap --pid <PID> --seconds 3      # capture one process (-120 dB = no permission or silence)
.build/debug/lbaudio loopback --uid BlackHole2ch_UID  # write to BlackHole and read it back
.build/debug/lbaudio session --gateway http://127.0.0.1:8201 --token <TOKEN> --turns 3   # end-to-end test
```

## Server-side logs (own gateway)

```bash
./deploy.sh --logs                       # last 80 lines from the server
journalctl -u livebridge-gateway -f      # follow live, on the server
```

Logs contain event names, ids, counts and provider error codes — never transcripts or audio.

---

## Still stuck?

- Read the detailed Uzbek guide: [`docs/setup-guide.md`](https://github.com/JaysonKhan/livebridge/blob/main/docs/setup-guide.md)
- Check the [FAQ](FAQ)
- **Report a problem** from the app (bug icon, top right): it sends your description with a diagnostic log you can
  inspect first — no speech, keys or tokens.
- [Open an issue](https://github.com/JaysonKhan/livebridge/issues) with your platform, mode, the error code and what you
  expected — never paste keys or tokens.
