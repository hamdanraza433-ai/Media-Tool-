# Installation

## Requirements

| Item | Requirement |
|---|---|
| Android | 7.0 (API 24) or newer |
| Architecture | Any of `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64` (universal APK) |
| Free storage | ~60 MB for the APK plus space for downloads |
| Network | Required for link analysis and downloading; tools work offline |
| Permissions | Internet, network state, notifications (optional), microphone (optional), storage on Android 9 and below |

## Install the release APK

1. Open the [latest release](https://github.com/hamdanraza433-ai/Media-Tool-/releases/latest).
2. Download `MediaFlow-Downloader.apk`.

Direct link:

```text
https://github.com/hamdanraza433-ai/Media-Tool-/releases/latest/download/MediaFlow-Downloader.apk
```

3. Open the downloaded file. If Android blocks it, allow **Install unknown apps** for your browser or file manager, then retry.
4. On Android 13+, grant the notification permission if you want system notifications. You can skip it.
5. Install and launch Pocket Studio. Requires Android 7.0 (API 24) or newer.

The distributed APK is signed. If you previously installed a differently signed build, uninstall it first — Android will reject an update signed with another key.

### Verify the download (optional)

```powershell
Get-FileHash .\MediaFlow-Downloader.apk -Algorithm SHA256
```

Check the SHA-256 hash matches the release notes (`v1.2.0` SHA-256: `35A73088F33F6E540A2CE1ABEEA4B041D85AE1B357D3DD6C76EB3B53EA87A48F`).

## First run

1. **Storage.** By default, finished files go to the standard media collections:
   - `Movies/PocketStudio`
   - `Music/PocketStudio`
   - `Pictures/PocketStudio`
   - non-media files to `Downloads/PocketStudio`

   To use another folder, open **Settings → Storage & File Locations → Choose Directory** and pick a folder through the system picker. The grant is persisted.
2. **Paste a link.** Open Home, paste a URL, and tap **Analyze**. Use the share sheet from another app if you prefer.
3. **Pick a format.** Choose video quality, audio-only, or an individual carousel item.
4. **Watch it in Downloader.** Active transfers show progress, speed, and pause/resume controls.
5. **Find it in Library** or your gallery app.

## Troubleshooting

### “App not installed” or “Package appears to be invalid”

- Uninstall any existing Pocket Studio / MediaFlow build signed with a different key.
- Confirm you are on Android 7.0 or newer.
- Make sure the APK finished downloading (about 55 MB).
- Some file managers corrupt large APKs; download again with a browser.

### FFmpeg tools fail immediately

The app verifies `libffmpeg.so` in the native library directory. Failures usually mean:

- the APK was built without the native library for your ABI, or
- the device/emulator cannot execute the bundled binary.

Use the universal release APK and a physical device where possible. The error message from the tool screen is the most useful diagnostic.

### Instagram links fail

Instagram requires a login for most anonymous requests. Public posts sometimes resolve; stories, private accounts, and age-restricted posts usually do not. This is an upstream restriction, not a missing permission on your device.

### YouTube downloads fail with 403 or “no formats”

YouTube periodically changes its player response or blocks a client. Try another link, update to the latest release, or wait for an extractor update. The app tries InnerTube, Piped, and Invidious before giving up.

### Downloads stop when the app is minimized

Downloads run inside the app process in 1.0. Keep the app in the foreground for large files. Background/foreground-service downloads are on the roadmap.

### Files don’t appear in the gallery

- Check the storage location shown in Settings.
- If you chose a custom SAF folder, verify the folder still exists and the grant is valid; reselect it if needed.
- Some gallery apps cache aggressively; pull to refresh or reboot.

### Microphone or speech tools don’t work

Grant the microphone permission when prompted. Speech-to-text availability depends on the device’s speech recognition service; some devices require a language pack or network access for recognition.

## Uninstall

Uninstalling removes the app and its private database/cache. Files already written to `Movies/PocketStudio`, `Music/PocketStudio`, `Pictures/PocketStudio`, or your chosen SAF folder remain until you delete them.
