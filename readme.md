# Lineage Center

Control Center (quick settings panel) in the style of LineageOS 24 / Android 16 for **Android 7.0+** (API 24+).
Swipe down from the top edge of the screen on top of any app.

## Features
- Panel over all apps: clock, date, brightness slider, tiles, notifications list, settings and power buttons
- Tiles: Internet, Bluetooth, Modes (Do Not Disturb), Mobile data, Flashlight, Airplane mode, Auto-rotate, Alarm, Location, Battery saver, Lock screen (Android 9+)
- App settings: Theme (dark / light / pure black), accent Color, Icon (tile shape style), Buttons (haptics, notifications, footer, trigger area and height)
- Long press on a tile opens the matching system settings

## Permissions
| Permission | Why |
|---|---|
| Display over other apps | draw the panel |
| Accessibility | keep the panel always visible, Back/Home closes it, power menu and lock screen actions |
| Modify system settings | brightness slider and auto-rotate |
| Notification access | notifications list, Modes (Do Not Disturb) toggle |

Android 13+: for a sideloaded APK open *App info → ⋮ → Allow restricted settings* first, otherwise Accessibility and Notification access stay greyed out.

## Android limitations
Regular apps cannot toggle some things directly, so those tiles open the system settings instead:
- Wi-Fi on Android 10+ opens the Internet panel
- Airplane mode, Mobile data, Battery saver and Location open their settings screens
- Bluetooth is toggled directly on Android 7–12 (needs the Bluetooth permission on Android 12), on Android 13+ it opens settings

## Build (GitHub Actions)
Repository layout:
```
.github/workflows/build.yml
LineageCenter.zip
readme.md
```
Push to `main` (or run the workflow manually). The workflow unzips `LineageCenter.zip`, builds with Gradle 8.5 / JDK 17 and uploads the APK as the `ControlCenter-apk` artifact.
