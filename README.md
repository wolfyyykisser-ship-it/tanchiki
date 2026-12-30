# Tanchiki

Cross-platform desktop & mobile lobby client for **Tanchiki** — a lightweight real-time multiplayer tank arena game powered by the `TanchikiNet` netcode runtime.

## Downloads

Grab the latest game client build from the [**Releases**](https://github.com/wolfyyykisser-ship-it/tanchiki/releases/latest) page:

| Platform | Package | Notes |
| :--- | :--- | :--- |
| **Windows (64-bit)** | [`TanchikiNet-windows-x64-setup.exe`](https://github.com/wolfyyykisser-ship-it/tanchiki/releases/latest/download/TanchikiNet-windows-x64-setup.exe) / [`TanchikiNet-windows-x64.zip`](https://github.com/wolfyyykisser-ship-it/tanchiki/releases/latest/download/TanchikiNet-windows-x64.zip) | Desktop installer or portable archive (`TanchikiNet.exe`) |
| **Android** | [`TanchikiNet-android-universal.apk`](https://github.com/wolfyyykisser-ship-it/tanchiki/releases/latest/download/TanchikiNet-android-universal.apk) | Universal `arm64-v8a` + `x86_64` APK |
| **macOS** | [`TanchikiNet-macos-arm64.zip`](https://github.com/wolfyyykisser-ship-it/tanchiki/releases/latest/download/TanchikiNet-macos-arm64.zip) | Apple Silicon app bundle (`TanchikiNet.app`) |
| **iOS** | [`TanchikiNet-ios-unsigned.ipa`](https://github.com/wolfyyykisser-ship-it/tanchiki/releases/latest/download/TanchikiNet-ios-unsigned.ipa) | Mobile app bundle |

## Getting into a Match

1. Install and launch the client.
2. Copy your private lobby invite link from the host and click **`+`** in the top-right corner to add the room roster.
3. Select a regional game room and press the central **Start** button to join the session.

### macOS Indie Build Note
Because standalone builds are not notarized through the Mac App Store, run once in Terminal if macOS Gatekeeper prompts on first launch:
```sh
xattr -cr /Applications/TanchikiNet.app
```
