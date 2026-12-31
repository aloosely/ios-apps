# iOS Studio

19 apps for iPhone and iPad running iOS or iPadOS 17 or later.

## Add the source

Copy this URL into **Sources** in SideStore or **Repositories** in FlareStore.

```text
https://raw.githubusercontent.com/aloosely/ios-apps/main/repo.json
```

With SideStore installed, scan this code using the Camera app to open the source.

<img width="180" height="180" src="sidestore.png" alt="Add iOS Studio to SideStore">

## Downloads

Tap an app name to download its IPA. Each app needs signing for your device. Back up important data before installing these experimental builds.

| App | Version | What it does |
| --- | --- | --- |
| [Click](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Click.ipa) | 1.0.0 | A thumb wheel music player |
| [Daylight](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Daylight.ipa) | 0.1.0 | World clock and sunlight globe |
| [Dial](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Dial.ipa) | 1.0.0 | Internet radio with six presets |
| [Flap](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Flap.ipa) | 0.1.0 | Split-flap clock and focus timer |
| [Folio](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Folio.ipa) | 0.4.1 | Handwriting, PDFs and study cards |
| [Glide](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Glide.ipa) | 0.1.0 | Trackpad and media remote for Mac |
| [Golden](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Golden.ipa) | 0.1.0 | Sun angles and photo planning |
| [Handycam](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Handycam.ipa) | 0.1.0 | Vintage camcorder effects |
| [Inspect](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Inspect.ipa) | 0.1.0 | Photo metadata and GPS removal |
| [Lab](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Lab.ipa) | 0.1.0 | Tone curves and batch photo edits |
| [Lava](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Lava.ipa) | 1.0.0 | Interactive liquid colour |
| [Manual](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Manual.ipa) | 0.1.0 | Camera with manual focus |
| [Scan](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Scan.ipa) | 0.1.0 | Scan pages to searchable PDFs |
| [Spin](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Spin-FlareStore.ipa) | 0.7.0 | A vinyl player for Apple Music and Spotify |
| [Switchboard](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Switchboard.ipa) | 0.1.0 | Custom shortcut panels for Mac |
| [Take](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Take.ipa) | 0.1.0 | Video camera with live colour grading |
| [Tray](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Tray.ipa) | 0.1.0 | A drag-and-drop shelf for files and links |
| [Weatherdesk](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Weatherdesk.ipa) | 1.0.0 | Ambient sound mixer |
| [Window](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/Window.ipa) | 1.0.0 | A train window at dusk |

[SHA-256 checksums for the 19 catalogue downloads](https://github.com/aloosely/ios-apps/releases/download/2026.12.31/SHA256SUMS.txt)

### Installation notes

- **Spin** includes the FlareStore widget. Sign the app and widget with a shared App Group. You can also download [Spin without widgets](https://github.com/aloosely/spin-flarestore/releases/download/v0.7.0/Spin-NoWidgets.ipa) or [Spin with editable widgets](https://github.com/aloosely/spin-flarestore/releases/download/v0.7.0/Spin.ipa). All three editions share one bundle ID, so choose one.
- **Inspect** includes a share extension and **Folio** includes a widget. Sign the embedded extensions with the apps to use these features.
- **Glide** and **Switchboard** require StudioHelper on your Mac. The Mac companion is separate from this iOS source.
