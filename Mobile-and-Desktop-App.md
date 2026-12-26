# Mobile & Desktop App (Flutter)

NumUp includes a native **Flutter** client in [`mobile/`](https://github.com/hrabbit/numup/tree/main/mobile) targeting **Android**, **iOS**, **macOS**, **Windows**, and **Linux** with full NumUp rule parity.

## Screenshots (Android & iOS)

### Portrait — Home, Lobby & Active Play

| Android — Home / Foyer | iOS — LAN & Solo Room Lobby | iOS — Active Play (Portrait) |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/hrabbit/numup/main/reports/assets/screenshots/mobile_android_home.png" alt="NumUp Android Home" width="240" /> | <img src="https://raw.githubusercontent.com/hrabbit/numup/main/reports/assets/screenshots/mobile_ios_lobby.png" alt="NumUp iOS Lobby" width="240" /> | <img src="https://raw.githubusercontent.com/hrabbit/numup/main/reports/assets/screenshots/mobile_ios_play_portrait.png" alt="NumUp iOS Active Play Portrait" width="240" /> |

### Landscape — 2-Column Play Mode with Always-Visible Scoreboard

| Android — Landscape Play | iOS — Landscape Play |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/hrabbit/numup/main/reports/assets/screenshots/mobile_android_play_landscape.png" alt="NumUp Android Landscape Play" width="420" /> | <img src="https://raw.githubusercontent.com/hrabbit/numup/main/reports/assets/screenshots/mobile_ios_play_landscape.png" alt="NumUp iOS Landscape Play" width="420" /> |

<details>
<summary>Android — Active Play (Portrait)</summary>

<p align="center">
  <img src="https://raw.githubusercontent.com/hrabbit/numup/main/reports/assets/screenshots/mobile_android_play_portrait.png" alt="NumUp Android Active Play Portrait" width="280" />
</p>

</details>

## Key Features
- **Full Rule Parity**: `4N / 2O` fixed hands, strict BODMAS/PEMDAS, compound digits, negatives, Exact `+3` / Closest `+1` / All-In `+1`/`−1` / Time-Up `−1` (floored at `0`), optional `1N / 1O` hand discard before refill, and catch-up table replacement.
- **Host-Authoritative LAN Multiplayer**:
  - Embedded WebSocket server on the host device (`dart:io` `HttpServer`) — no internet or external server required.
  - Automatic Wi-Fi discovery via mDNS/Bonjour (`bonsoir`), in-app **QR code scanner** (`mobile_scanner`), or manual `IP:Port` join.
  - **5-second WebSocket heartbeat** detects disconnects, alerts players, and hands disconnected seats to an AI bot automatically.
- **Solo vs. AI Bots**: 4 configurable difficulty tiers (**Rookie**, **Casual**, **Sharp**, **Expert**) selectable directly on Lobby seat cards before or after adding a bot.
- **Responsive Game UI**:
  - **Portrait Mode**: Zero-scroll play stack (`Table` + `Equation Builder` + 6-card `Hand`) with `SafeArea`-protected Rules, Settings/Sound, and Scores sheets.
  - **Landscape Mode**: Automatic 2-column layout (**70% Left Play Stack | 30% Right Always-Visible Scoreboard**) and side-by-side Round Results & Optional Discard screen.
  - Synthesized audio effects, haptic feedback toggles, animated card flips, confetti celebrations, and visible app version in Settings.

## Running & Building Locally
```bash
cd mobile
flutter pub get

# Run locally
flutter run -d android   # or: linux / windows / macos / ios

# Build Android release APK (mobile/build/app/outputs/flutter-apk/app-release.apk)
flutter build apk --release

# Install over an existing Android build via USB
adb install -r build/app/outputs/flutter-apk/app-release.apk

# Static analysis & full test suite (engine, LAN WebSocket, version sync, Portrait & Landscape UI)
flutter analyze && flutter test -r expanded
```

## Automated 5-Platform Builds (GitHub Actions)
The [`build-mobile.yml`](https://github.com/hrabbit/numup/blob/main/.github/workflows/build-mobile.yml) workflow builds and uploads release artifacts for all 5 platforms on pushes, manual dispatches, and `v*` tags:

| Platform | Runner | Artifact | Notes |
|---|---|---|---|
| **Android** | `ubuntu-latest` | `numup-android.apk` | Ready to sideload on Android devices |
| **Linux x64** | `ubuntu-latest` | `numup-linux-x64.tar.gz` | Standalone Linux desktop bundle |
| **Windows x64** | `windows-latest` | `numup-windows-x64.zip` | Standalone Windows desktop bundle |
| **macOS** | `macos-latest` | `numup-macos.zip` | Unsigned `.app` bundle |
| **iOS** | `macos-latest` | `numup-ios-unsigned.ipa` | Unsigned (`--no-codesign`, iOS 15.5+) |

Pushing a version tag (e.g. `git tag v1.0.2 && git push origin v1.0.2`) automatically publishes all 5 archives to a GitHub Release.
