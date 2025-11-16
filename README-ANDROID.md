# Running the Expo App with Android Studio

Follow these steps if you want to drive the Android simulator directly from Android Studio while developing this Expo project.

## Prerequisites

1. **Node.js + npm** – Install the LTS release from [nodejs.org](https://nodejs.org).  
2. **Project dependencies** – In the repo root run:
   ```bash
   npm install
   ```
3. **Android Studio** – Install Android Studio (Electric Eel or newer) with the Android SDK, Platform Tools, and an Android 13+ system image. Confirm `adb` works by running `adb devices`.

## Start an Android Emulator in Android Studio

1. Open Android Studio → *More Actions* → **Virtual Device Manager** (or **Device Manager** from the main window).
2. Create a device using a “Resizable” or Pixel profile with a Play Store image.
3. Highlight the device and press **Play** to boot the emulator. Keep Android Studio open so the emulator stays connected.

## Launch the Expo app on the emulator

1. Back in the project directory run:
   ```bash
   npm run android -- --tunnel
   ```
   - This starts Expo CLI, packs the JS bundle, and pushes it to the running emulator via `adb`.
   - If you prefer LAN/localhost instead of a tunnel, drop the `-- --tunnel` suffix.
2. When prompted, the Metro bundler console will show “Opening on Android…” and the Expo Go client should launch automatically inside the emulator.
3. If the client does not open, open Expo Go manually inside the emulator and tap the project listed under *Development servers*.

## Useful Android Studio shortcuts

- `Ctrl`+`M` (⌘+`M` on macOS) opens Expo’s developer menu in the emulator.
- The right-hand toolbar `⋮` → **Settings → Advanced → Zoom** lets you fit the emulator to the IDE window.
- Use **Logcat** in Android Studio if you need native logs while Metro prints JS logs in the terminal.

With the bundler running, edits to files under `app/` will hot-reload automatically in the emulator.
