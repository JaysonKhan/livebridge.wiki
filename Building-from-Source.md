**Build LiveBridge yourself — the macOS app, the Windows app and installer, the Swift and C++ audio engines and the
Node.js gateway — and run the full test suite.** No automated test calls a real API, so you can work on everything
without spending on providers.

---

## Prerequisites

| Tool | For |
|---|---|
| **Node.js 22.18+** | The gateway, protocol and integration tests |
| **Flutter** (Dart 3.13+; CI uses Flutter 3.47.0) | The desktop app |
| **Xcode with Swift** | macOS: the Swift audio engine and the Xcode runner |
| **Visual Studio with C++** + **CMake** | Windows: the C++ engine core and the Windows runner |
| **Inno Setup 6** | Windows installer (optional) |

```bash
git clone https://github.com/JaysonKhan/livebridge.git
cd livebridge
npm install
```

---

## The gateway

```bash
npm run typecheck          # tsc --noEmit
npm test                   # protocol, gateway, provider adapters (fake providers + local mock servers)
PROVIDER_MODE=fake GATEWAY_ACCESS_TOKEN=$(openssl rand -base64 36) npm run gateway
```

Real-provider tools (need keys in `.env`):

```bash
npm run probe              # checks every provider call the gateway makes
npm run bench              # latency benchmark; e.g. -- --rounds 3 --models gemini-3.5-flash-lite
npm run bench -- --gateway https://bridge.example.com --mode token|account|keys   # the same fixtures through a running gateway
npm run fixtures           # regenerate the byte-exact protocol fixtures
```

In remote mode the credentials come from environment variables, not arguments (see the header of
`services/gateway/scripts/bench.ts`); `--mode account` signs a benchmark device in on the site, and you confirm a code in
the browser.

---

## macOS app

```bash
cd apps/desktop
flutter build macos --release
open "build/macos/Build/Products/Release/JK - LiveBridge.app"
```

**Package a DMG:**

```bash
./scripts/make-dmg.sh      # run from the repository root: builds the app and writes dist/JK-LiveBridge-<version>.dmg
```

The version comes from `version:` in `apps/desktop/pubspec.yaml` (1.2.2 at the time of writing). On first run the script
creates a git-ignored Python virtual environment and installs `dmgbuild` into it, so it needs `python3` and network access.
`SKIP_BUILD=1` packs an app that is already built.

The build is ad-hoc signed and not notarised. Each rebuild changes the signature, so macOS may ask for permissions again
and the Keychain may prompt once — expected for local builds.

### The Swift audio engine on its own

The engine is a standalone Swift package (`LiveBridgeAudioCore` + the `lbaudio` command-line tool), testable and
drivable without Flutter:

```bash
cd apps/desktop/native/LiveBridgeAudio
swift test
swift build
.build/debug/lbaudio devices                          # list audio devices
.build/debug/lbaudio processes                        # processes producing audio
.build/debug/lbaudio mic --seconds 2                  # microphone level
.build/debug/lbaudio tone --uid <UID> --db -20        # test tone on a device
.build/debug/lbaudio tap --pid <PID> --seconds 3      # capture one process (-120 dB = no permission or silent)
.build/debug/lbaudio loopback --uid BlackHole2ch_UID  # write to BlackHole and read it back
.build/debug/lbaudio session --gateway http://127.0.0.1:8201 --token <TOKEN> --turns 3   # end-to-end test
```

---

## Windows app

```powershell
cd apps/desktop
flutter build windows --release
```

**Package the installer:** compile `apps/desktop/windows/installer.iss` with Inno Setup 6, with `LB_VERSION` set to the
version. The installer is per user (no administrator rights), adds a Start menu entry **JK - LiveBridge** and bundles the Visual C++
runtime. The output is `dist/JK-LiveBridge-<version>-windows-setup.exe`; the CI workflow reads the version from
`apps/desktop/pubspec.yaml`.

### The portable C++ engine core

```bash
# With CMake + CTest (what CI does)
cmake -S apps/desktop/native/livebridge_core -B build/core
cmake --build build/core --config Release
ctest --test-dir build/core -C Release --output-on-failure

# Or with the system compiler, optionally with sanitizers
apps/desktop/native/livebridge_core/tests/run.sh -fsanitize=address,undefined
```

The core (frame codec, ring buffer, JSON, analytics log, session logic, resampler, mixer, telemetry uploader) is tested
with clang on macOS — including address, UB and thread sanitizers — and with MSVC on Windows in CI.

### Continuous integration

Every push to `main` (and every pull request) that touches `apps/desktop/`, the protocol fixtures or the workflow runs the
**Windows** GitHub workflow on `windows-latest`: it runs the C++ core tests, builds the app (the runner compiles with
`/W4 /WX`, warnings are errors), bundles the Visual C++ runtime, builds the installer and uploads it as the
`JK-LiveBridge-windows-setup` artifact (the unpacked app is uploaded as `JK-LiveBridge-windows`).

---

## The full test suite

```bash
npm run typecheck && npm test                              # protocol, gateway, provider adapters
(cd apps/desktop/native/LiveBridgeAudio && swift test)     # Swift audio engine
apps/desktop/native/livebridge_core/tests/run.sh           # portable C++ core, system compiler (no CMake needed)
(cd apps/desktop && flutter analyze && flutter test)       # app: widgets, layout overflow in every language, l10n
tests/soak.sh 60                                           # 60-minute soak against fake providers (Mac, audio hardware)
```

CMake and CTest run the C++ core tests only in the Windows CI; on a Mac use `run.sh`. `tests/soak.sh` needs the Swift CLI
built first (`swift build` in `apps/desktop/native/LiveBridgeAudio`).

App end to end on a Mac with fake providers (real UI, engine and microphone):

```bash
cd apps/desktop && flutter test integration_test/session_test.dart -d macos
```

Tests that use fakes or mock servers say so in their titles and file headers. Only `npm run probe`, `npm run bench`
and `lbaudio session` against a real gateway touch the real providers.

---

## Where things live

| Path | Contents |
|---|---|
| `apps/desktop/lib/` | Flutter UI (`ui/`), adaptive platform widgets (`ui/adaptive/`), themes (`ui/theme/`), localisation (`l10n/`) |
| `apps/desktop/native/LiveBridgeAudio/` | Swift engine, `lbaudio` CLI, tests |
| `apps/desktop/native/livebridge_core/` | Portable C++17 core + tests |
| `apps/desktop/windows/runner/` | WASAPI capture/render, per-process loopback, WinHTTP gateway socket, settings |
| `services/gateway/src/` | Server, sessions, pipelines, prompt and guard, provider adapters |
| `packages/protocol/` | Frame codec, message schemas, language table, fixtures |
| `tests/integration/` | Gateway tests with fake providers and mock provider servers |
| `scripts/` | `make-dmg.sh` and the DMG window layout |
| `infra/` | Dockerfile, compose, systemd unit, nginx sample |

**Related:** [How It Works](How-It-Works) · [Contributing](Contributing) · [Realtime Protocol](Realtime-Protocol)
