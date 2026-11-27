**Sign in with Google, use your 5 free minutes, and top up when you need more — no API keys and no gateway to run.**
This page covers signing in, the balance, topping up, what happens when a session ends, and when your own keys or your
own gateway are the better choice. Accounts arrived in version 1.2.0.

---

## Sign in with Google

On the first launch the app shows a start screen with three ways to connect. Choose **Sign in with Google**. This is
a *device sign-in*: the app asks the website to sign you in, so you never type a password into the app.

1. Press **Sign in with Google**. The app shows a short code and opens jaysonkhan.com in your browser.
2. In the browser, sign in with your Google account.
3. **Check that the code on the page matches the code in the app.** If it does not, do not approve it.
4. Press **Connect** on the page. The app signs in and shows the main screen.

If the browser did not open, press **Open again** or open the address the app shows. The code expires after a few
minutes: if the app says *The code expired*, sign in again. If you decline in the browser, the app tells you and you
can try again.

Only Google sign-in exists today. There is no Apple sign-in yet.

---

## The 5 free minutes

A new account starts with **5 free minutes**, given once per Google account and once per device. Use them to check
that LiveBridge works for your language pair and your meeting app. When they are used up, top up to continue.

---

## Your balance

After sign-in, the header shows a chip with the first letter of your e-mail and your balance as **≈ N min**.

- The number is for the **current mode**. A *Captions only* minute uses about a quarter of what a fully voiced
  *Bidirectional speech* minute uses, so the same balance lasts longer in captions-only mode. Change the mode and the
  number changes.
- It is an estimate (note the "≈"): usage is counted from the audio the service recognises and the speech it
  synthesises, and translation is included.
- The balance never goes below zero.

Click the chip for its menu: **Top up**, **Account page**, **Sign out**.

---

## Top up

1. Open the chip menu and choose **Top up** (or press **Top up** on the main screen).
2. The app lists the packages with their minutes and prices. Prices are shown before tax; the checkout page shows the
   total, with tax or VAT added where it applies. Current packages and prices are on your account page.
3. Choose a package. The checkout opens in your browser; you can pay by card or Google Pay.
4. Return to the app. The balance refreshes when the app window becomes active again. If it does not change, reopen
   **Top up** or start a session.

If the packages cannot be loaded or the checkout does not open, press **Try again** or try a little later.

---

## When the balance is empty

With a known empty balance, **Start** is blocked with *Your balance is empty. Top up to start.* If the balance runs
out during a session, the session ends with *Balance is empty — top up* and captions stop. Top up, and **Start**
works again.

---

## Account page

**Account page** in the chip menu opens your account on jaysonkhan.com in the browser. This is where to manage your account and see the current
packages and prices.

---

## Sign out

Choose **Sign out** from the chip menu. The app returns to the start screen and removes the saved sign-in from the
Keychain (macOS) or Credential Manager (Windows). Sign in again at any time with the same Google account.

---

## How a session can end

The app always says why a session ended:

| Message | Meaning and what to do |
|---|---|
| **Balance is empty — top up** | The balance ran out. [Top up](#top-up), then start again |
| **The session ended after 10 minutes without speech** | Nobody spoke on either side for 10 minutes. Press **Start** again |
| **The session continued on another device** | The same account started a session on another computer. An account has one session at a time |
| **The service is busy. Try again in a minute** | The hosted service is at its limit right now. Wait a minute and start again |
| **Billing could not be reached. Try again** | A temporary problem on the service side. Try again |

More fixes are in [Troubleshooting](Troubleshooting).

---

## Account, own keys or own gateway?

| | Account | Own API keys | Own gateway |
|---|---|---|---|
| **Good for** | Starting now, occasional calls | People who already pay ElevenLabs and Gemini | Self-hosters, teams that control where audio goes |
| **You need** | A Google account | An ElevenLabs key and a Gemini key | A gateway you run, with its address and token |
| **Who pays the providers** | The service, from your balance | Your own provider accounts | Your own provider accounts |
| **Voices** | An approved list | Every voice of your ElevenLabs account, including your own clone | Every voice of the gateway's ElevenLabs account |
| **Gateway** | Hosted | Hosted | Yours |

Choose **own keys** if you want to pay the providers directly or use your own voice clone. In own-keys mode the
**Default** voice uses the hosted gateway's default voice, which may not exist in your ElevenLabs account — pick a voice
of your own account in the voice picker.

Choose **your own gateway** if you want everything on infrastructure you control. It needs no account at all. See
[Gateway Setup and Deployment](Gateway-Setup-and-Deployment).

You can switch at any time: the setup panel shows the connection on one line, and **Change** (or **Change connection**)
returns to the start screen. The voice you chose is remembered separately for each connection.

---

## Privacy in short

Audio and text pass through the hosted gateway and are not stored. An account holds your e-mail address, your Google
id, balance entries and usage counters (seconds of audio and characters of text, never what was said). Your own API
keys, if you use them, travel over TLS and stay in the gateway's memory for one session. Details:
[Privacy and Security](Privacy-and-Security).

**Next:** [Getting Started](Getting-Started) · [Choosing Voices](Choosing-Voices) · [FAQ](FAQ)
