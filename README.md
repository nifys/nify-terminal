# Nify Terminal — Android APK project

Android WebView wrapper for the demo terminal HTML. GitHub Actions builds a debug APK automatically.

## Build on GitHub
1. Create an empty GitHub repository.
2. Upload the **contents** of this folder to the repository root (including `.github/workflows/android.yml`).
3. Open the **Actions** tab and run **Build Android APK**, or push to `main`/`master`.
4. Open the completed workflow run and download artifact `nify-terminal-debug-apk`.

## Local build
Requires JDK 17 and Gradle 8.9:

```bash
gradle assembleDebug
```

APK output: `app/build/outputs/apk/debug/app-debug.apk`.

## Demo behavior and limitations
- The terminal is a local demo; it does not charge real money.
- The QR payload is demonstration data only. Scanning it with another phone does not securely notify this terminal or verify a payment. Cross-device return/confirmation requires a backend or a local network service; this project does not claim otherwise.
- Receipt content/printing is not yet connected to the MXW-W5 printer. Bluetooth protocol integration must be implemented and tested separately.
- The QR generator currently loads qrcodejs from a CDN, so QR rendering requires internet access. Other terminal screens are bundled locally.
