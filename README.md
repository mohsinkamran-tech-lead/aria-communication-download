# ARIA Communication – Downloads

Download the latest version from the **[Releases page](https://github.com/mohsinkamran-tech-lead/aria-communication-download/releases/latest)**.

**What's new in 0.2.10:** Fixed Calendar clipping and overflow on desktop, and contained scrolling across screens so only the intended list or panel scrolls (desktop and mobile). Mobile OTA updates for Android and iOS.

| Platform | File / Access |
|---|---|
| Web | [aria.tqamsa.com](https://aria.tqamsa.com) |
| Windows 10/11 (64-bit) | [`ARIA-Communication-Setup-0.2.10.exe`](https://github.com/mohsinkamran-tech-lead/aria-communication-download/releases/download/v0.2.10/ARIA-Communication-Setup-0.2.10.exe) |
| macOS (Apple Silicon M1/M2/M3/M4 only) | [`ARIA-Communication-0.2.10-arm64.dmg`](https://github.com/mohsinkamran-tech-lead/aria-communication-download/releases/download/v0.2.10/ARIA-Communication-0.2.10-arm64.dmg) |
| Android (phone), version 0.2.0, build 7 (+ OTA) | [`ARIA-Communication-Android-build7.apk`](https://github.com/mohsinkamran-tech-lead/aria-communication-download/releases/download/v0.2.8/ARIA-Communication-Android-build7.apk) (115,474,439 bytes, about 110 MB) |
| iPhone | TestFlight (ARIA 0.2.0, build 15 + OTA) |

## Windows
1. Download and run [`ARIA-Communication-Setup-0.2.10.exe`](https://github.com/mohsinkamran-tech-lead/aria-communication-download/releases/download/v0.2.10/ARIA-Communication-Setup-0.2.10.exe).
2. If Windows SmartScreen shows "Windows protected your PC", click **More info**, then **Run anyway** (the installer is not code-signed yet).

## Mac (Apple Silicon only)
1. Open [`ARIA-Communication-0.2.10-arm64.dmg`](https://github.com/mohsinkamran-tech-lead/aria-communication-download/releases/download/v0.2.10/ARIA-Communication-0.2.10-arm64.dmg) and drag **ARIA Communication** into **Applications**.
2. The first time, right-click the app in Applications and choose **Open**, then **Open** again.
3. If macOS says the app is damaged or can't be opened, run this in Terminal and try again:
   ```
   xattr -cr "/Applications/ARIA Communication.app"
   ```

Intel Macs are not supported.

## Android
1. On the phone, download [ARIA Communication for Android 0.2.0 (build 7)](https://github.com/mohsinkamran-tech-lead/aria-communication-download/releases/download/v0.2.8/ARIA-Communication-Android-build7.apk) (`ARIA-Communication-Android-build7.apk`, 115,474,439 bytes) and open it.
2. If Android asks, allow installing apps from your browser / file manager, then tap **Install** (it updates the existing ARIA app).
3. Open ARIA once while signed in, then close and reopen it to pull the latest `0.2.0` over-the-air update (includes the latest Calendar and scrolling fixes). On Android 14+, allow full-screen notifications when asked so incoming calls show full screen.

## iPhone
Open **TestFlight** and update ARIA to **0.2.0 (15)**, then reopen the app to pull the latest `0.2.0` over-the-air update.

## SHA-256 checksums
```
2bc767f4d80192def77aae7e39413bdca9916495a162abcff900ddb6b0d5e832  ARIA-Communication-Setup-0.2.10.exe
bc10fbcbf61c0c5dcfa6c30dfaae0d1f37686c1567925c05695fcd81b0b058a1  ARIA-Communication-0.2.10-arm64.dmg
741d226d7bee449a3c8eeeee6baeb97035ea73d4702ae3960f8ea6331e0059dc  ARIA-Communication-Android-build7.apk
```

You need an ARIA account to sign in to the app.
