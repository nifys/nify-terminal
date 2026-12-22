# Nify Terminal — Android project

Android WebView application with a local terminal-style interface.

## Build on GitHub
1. Create a GitHub repository and upload the contents of this folder to its root.
2. Open **Actions** and wait for **Build Android APK** to finish.
3. Download artifact `nify-terminal-debug-apk` from the completed workflow run.

## Local build
Requires JDK 17 and Gradle 8.9:

```bash
gradle assembleDebug
```

APK output: `app/build/outputs/apk/debug/app-debug.apk`.

## Included
- Android camera permission prompt on first launch.
- Smile-expression detection using the camera; model downloads require internet access.
- Continuous line-to-smile / line-to-frown animation.
- QR payment method shortcut without displaying a QR code.
- Local operation history and receipt-style details in Settings.

## Important limitations
This project is a local interface prototype. It does not connect to a bank, authorize transactions, or charge money. The selected result is a local simulation, and the history entry is not a bank receipt or proof of payment. Printer support for the MXW W5 / Fun Print is not implemented; it requires a separately tested Android Bluetooth integration.
