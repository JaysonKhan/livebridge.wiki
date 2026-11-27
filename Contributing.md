**LiveBridge is free, open source and built in the open — and you can help it reach more languages, more meeting apps
and more people.** You do not need to write code to make a real difference.

---

## Ways to help (no code needed)

### Test your language pair

Speed and quality are measured for Uzbek ↔ English and Russian only. If you speak another of the
[90 supported languages](Supported-Languages), you can be the first to measure it:

1. Hold a short call with someone you trust, in your pair.
2. Rate translations with 👍 / 👎 in the app.
3. Send what you found through **Send feedback** in the app, or [open an issue](https://github.com/JaysonKhan/livebridge/issues)
   with the pair, the mode, and examples of what went well or wrong.

### Test a meeting app

Google Meet is verified in real calls. **Zoom, Microsoft Teams, Discord, Slack huddles, Telegram Desktop** and others are
not yet. A short report — app, platform, mode, what worked — is valuable.

### Review the interface translations

The app's interface exists in Uzbek, Russian, Turkish and English, but the translations have not been reviewed by
native speakers. Corrections to the `.arb` files in
[`apps/desktop/lib/l10n/`](https://github.com/JaysonKhan/livebridge/tree/main/apps/desktop/lib/l10n) are welcome.

### Share anonymous statistics

Switch on **Share anonymous statistics** in the Analytics panel. Numbers only — never what was said — and it helps
compare latency and errors across installs. [What is shared →](Privacy-and-Security#sharing-statistics-opt-in)

### Spread the word

⭐ [Star the repository](https://github.com/JaysonKhan/livebridge), and tell someone who needs to talk across a language
barrier.

### Sponsor

❤️ [GitHub Sponsors](https://github.com/sponsors/JaysonKhan) funds development time and testing.

---

## Contributing code

1. **Open an issue first** for anything larger than a small fix, so the approach can be agreed.
2. Read [How It Works](How-It-Works) and [Building from Source](Building-from-Source).
3. Keep the suite green before you open a pull request:

   ```bash
   npm run typecheck && npm test
   (cd apps/desktop/native/LiveBridgeAudio && swift test)
   apps/desktop/native/livebridge_core/tests/run.sh
   (cd apps/desktop && flutter analyze && flutter test)
   ```

   Windows-side changes are also checked by the Windows GitHub workflow on your pull request.

### House rules

- **No test calls a real API.** Use the fake providers or the local mock provider servers, and say so in the test title.
- **Never log content.** Transcripts, translations, audio, tokens and keys must never reach a log — tests enforce it.
- **Nothing blocking on the audio thread.** No locks, allocation, logging or network on IO threads.
- **Keep both platforms in step.** Engine logic lives in Swift (macOS) and the portable C++ core (Windows); a protocol
  change touches the TypeScript, Swift and C++ codecs and the shared fixtures.
- **Every interface language, both looks.** New UI text goes into all four `.arb` files; the layout-overflow tests check
  every language in the macOS and Windows looks.
- **Claims need evidence.** Status documents record what was verified, with the command and the actual result. Nothing is
  marked as working on the strength of a simulation.
- **No secrets** — no keys, server addresses or cost figures in the repository.

### Good first areas

From the [roadmap](Roadmap-and-Status): a glossary / keyterm list for technical terms, detecting sample-rate changes
mid-session, an explicit "permission missing" message when the process tap is silent, and broader meeting-app testing.

---

## Code of conduct and responsible use

Be respectful in issues and pull requests. Contributions that enable covert use, impersonation, meeting bots or
automatic interview answers will not be accepted — see [Privacy and Security](Privacy-and-Security#consent-and-conduct).

LiveBridge is released under the [MIT License](https://github.com/JaysonKhan/livebridge/blob/main/LICENSE).
