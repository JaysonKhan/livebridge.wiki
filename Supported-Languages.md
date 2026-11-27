**LiveBridge translates speech between any two of 90 languages in real time — from Uzbek, English and Russian to
Arabic, Mandarin Chinese, Spanish, Hindi, Turkish, Japanese, Swahili and many more.** Each side of the conversation is
chosen independently, which gives more than 4,000 possible language pairs.

---

## How the list was chosen

The list is every language that **ElevenLabs Eleven v4** can speak *and* that **realtime speech-to-text** can recognise:
the documented Eleven v4 list of 91 languages, minus Kamba, which the realtime recogniser does not accept. Every code
was checked live against the providers.

- **Default pair:** Uzbek ↔ English.
- **Any pair works:** pick *My language* and *Their language* from two lists (type to filter). They must be different.
- **No language is special** in the protocol: a direction simply never translates a language into itself.
- **Same list in every connection mode** — account, own API keys or own gateway (see [Accounts and Top-Up](Accounts-and-Top-Up)
  for the connection modes).

## All 90 languages

| Language | Code | Language | Code | Language | Code |
|---|---|---|---|---|---|
| Afrikaans | `af` | Hausa | `ha` | Odia | `or` |
| Amharic | `am` | Hebrew | `he` | Pashto | `ps` |
| Arabic | `ar` | Hindi | `hi` | Persian | `fa` |
| Armenian | `hy` | Hungarian | `hu` | Polish | `pl` |
| Assamese | `as` | Icelandic | `is` | Portuguese | `pt` |
| Asturian | `ast` | Indonesian | `id` | Punjabi | `pa` |
| Azerbaijani | `az` | Italian | `it` | Romanian | `ro` |
| Belarusian | `be` | Japanese | `ja` | Russian | `ru` |
| Bengali | `bn` | Javanese | `jv` | Serbian | `sr` |
| Bosnian | `bs` | Kannada | `kn` | Shona | `sn` |
| Bulgarian | `bg` | Kazakh | `kk` | Sindhi | `sd` |
| Burmese | `my` | Korean | `ko` | Slovak | `sk` |
| Cantonese | `yue` | Kyrgyz | `ky` | Slovenian | `sl` |
| Catalan | `ca` | Lao | `lo` | Somali | `so` |
| Cebuano | `ceb` | Latvian | `lv` | Sorani Kurdish | `ckb` |
| Croatian | `hr` | Lingala | `ln` | Spanish | `es` |
| Czech | `cs` | Lithuanian | `lt` | Swahili | `sw` |
| Danish | `da` | Luganda | `lg` | Swedish | `sv` |
| Dutch | `nl` | Luxembourgish | `lb` | Tajik | `tg` |
| English | `en` | Macedonian | `mk` | Tamil | `ta` |
| Estonian | `et` | Malay | `ms` | Telugu | `te` |
| Filipino | `fil` | Malayalam | `ml` | Thai | `th` |
| Finnish | `fi` | Maltese | `mt` | Turkish | `tr` |
| French | `fr` | Mandarin Chinese | `zh` | Ukrainian | `uk` |
| Fula | `ff` | Māori | `mi` | Urdu | `ur` |
| Galician | `gl` | Marathi | `mr` | Uzbek | `uz` |
| Georgian | `ka` | Mongolian | `mn` | Vietnamese | `vi` |
| German | `de` | Nepali | `ne` | Welsh | `cy` |
| Greek | `el` | Norwegian | `no` | Wolof | `wo` |
| Gujarati | `gu` | Occitan | `oc` | Zulu | `zu` |

Codes are what Eleven v4's `language_code` takes: ISO 639-1, or ISO 639-3 where there is none. Fula and Lingala use
the ISO 639-3 code on the speech-to-text side; the gateway handles that for you. The source of truth is
[`packages/protocol/src/languages.ts`](https://github.com/JaysonKhan/livebridge/blob/main/packages/protocol/src/languages.ts),
and the app's list is tested against the same table.

## Popular pairs

Some of the conversations LiveBridge is built for:

- **Uzbek ↔ English**, **Uzbek ↔ Russian** — the measured pairs
- **Uzbek ↔ Turkish**, **Russian ↔ English**, **Kazakh ↔ English**, **Kyrgyz ↔ Russian**, **Tajik ↔ English**
- **Arabic ↔ English**, **Persian ↔ English**, **Turkish ↔ German**
- **Spanish ↔ English**, **Portuguese ↔ English**, **French ↔ English**
- **Mandarin Chinese ↔ English**, **Japanese ↔ English**, **Korean ↔ English**, **Hindi ↔ English**

## What is measured — and what is not

| | Status |
|---|---|
| **Uzbek ↔ English, Uzbek ↔ Russian** | Speed and recognition measured (synthetic speech, real providers). See [Performance and Latency](Performance-and-Latency) |
| **Every other pair** | Works — but speed and quality have not been measured yet. Try it with someone you trust first |
| **Uzbek output** | Always written in Latin script |
| **Consent sentence** | Available in English and Russian |

**Help measure your language.** If you use LiveBridge with another pair, rate translations with 👍 / 👎 in the app and
send feedback — or [open an issue](https://github.com/JaysonKhan/livebridge/issues) with what worked and what did not.

## Interface languages

The app's own interface is available in **Uzbek, Russian, Turkish and English**. This only changes the app's labels —
your translation languages stay whatever you chose.

**Related:** [Features](Features) · [Choosing Voices](Choosing-Voices) · [FAQ](FAQ)
