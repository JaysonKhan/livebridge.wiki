**Real-time AI interpretation is useful wherever two people need to talk but do not share a language.** Here is where
LiveBridge fits best — and where it does not.

---

## Freelancers and remote professionals

You can do the work. The call with the client is where the language gets in the way. With LiveBridge you explain your
approach, your estimate and your questions in the language you think in, and the client hears clear speech in theirs.
Their answers come back as captions and audio, so nothing important is missed.

**Good setup:** sign in with Google and try it on your 5 free minutes; *Bidirectional speech*, push-to-talk,
headphones. If you want your own voice clone, connect with your own ElevenLabs key
([Choosing Voices](Choosing-Voices), [Accounts and Top-Up](Accounts-and-Top-Up)).

## Founders and small businesses

Suppliers in one country, customers in another, a partner who prefers their own language. LiveBridge lets you hold the
conversation yourself instead of scheduling an interpreter. You can pay for minutes as you go with an account, use
your own provider keys, or keep everything under your control with your own gateway.

**Good setup:** an account to start; for a team that must control where audio goes, your own
[gateway](Gateway-Setup-and-Deployment) close to the providers.

## Families and friends across languages

Grandparents and grandchildren, in-laws, old friends abroad. The other person installs nothing — they join the call the
way they always do.

**Good setup:** *Bidirectional speech*, and an automatic turn mode once everyone is comfortable.

## Language learners

Captions show both the original speech and its translation, in both directions. That makes LiveBridge a live bilingual
transcript of your own conversations — you can follow along, check what you heard, and export the text to review later
(with the other person's agreement).

**Good setup:** *Captions only* or *Incoming audio*. Captions-only minutes last longer on an account balance
([Accounts and Top-Up](Accounts-and-Top-Up)).

## A safety net when you partly understand

You can follow most of the conversation but want certainty on the details — numbers, names, terms. *Captions only*
gives you a translated transcript of both sides without anything being spoken into the call.

## Developers and researchers

LiveBridge is a clean, documented, heavily tested reference for low-latency speech-to-speech translation: a binary
audio protocol with generation fencing, independent bidirectional pipelines, hedged LLM requests, output guards against
prompt injection, and native audio engines in Swift and C++. See [How It Works](How-It-Works) and
[Realtime Protocol](Realtime-Protocol).

---

## What LiveBridge is *not* for

LiveBridge is designed to be used openly. It deliberately does not support:

- **Covert use** — a session cannot start without confirming the other participants were informed.
- **Impersonation** — with the default voice, the other person hears a voice that is not yours; do not present it as
  your natural voice.
- **Automatic interview answers** — it only interprets. Its prompt forbids answering questions or following
  instructions heard in speech.
- **Meeting bots, screen-share concealment or script injection** into meeting pages.

For confidential conversations, confirm the other side accepts third-party AI processing first. See
[Privacy and Security](Privacy-and-Security).

**Ready to try it?** → [Getting Started](Getting-Started)
