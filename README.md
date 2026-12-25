<h1 align="center">Apple TV Launcher</h1>

<p align="center">
  A lightweight tvOS-inspired Liquid Glass home screen launcher for Android TV and Google TV.
</p>

<p align="center">
  <a href="https://github.com/passs0/apple-tv-launcher/releases/latest"><img src="https://img.shields.io/github/v/release/passs0/apple-tv-launcher?label=Latest%20Release&color=007AFF" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Android%20TV-API%2029%2B-black?logo=android" alt="Android TV API 29+" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License" /></a>
</p>

<p align="center">
  <img src="assets/preview.png" width="680" alt="Apple TV Launcher" />
</p>

---

## What it does

- **tvOS-inspired home layout:** Pitch-black canvas with a widescreen Continue Watching row above a 6-column Dock and 5:3 app grid.
- **Home screen reordering:** Long-press any app tile to pin or unpin it from the Dock, move tiles, hide apps, or lock individual apps directly with the TV remote.
- **Live Continue Watching:** Pulls active media sessions and Android TV Watch Next items using app-provided artwork, falling back to each app's default banner or icon.
- **Translucent control pane:** Press Menu (or remote Input/Settings when the accessibility service is enabled) for a translucent dark left-side pane with HDMI input switching, user profile toggle, text size toggle, and hidden-app controls.
- **Top-right volume HUD:** Renders an Apple TV-style pill overlay in the top-right corner when hardware volume or mute keys are pressed.
- **Minimal clock screensaver:** Adds an "Apple TV" Android TV screensaver that displays a centered rounded clock on a pure black canvas.
- **No root required:** Redirects the stock Google TV Home, Input, and Settings screens via an accessibility service without touching DRM or bootloader state.

## Install

Download **`apple-tv-launcher-v1.1.0.apk`** from [Releases](https://github.com/passs0/apple-tv-launcher/releases/latest) and install over ADB:

```zsh
adb install -r apple-tv-launcher-v1.1.0.apk
```

Enable the Home/Input/Settings override service and media listener:

```zsh
adb shell settings put secure enabled_accessibility_services com.appletvlauncher.tv/com.appletvlauncher.tv.HomeOverrideService
adb shell settings put secure accessibility_enabled 1
adb shell cmd notification allow_listener com.appletvlauncher.tv/com.appletvlauncher.tv.MediaListenerService
```

Or build from source:

```zsh
git clone https://github.com/passs0/apple-tv-launcher.git && cd apple-tv-launcher
gradle assembleRelease
```

## Credits

- Design inspired by Apple tvOS, with Apple Music TV playback integration via [JObersi10/apple-music-tv](https://github.com/JObersi10/apple-music-tv).
- Built with [Google Antigravity](https://antigravity.google) — 100% AI-written code and UI, steered and tested by hand.

## License

[MIT](LICENSE)
