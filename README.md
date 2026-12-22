# ARIA Communication – Downloads

Download the latest version from the **[Releases page](https://github.com/mohsinkamran-tech-lead/aria-communication-download/releases/latest)**.

**What's new in 0.2.9:** Per-chat and per-thread draft persistence (saved locally per user), session-only logout (signing out of one app no longer signs out other devices), and mobile OTA updates for Android (fixing chat keyboard overlap) and iOS.

| Platform | File / Access |
|---|---|
| Web | [aria.tqamsa.com](https://aria.tqamsa.com) |
| Windows 10/11 (64-bit) | [`ARIA-Communication-Setup-0.2.9.exe`](https://github.com/mohsinkamran-tech-lead/aria-communication-download/releases/download/v0.2.9/ARIA-Communication-Setup-0.2.9.exe) |
| macOS (Apple Silicon M1/M2/M3/M4 only) | [`ARIA-Communication-0.2.9-arm64.dmg`](https://github.com/mohsinkamran-tech-lead/aria-communication-download/releases/download/v0.2.9/ARIA-Communication-0.2.9-arm64.dmg) |
| Android (phone), version 0.2.0, build 7 (+ OTA) | [`ARIA-Communication-Android-build7.apk`](https://github.com/mohsinkamran-tech-lead/aria-communication-download/releases/download/v0.2.8/ARIA-Communication-Android-build7.apk) (115,474,439 bytes, about 110 MB) |
| iPhone | TestFlight (ARIA 0.2.0, build 15 + OTA) |

## Windows
1. Download and run [`ARIA-Communication-Setup-0.2.9.exe`](https://github.com/mohsinkamran-tech-lead/aria-communication-download/releases/download/v0.2.9/ARIA-Communication-Setup-0.2.9.exe).
2. If Windows SmartScreen shows "Windows protected your PC", click **More info**, then **Run anyway** (the installer is not code-signed yet).

## Mac (Apple Silicon only)
1. Open [`ARIA-Communication-0.2.9-arm64.dmg`](https://github.com/mohsinkamran-tech-lead/aria-communication-download/releases/download/v0.2.9/ARIA-Communication-0.2.9-arm64.dmg) and drag **ARIA Communication** into **Applications**.
2. The first time, right-click the app in Applications and choose **Open**, then **Open** again.
3. If macOS says the app is damaged or can't be opened, run this in Terminal and try again:
   ```
   xattr -cr "/Applications/ARIA Communication.app"
   ```

Intel Macs are not supported.

## Android
1. On the phone, download [ARIA Communication for Android 0.2.0 (build 7)](https://github.com/mohsinkamran-tech-lead/aria-communication-download/releases/download/v0.2.8/ARIA-Communication-Android-build7.apk) (`ARIA-Communication-Android-build7.apk`, 115,474,439 bytes) and open it.
2. If Android asks, allow installing apps from your browser / file manager, then tap **Install** (it updates the existing ARIA app).
3. Open ARIA once while signed in, then close and reopen it to pull the latest `0.2.0` over-the-air update (per-chat drafts, local-only logout, and Android chat keyboard fix). On Android 14+, allow full-screen notifications when asked so incoming calls show full screen.

## iPhone
Open **TestFlight** and update ARIA to **0.2.0 (15)**, then reopen the app to pull the latest `0.2.0` over-the-air update.

## SHA-256 checksums
```
e98e3324c8836186c3e5739688ceeb085eff6c0e84b875652cfc9042c71947f3  ARIA-Communication-Setup-0.2.9.exe
7c855b525fc386a4a6e24726146064cfc9d53982b4da19db43799713389de387  ARIA-Communication-0.2.9-arm64.dmg
741d226d7bee449a3c8eeeee6baeb97035ea73d4702ae3960f8ea6331e0059dc  ARIA-Communication-Android-build7.apk
```

You need an ARIA account to sign in to the app.