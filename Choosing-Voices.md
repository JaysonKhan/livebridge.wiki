**Decide how you sound — and how you hear the other person.** LiveBridge speaks translations in natural ElevenLabs
voices. Pick one for each direction in the app, preview samples first, or use your own voice clone.

---

## Two voices, two directions

| Row in the app | What it is | Who hears it |
|---|---|---|
| **My voice (outgoing)** | The voice your translated speech is spoken in | The other participant, in the call |
| **Their voice (incoming)** | The voice the other person's translated speech is spoken in | You, in your headphones |

A row is switched off when the selected mode speaks nothing in that direction (for example, *My voice* in *Incoming
audio* mode).

## Which voices you can pick depends on how you connect

| Connection | Voices on offer |
|---|---|
| **Account** (Sign in with Google) | Only an **approved list**: the provider's stock voices plus the default voices the service is configured with. Your own clone is not on it |
| **Own API keys** | Every voice of **your own ElevenLabs account** |
| **Own gateway** | Every voice of the gateway's ElevenLabs account (minus any categories the gateway leaves out) |

The choice is **remembered separately for each connection mode**, because each one offers its own list. Switching from
an account to your own keys does not carry the old voice over. See [Accounts and Top-Up](Accounts-and-Top-Up) for the
account side.

## The default voice

Both directions default to **JaysonKhan – Natural Uzbek Voice** (`ehTFHBkERkWR22A3sR8M`): the project author's own
voice, which he published in the ElevenLabs Voice Library. It speaks English, Russian, Uzbek and Turkish.

- In **account** mode the default voice is part of the approved list and works without any ElevenLabs account of your
  own.
- With **your own ElevenLabs account** (own keys or own gateway), Voice Library voices need a **paid ElevenLabs plan**.
- If your account rejects the id, add the voice to *My Voices* from the Voice Library and use the id shown there.

> With the default voice, the other participant hears a voice that is **not yours**. That is why the disclosure
> sentence says "a synthesized voice" — do not present it as your natural voice.

## Choose a voice in the app

1. In the setup column, find the **Voices** group.
2. Press **Change** on a row. LiveBridge opens the voice list for your connection (see the table above).
3. **Search** by name and **filter** by gender, age, accent, language and use.
4. Press ▶ to **listen to a sample** (one plays at a time).
5. Click a voice. Your choice is saved immediately.

Press **Default** to go back to the voice configured on the gateway.

> **Own keys: "Default" may not be a voice of your account.** In own-keys mode **Default** means the gateway's default
> voice, which is not necessarily in *your* ElevenLabs account — your provider may then refuse it and the turn fails
> with `voice_not_found`. In this mode, pick a voice of your own account instead of relying on Default.

### What the voice list needs

- **Account:** nothing more than being signed in.
- **Own keys:** both keys entered; your ElevenLabs key needs the **Voices read** permission (`voices_read`). If
  ElevenLabs refuses the key, the picker says so.
- **Own gateway:** the **access token** (the list is read only when you open a picker — never while you are still
  typing an address), and the gateway's ElevenLabs key needs the **Voices read** permission (`voices_read`).

Without it, the picker says the list is not available and sessions simply keep the configured voices. Nothing blocks
**Start session**.

## Speak in your own voice

This needs your own ElevenLabs account, so use **own keys** or **own gateway** (account mode offers only the approved
list).

1. Create a voice clone of **yourself** in your ElevenLabs account.
2. Either choose it in the app (**My voice → Change**), or, on your own gateway, set its id there:

```dotenv
ELEVENLABS_OWNER_VOICE_ID=<your clone's voice id>
```

Use only voices you are authorised to use. **The other participant's voice is never cloned.**

## Gateway settings for voices

These matter if you run your own gateway (the account list is set by the service).

| Variable | Meaning |
|---|---|
| `ELEVENLABS_OWNER_VOICE_ID` | Voice of your translated speech when none is chosen in the app |
| `ELEVENLABS_INCOMING_VOICE_ID` | Voice of the other participant's translated speech when none is chosen in the app |
| `VOICES_EXCLUDED_CATEGORIES` | Voice categories left out of the picker, comma-separated (e.g. `cloned,generated`). Empty by default |
| `ACCOUNT_VOICE_IDS` | Only for a gateway that serves accounts: the voice ids an account session may choose. The two configured voices are always allowed; while the list is empty the stock voices are allowed too |

The gateway caches the voice list for 10 minutes and serves the last good list if the provider fails later. Library
voices that their owner has switched off are left out automatically.

## When a voice fails

ElevenLabs accepts any voice id when a session opens and refuses it only when a turn is spoken. If that happens,
LiveBridge reports `voice_not_found` at that turn, in words — and still shows the caption and the translation. Choose
another voice or press **Default** (in own-keys mode, another voice of your own account).

**Related:** [Accounts and Top-Up](Accounts-and-Top-Up) · [Configuration Reference](Configuration-Reference) · [Privacy and Security](Privacy-and-Security) · [Realtime Protocol](Realtime-Protocol)
