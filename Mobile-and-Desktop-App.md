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

## Building From Source (Step-by-Step by Platform)

### Common Prerequisites (All Platforms)
1. Install **Git** and the **Flutter SDK** (`>= 3.32` / Dart `^3.8.0`): <https://docs.flutter.dev/get-started/install>
2. Clone the repo and install Dart/Flutter packages:
```bash
git clone https://github.com/hrabbit/numup.git
cd numup/mobile
flutter pub get
flutter doctor
```

---

### Android
**Requirements:** Java 17 (Temurin/OpenJDK) + Android SDK (`platform-tools`, Android SDK 35+).
```bash
# Run directly on a USB-connected phone (USB Debugging enabled) or emulator
flutter run -d android --release

# Or build a standalone release APK
flutter build apk --release
# Output: mobile/build/app/outputs/flutter-apk/app-release.apk

# Install or upgrade in-place over USB
adb install -r build/app/outputs/flutter-apk/app-release.apk
```

---

### iOS (iPhone / iPad)
Apple requires every iOS app installed on a physical device to be code-signed. You do **not** need a paid $99/yr Apple Developer account to build and install NumUp on your own iPhone/iPad—a **free Apple ID** works via Xcode (re-signed every 7 days). *All NumUp iOS plugins use Swift Package Manager, so CocoaPods is not required.*

**Requirements:** A Mac running macOS with **Xcode** installed (`xcode-select --install`, and open Xcode once to accept licenses).

1. Connect your iPhone/iPad via USB and enable **Developer Mode** on the device (*Settings → Privacy & Security → Developer Mode*).
2. Open the Xcode workspace:
   ```bash
   open ios/Runner.xcworkspace
   ```
3. In Xcode, select **Runner** → **Signing & Capabilities**:
   - Check **Automatically manage signing**.
   - Choose your **Apple ID (Personal Team)** under *Team*.
   - Change **Bundle Identifier** to a unique value (e.g. `com.yourname.numup`).
4. Build and install on your connected device (or click **Run ▶** in Xcode):
   ```bash
   flutter run -d ios --release
   ```
5. On your iPhone/iPad, trust your signing profile once:
   *Settings → General → VPN & Device Management → [Your Apple ID] → Trust*.

*(For an unsigned `.app` intended for sideloading tools such as AltStore/Sideloadly, run `flutter build ios --release --no-codesign`.)*

---

### macOS
**Requirements:** A Mac running macOS with **Xcode** installed.
```bash
# Run directly in release mode
flutter run -d macos --release

# Or build a standalone .app bundle
flutter build macos --release
# Output: mobile/build/macos/Build/Products/Release/numup_mobile.app
```
> **Running an unsigned GitHub Actions macOS download?** After extracting `numup-macos.zip`, either **Right-Click → Open** or remove the Gatekeeper quarantine attribute:
> ```bash
> xattr -cr /path/to/numup_mobile.app
> ```

---

### Windows
**Requirements:** Windows 10/11 + **Visual Studio 2022** with the **Desktop development with C++** workload.
```powershell
# Run directly in release mode
flutter run -d windows --release

# Or build a standalone Windows x64 bundle
flutter build windows --release
# Output: mobile\build\windows\x64\runner\Release\numup_mobile.exe
```
*(Keep the `.dll` files and `data\` folder alongside `numup_mobile.exe`. If running an unsigned GitHub Actions `.zip`, click **More info → Run anyway** on SmartScreen.)*

---

### Linux
**Requirements:** Install GTK3, GStreamer, and C++ build tools (Ubuntu/Debian example):
```bash
sudo apt-get update
sudo apt-get install -y clang cmake ninja-build pkg-config \
  libgtk-3-dev libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev
```
Build and run:
```bash
flutter run -d linux --release

# Or build a standalone Linux x64 bundle
flutter build linux --release
./build/linux/x64/release/bundle/numup_mobile
```

---

### Static Analysis & Tests
```bash
cd mobile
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
