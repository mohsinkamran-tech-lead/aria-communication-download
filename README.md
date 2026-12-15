# ARIA Communication – Downloads

Download the latest version from the **[Releases page](https://github.com/mohsinkamran-tech-lead/aria-communication-download/releases/latest)**.

**What's new in 0.2.7:** Full-screen incoming calls, softer ringtone, seen status synced, multilingual meeting notes.

| Platform | File |
|---|---|
| Windows 10/11 (64-bit) | `ARIA-Communication-Setup-0.2.7.exe` |
| macOS (Apple Silicon M1/M2/M3/M4 only) | `ARIA-Communication-0.2.7-arm64.dmg` |
| Android (phone) | `ARIA-Communication-Android-build6.apk` |
| iPhone | TestFlight (ARIA 0.1.0, build 14) |

## Windows
1. Download and run `ARIA-Communication-Setup-0.2.7.exe`.
2. If Windows SmartScreen shows "Windows protected your PC", click **More info**, then **Run anyway** (the installer is not code-signed yet).

## Mac (Apple Silicon only)
1. Open the `.dmg` and drag **ARIA Communication** into **Applications**.
2. The first time, right-click the app in Applications and choose **Open**, then **Open** again.
3. If macOS says the app is damaged or can't be opened, run this in Terminal and try again:
   ```
   xattr -cr "/Applications/ARIA Communication.app"
   ```

Intel Macs are not supported.

## Android
1. On the phone, download `ARIA-Communication-Android-build6.apk` and open it.
2. If Android asks, allow installing apps from your browser / file manager, then tap **Install** (it updates the existing ARIA app).
3. Open ARIA once while signed in. On Android 14+, allow full-screen notifications when asked so incoming calls show full screen.

## iPhone
Open **TestFlight** and update ARIA to **0.1.0 (14)**.

## SHA-256 checksums (v0.2.7)
```
706c99f2a578062c15288718186cbf5cf269d1f6e781c9e989e1c7ab01eec3f6  ARIA-Communication-Setup-0.2.7.exe
af54f9de79ff94cb011c2d27f9970f50c00b0331d555c0d635a5364b912004b7  ARIA-Communication-0.2.7-arm64.dmg
fcb3c20dd566d999419789e33f0bd850afc0d55c175903d955dcabfbb7a3c59a  ARIA-Communication-Android-build6.apk
```

You need an ARIA account to sign in to the app.
