# Lineage Center

Control Center (quick settings panel) in the style of LineageOS 24 / Android 16, with a **Material You Expressive** look, for **Android 7.0+** (API 24+).

## Features
- Panel over all apps: clock, date, brightness slider, tiles, notifications list, settings and power buttons
- **Split gesture**: swipe down from the top-left to open notifications, from the top-right to open the tiles (can be switched off)
- **Edit tiles right in the panel**: pencil button → tap a tile to move, resize or remove it, and add hidden tiles (Power menu, Hotspot, Cast, Dark theme, Screenshot and all the others)
- **Power menu tile** (red): opens the system power menu with Power off / Restart / Emergency. Apps cannot switch the phone off directly without root.
- **New Year theme**: festive colors, falling snow and a garland of twinkling lights (switches on automatically from Dec 15 to Jan 15, can be changed in Theme)
- Custom Material 3 Expressive switches (stadium track, growing thumb with a check icon, spring overshoot)
- **Replaces the system panel**: when the system shade opens, Lineage Center opens instead (and can close the system shade)
- **Edge trigger**: swipe down from the top edge (can be switched off, area and height are adjustable)
- **Layout editor**: change size (Small / Wide / Full), order and visibility of every tile, tile height, panel width, show/hide clock, brightness slider, notifications and footer buttons
- **Glass**: transparent panel with background blur (Android 12+), blur amount and opacity sliders, blur can be turned off
- **Animations**: spring animations for the panel, tiles (pop-in, press, toggle shape morph) and settings pages, can be turned off
- Expressive app icon (adaptive + monochrome for themed icons), scalloped cookie shape, grouped lists
- Settings: Theme (dark / light / pure black), Color, Icon (tile shape style), Layout, Glass, Buttons
- Tiles: Internet, Bluetooth, Modes (Do Not Disturb), Mobile data, Flashlight, Airplane mode, Auto-rotate, Alarm, Location, Battery saver, Lock screen (Android 9+)
- Long press on a tile opens the matching system settings

## Permissions
| Permission | Why |
|---|---|
| Display over other apps | draw the panel |
| Accessibility | keep the panel always visible, detect the system shade, Back/Home closes it, power menu and lock screen |
| Modify system settings | brightness slider and auto-rotate |
| Notification access | notifications list, Modes (Do Not Disturb) toggle |

Android 13+: for a sideloaded APK open *App info → ⋮ → Allow restricted settings* first, otherwise Accessibility and Notification access stay greyed out.

## System panel detection
SystemUI window events are matched against keywords (class name or text). The defaults work on many ROMs, but names differ between Android versions and languages.
Detection reacts to window changes (the notification shade window getting focus), so the panel opens right away, and falls back to keywords from SystemUI announcements. *Fast detection* can be turned off in Buttons.
If the panel does not open when you pull down the system shade: open *Buttons → Detection log*, pull the system panel once, reopen the page, copy the logged class name / text and add a part of it to *Detection keywords*.
Closing the system shade uses a dedicated action on Android 12+ and the Back action on older versions.
If you use both the edge trigger and the system panel, turn the edge trigger off so the system gesture reaches the status bar.

## Android limitations
Regular apps cannot toggle some things directly, so those tiles open the system settings instead:
- Wi-Fi on Android 10+ opens the Internet panel
- Airplane mode, Mobile data, Battery saver and Location open their settings screens
- Bluetooth is toggled directly on Android 7–12 (needs the Bluetooth permission on Android 12), on Android 13+ it opens settings
- Real background blur works on Android 12+ only; older versions get a transparent panel without blur

## Build (GitHub Actions)
Repository layout:
```
.github/workflows/build.yml
LineageCenter.zip
readme.md
```
Push to `main` (or run the workflow manually). The workflow unzips `LineageCenter.zip`, builds with Gradle 8.5 / JDK 17 and uploads the APK as an artifact.
