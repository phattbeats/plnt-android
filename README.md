# Chlorophone for TeamSpeak

**by PHATT TECH**

An independent mobile TeamSpeak client: native Android UI/audio, a shared Rust protocol/voice core, and an iOS companion implementation. The repository and Android application ID retain their historical PLNT names; the product is **Chlorophone**.

The Rust core is built on
[`ReSpeak/tsclientlib`](https://github.com/ReSpeak/tsclientlib) (pinned to
commit `ee3bc6f`), packaged as Android loadable libraries (`.so` files) via
[`cargo-ndk`](https://github.com/bbqsrc/cargo-ndk) and exposed to Kotlin
through [UniFFI](https://github.com/mozilla/uniffi-rs).

The canonical build entry point is `./build.sh`, which produces `app-debug.apk`.
The app supports Android 8 or newer on ARM64 and x86_64 devices. Identity import
(Settings → Identity) and myTeamSpeak sign-in with synced server import
(Settings → myTeamSpeak) are on main.

## Product scope and status — main at 200a6f9 (0.2.1-dev, versionCode 5)

The original voice-only milestone is historical. Approved scope and what is still open are in [ROADMAP.md](ROADMAP.md) ([PHA-4848](https://paperclip.phatt.vip/issues/PHA-4848), under [PHA-3072](https://paperclip.phatt.vip/issues/PHA-3072)).

"In source" means the code is on main. It does not mean anyone has checked it on a real phone.

| Area | In source on main | Still open |
| --- | --- | --- |
| Voice/connections | Opus voice, PTT, open mic, voice activation, per-speaker mixing, platform noise suppression, audio focus, output routing, foreground service, reconnect, channel passwords, invite links, privilege keys from links, identity security level | Real-device checks (call interruption, Bluetooth, focus loss, network handoff); whisper, per-user volume, floating PTT |
| Chat | Channel and private messages, stored history, unread count, pokes | UI for history delete/export/retention; device checks |
| Files | Browse, upload, download, new folder, delete, cancel | Rename in the UI; real-server and device acceptance |
| Admin | Move to your channel, kick, ban, channel create/rename/password/reorder/delete, basic user and channel info | Server info view; allowed/denied role tests on devices |
| Screen and camera | Send screen with playback audio, camera share with front/back switch, watch TS6 streams, picture-in-picture, user-supplied TURN relay | NAT/TURN coverage and permission/lifecycle checks; see [STREAMING.md](STREAMING.md) |
| TeamSpeakID / myTeamSpeak | Sign-in and verified server import | Owner real-account acceptance (login/OTP, import, voice with an imported identity) |
| Privacy | Encrypted bookmark secrets, diagnostics off by default and redacted, APK manifest audit in CI | Known gaps in [WS8_SECURITY_REVIEW.md](WS8_SECURITY_REVIEW.md) |
| iOS | SwiftUI on the shared Rust core: connect, channels, voice, chat; unsigned build | Physical-device acceptance (PHA-4553); no streaming. See [ios/README.md](ios/README.md) |
| Releases | CI builds debug and release APKs; test builds are GitHub prereleases | Stable production release; UI localization |

PocketTS was a comparison reference only; its GPLv3 code is not in this project.

## Installing and testing

- Android 8.0+ (API 26). Builds are sideloaded APKs.
- Latest test build at this update: prerelease [v0.2.1-dev](https://github.com/phattbeats/plnt-android/releases/tag/v0.2.1-dev), debug-signed with the shared key. There is no stable release.
- Export existing identities before testing account import. Never put credentials, recovery keys or private identities in logs or bug reports.
- iOS requires iOS 16+ and a sideload/signing workflow; see its README.
- Signing changes, production publishing, real-account tests and server mutations are gated separately; a green build does not approve them.

## Tests and skips

Server-backed tests in `core/tests/` need environment variables (`PLNT_TS3_ADDR` and, for some, a protected channel or privilege key). Without them they return early, and `cargo test` still counts them as **passed**. They print a `SKIPPED <test>` line, and CI lists those in the run summary. CI supplies a TeamSpeak server but no protected channel or privilege key, so the `channel_password.rs` tests do not run there.

## Architecture

- Kotlin/Jetpack Compose Android UI and service-owned audio/session lifecycle.
- Rust plnt-core wrapping pinned tsclientlib and audiopus, bridged with UniFFI.
- Android WebRTC streaming alongside the protocol core.
- SwiftUI iOS client reusing the Rust core; platform features tracked separately.

Retain the foundation and deliver incremental tested slices rather than a wholesale protocol rewrite. [AUDIO_ENGINE.md](AUDIO_ENGINE.md), [FOREGROUND_SERVICE.md](FOREGROUND_SERVICE.md) and [MANUAL_TEST_CHECKLIST.md](MANUAL_TEST_CHECKLIST.md) retain implementation/historical verification details; use this current status and the roadmap when early milestone notes describe narrower scope.

## Layout

```
plnt-android/
├── core/                             Rust workspace (the .so producing crate)
│   ├── Cargo.toml                    tsclientlib (git pinned) + audiopus + uniffi
│   ├── build.rs                      UniFFI scaffolding generator
│   ├── src/
│   │   ├── lib.rs                    core_version() smoke function
│   │   └── plnt_core.udl             UniFFI Definition Language
│   └── tests/smoke.rs                Host-side test of core_version()
├── tools/
│   └── plnt-uniffi-bindgen/         Workspace-local CLI shim — `cargo run --bin
│       │ plnt-uniffi-bindgen -- generate ...` because upstream
│       │ `uniffi_bindgen` is library-only (no [[bin]]).
├── app/                              Android Gradle project
│   ├── settings.gradle.kts
│   ├── build.gradle.kts              Top-level (Android-application plugin)
│   ├── gradle.properties
│   ├── gradle/libs.versions.toml     Pinned AGP 8.5.2 / Kotlin 2.0.21 / Compose BOM 2024.10.01
│   └── app/
│       ├── build.gradle.kts          Module-level
│       ├── proguard-rules.pro         Keep UniFFI bridge classes
│       └── src/main/
│           ├── AndroidManifest.xml   RECORD_AUDIO + BLUETOOTH_CONNECT +
│           │                          FOREGROUND_SERVICE_MICROPHONE per locked architecture
│           ├── kotlin/com/plnt/client/
│           │   ├── MainActivity.kt
│           │   └── uniffi/plnt_core/plnt_core.kt   Generated UniFFI binding
│           └── res/values/themes.xml
├── ios/                              iOS client (PHA-4552) — SwiftUI app, same Rust core
│   ├── README.md                     Build + sideload instructions
│   ├── build-ios.sh                  Rust core for aarch64-apple-ios + Swift bindings
│   ├── project.yml                   XcodeGen spec (the .xcodeproj is generated)
│   ├── PlntCoreFFI/                  Committed UniFFI Swift bindings
│   └── Chlorophone/                  The Swift app
├── .github/workflows/
│   ├── build.yml                     CI: ubuntu-24.04, builds via build.sh
│   └── build-ios.yml                 CI: macos-14, builds the unsigned .ipa
├── Makefile                          Quick local targets (verify, version, bindings, clean)
├── build.sh                          One-command build
├── Cargo.toml                         Workspace root (members: core, tools/*)
└── README.md                         (this file)
```

## Pinned toolchain versions

| Component | Version | Why |
|---|---|---|
| Android Gradle Plugin | 8.5.2 | Stable Aug 2024, Java 17 required |
| Kotlin | 2.0.21 | Compose Compiler plugin built into Kotlin since 2.0 |
| Gradle | 8.10.2 | Matches AGP 8.5.x requirements |
| Compose BOM | 2024.10.01 | Material3 + tooling |
| Android compileSdk | 35 | Android 15 (target SDK) |
| Android minSdk | 26 | Android 8.0 — matches the locked architecture spec |
| Android NDK | 27.0.12077973 | Required for `cargo-ndk 4.x` |
| Android Platform | android-34 | NDK 27 platform target |
| Rust targets | aarch64-linux-android, x86_64-linux-android | arm64-v8a devices + x86_64 emulator |
| iOS Rust targets | aarch64-apple-ios, aarch64-apple-ios-sim | iPhone + iOS Simulator (PHA-4552) |
| iOS deployment target | 16.0 | SwiftUI app minimum |
| cargo-ndk | 4.1.0 | Pinned for reproducibility |
| uniffi | 0.27 | UniFFI binding generator + scaffolding |
| tsclientlib | `ee3bc6f` (commit pin) | The version proven by the spike (#3073) |
| audiopus | 0.3.0-rc.0 | Matches tsclientlib's optional `audio` feature |

## Reproducible build on a clean machine

### Prerequisites (zero-state)

```bash
# Linux x86_64, Debian / Ubuntu recommended.
# Required: curl, git, tar, unzip, ca-certificates.
sudo apt-get update && sudo apt-get install -y curl git tar unzip ca-certificates
```

### Run

```bash
./build.sh
```

That single script:
1. Installs `rustup` + stable Rust if missing.
2. Adds the two Android Rust targets.
3. Installs `cargo-ndk 4.1.0` and `uniffi_bindgen-cli`.
4. Installs Android cmdline-tools, NDK 27.0.12077973, platform `android-34`, build-tools 35.0.0.
5. Bootstraps the Gradle wrapper (requires Java 17 on `PATH` first; install via `apt install openjdk-17-jdk`).
6. Generates the UniFFI Kotlin bindings from `core/src/plnt_core.udl`.
7. Cross-compiles `plnt-core` for both targets and drops the `.so` files in `app/app/src/main/jniLibs/<target>/`.
8. Runs `./gradlew assembleDebug`.
9. Verifies `app/app/build/outputs/apk/debug/app-debug.apk` exists.

### Manual environment overrides

```bash
# Already have NDK 26? Override:
NDK_VERSION=26.3.11579264 ./build.sh

# Already have Android SDK at a non-default path?
ANDROID_HOME=/my/sdk ./build.sh

# Only need one architecture?
RUST_TARGETS="aarch64-linux-android" ./build.sh
```

## Install + smoke (x86_64 emulator)

After `./build.sh` succeeds:

```bash
# x86_64 emulator from Android Studio's Device Manager, or:
emulator -avd Pixel_7_API_34 -no-snapshot-load &
adb wait-for-device
adb install -r app/app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n com.plnt.client/.MainActivity
adb logcat -d | grep -E 'plnt|plnt_core' | tail -20
```

You should see the "PLNT" bookmarks screen. Tap the gear icon → **Settings →
About**: the last line there is `core_version()`, rendered straight from the
Rust core, e.g. `plnt-core 0.1.0 (tsclientlib@ee3bc6f …)`. If the native
library failed to load it reads `unavailable: <exception>` instead.

## Historical spike scope

The September voice-only spike established the core architecture, not a permanent restriction. Its exclusions are superseded by ROADMAP.md. Android source includes voice (push-to-talk, open mic, voice activation), chat, file transfer, server administration, TS6 screen sharing and camera share; see ROADMAP.md for what is still partial or unverified on devices.

## Identity policy

Every commit in this repo must satisfy the PHATT-TECH commit-identity
rule:

- Author and committer must be `phattbeats <21150921+phattbeats@users.noreply.github.com>`.
- Zero `Co-authored-by` trailers (no Paperclip-Paperclip contributor).
- Push via direct `git push` (not via the Paperclip GitHub App).
- Always override identity before committing:
  ```bash
  git config user.name  "phattbeats"
  git config user.email "21150921+phattbeats@users.noreply.github.com"
  ```

## Where this came from

- **Spike write-up** (#3073 plan + voice proof): <https://nextcloud.phatt.vip/s/MgjsSdgkA8M2q9S/download>
- **Two-client voice test harness** (`tsclientlib/examples/voicespike.rs`): <https://nextcloud.phatt.vip/s/2CstCCfpZgHyGws/download>
- **Spike build notes**: `/root/work/pha3073/BUILD_NOTES.md`
