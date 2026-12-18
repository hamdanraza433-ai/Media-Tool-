<div align="center">

<img src="assets/banners/readme-header.png" alt="MediaFlow Downloader and Creative Studio — Download. Convert. Create. All on-device." width="100%" />

<br />

**A native Android media downloader and on-device creative suite.**
Paste a link, pick a quality, then trim, convert, compress, caption, or turn it into a mockup — without uploading your files anywhere.

<br />

[![Download APK](https://img.shields.io/badge/Download-APK_v1.1.0-0D7C66?style=for-the-badge&logo=android&logoColor=white)](https://github.com/hamdanraza433-ai/Media-Tool-/releases/latest/download/MediaFlow-Downloader.apk)
[![Installation](https://img.shields.io/badge/Read-Installation-0EA5E9?style=for-the-badge&logo=readme&logoColor=white)](docs/INSTALLATION.md)
[![Features](https://img.shields.io/badge/Explore-Features-C25E2A?style=for-the-badge&logo=bookstack&logoColor=white)](docs/FEATURES.md)

<br />

[![Release](https://img.shields.io/github/v/release/hamdanraza433-ai/Media-Tool-?style=flat-square&color=0D7C66&label=release)](https://github.com/hamdanraza433-ai/Media-Tool-/releases)
[![Downloads](https://img.shields.io/github/downloads/hamdanraza433-ai/Media-Tool-/total?style=flat-square&color=06B6D4)](https://github.com/hamdanraza433-ai/Media-Tool-/releases)
[![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#requirements)
[![Offline Tools](https://img.shields.io/badge/72%2B_Tools-On--Device-C25E2A?style=flat-square)](#media-tools)
[![License](https://img.shields.io/badge/License-Proprietary-334155?style=flat-square)](LICENSE)

</div>

> **Official Release Repository:** This public repository publishes verified Android APK releases, release notes, and user documentation for **MediaFlow Downloader & Studio**.

---

## Why MediaFlow

Most downloaders stop at “save file”. MediaFlow keeps going.

| Capability | What it means |
|---|---|
| **One intake, many sources** | YouTube, Instagram, TikTok, Facebook, X/Twitter, Pinterest, Reddit, and direct media links share a single analyser and format picker. |
| **A real download manager** | Concurrent queue, live progress and speed, pause/resume, collision-safe names, and persistent local history. |
| **72 media tools** | 22 video, 28 audio, and 22 image tools — running completely offline on your phone. |
| **A sticker studio** | Turn a clip into an animated GIF, a 512 × 512 WhatsApp sticker, a Telegram sticker, or a square GIF. |
| **Four mockup studios** | WhatsApp chats and statuses, X/Twitter posts and threads, newspaper front pages and TV alerts, and Instagram/TikTok posts and reels. |
| **Private by construction** | No accounts, no ads, no analytics, no telemetry. Processing stays on your device; cloud backup is disabled. |

---

## Download

Get the latest signed Android APK directly from GitHub Releases:

- **Latest Release Page:** [Releases → Latest](https://github.com/hamdanraza433-ai/Media-Tool-/releases/latest)
- **Direct APK Link:**
```text
https://github.com/hamdanraza433-ai/Media-Tool-/releases/latest/download/MediaFlow-Downloader.apk
```

1. Download `MediaFlow-Downloader.apk` (`~55 MB`).
2. Allow **Install unknown apps** for your browser or file manager if Android prompts.
3. Install and launch. Requires **Android 7.0 (API 24)** or newer.

See [Installation](docs/INSTALLATION.md) for storage setup, SHA-256 verification, and troubleshooting.

### Requirements

| Requirement | Value |
|---|---|
| Android | 7.0 (API 24) or newer |
| Architecture | Universal APK (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`) |
| Size | ~55 MB (`54,923,224` bytes for `v1.1.0`) |
| Network | Needed for link analysis and downloading; all editing tools work offline |
| Permissions | Internet and network state; notifications and microphone are optional |

---

## What’s inside

<img src="assets/banners/feature-graphic.png" alt="MediaFlow feature graphic: download from 8 sources, manage a queue and library, convert with 72+ tools, and create mockups" width="100%" />

### Downloader

- URL analysis with title, author, thumbnail, duration, and available qualities
- Video, audio-only, image, and multi-item carousel selection
- Direct-link and OpenGraph fallback for pages outside the named platforms
- Android Share-sheet intake and clipboard URL detection
- Separate video + audio streams automatically muxed into MP4
- M4A stream copy or WAV decode for audio-only requests
- Files saved cleanly to Gallery / MediaStore or a custom folder of your choice

### Download manager

- Queue with 3 concurrent transfers by default
- Live progress bar, speed, ETA, and per-item status
- Pause, resume, and cancel within the active session
- HTTP range resume when the server supports partial content
- Persistent local history and a built-in Library browser
- Quick Share and Open support directly from Library

### Media tools

| Suite | Count | Highlights |
|---|---:|---|
| **Video** | 22 | Convert, compress, trim, merge, split, crop, rotate, reverse, speed, FPS/aspect, deshake, extract/mute audio, GIF, animated WebP, frames, contact sheet, subtitles, metadata, batch |
| **Audio** | 28 | Convert, compress, trim, merge, split, reverse, speed, gain, normalize, silence removal, fades, mono/stereo, denoise, voice enhance, EQ, hum filter, record, TTS, STT, ID3/artwork, ringtone, analysis, Base64, compare, dedupe, batch |
| **Image** | 22 | Convert, compress, resize, crop, AI background removal, chroma key, background replace, rotate/flip, blur/sharpen, watermark, borders, colour adjust, upscale, EXIF view/strip, palette, Base64, images→PDF, dedupe, compare, batch |
| **Stickers** | 4 modes | Animated GIF, WhatsApp sticker (`512 × 512`), Telegram sticker, square GIF sticker |
| **Mockups** | 4 studios | WhatsApp (1-on-1, Group, Channel, Status), X/Twitter (Post, Thread, Profile, Quote/Reply), Breaking News & Broadsheet Newspaper (RTL/Urdu support), Instagram & TikTok Posts/Reels |

The full capability matrix, supported formats, and honest limitations are documented in [docs/FEATURES.md](docs/FEATURES.md).

---

## Platform support

| Platform | Status | What normally works |
|---|---|---|
| YouTube | Supported, upstream-dependent | MP4 video and M4A/WAV audio with automatic fallbacks |
| Instagram | Supported (Public) | Public posts, reels, photos, carousels, and `/share/` links (`Private/Stories` require login) |
| TikTok | Supported | Public videos, photo carousels, and audio |
| X / Twitter | Supported | Public post video, images, and GIFs |
| Facebook | Limited | Public videos and reels |
| Pinterest | Supported | Public image and video pins |
| Reddit | Supported | Public post video, images, and galleries |
| Direct media | Supported | Any `http(s)` image, audio, or video file |

Private, deleted, login-required, age-restricted, and DRM-protected content is outside the app’s scope. Extraction relies on public endpoints that can change without notice. See [docs/FAQ.md](docs/FAQ.md#why-does-instagram-fail).

---

## What’s new in v1.1.0

- **Instagram Extraction Fix:** Upgraded public post, reel, photo, carousel, and `/share/` link extraction via Instagram Polaris Web GraphQL (`Private/Stories` remain login-restricted).
- **Editorial Material 3 Redesign:** Refreshed the entire UI with Deep Pine Teal (`#0D7C66`), Warm Terracotta (`#C25E2A`), Warm Studio Ivory (`#FAF9F6`), and True Obsidian Charcoal (`#0E0F11`) surfaces.
- **High-Fidelity Real-App Mockup Studios:** Upgraded WhatsApp, X/Twitter, Instagram/TikTok, and News/Newspaper renderers with crisp vector icons, scalloped verification badges, gradient rings, curved message tails, micro-doodle wallpaper texture, and paper-grain overlays.

See [CHANGELOG.md](CHANGELOG.md) for the complete version history.

---

## Privacy & permissions

| Permission | Why |
|---|---|
| `INTERNET`, `ACCESS_NETWORK_STATE` | Analyse links and download media |
| `POST_NOTIFICATIONS` | Optional; reserved for upcoming download notifications |
| `RECORD_AUDIO` | Optional voice recorder and speech tools |
| Storage (API ≤ 28/32 only) | Read/write on older Android versions |

- No accounts, advertising, analytics, crash reporting, or telemetry.
- History, preferences, and drafts stay locally on your device; Android backup is disabled.
- Files are saved to `Movies/MediaDownloader`, `Music/MediaDownloader`, `Pictures/MediaDownloader`, or a custom folder you pick.
- See [docs/PRIVACY.md](docs/PRIVACY.md) for full details.

---

## FAQ

- [Is MediaFlow free?](docs/FAQ.md#is-mediaflow-free)
- [Why does Instagram fail?](docs/FAQ.md#why-does-instagram-fail)
- [Where are my files saved?](docs/FAQ.md#where-are-my-files-saved)
- [Do the Settings switches work?](docs/FAQ.md#do-the-settings-switches-work)
- [Why is the APK about 55 MB?](docs/FAQ.md#why-is-the-apk-about-55-mb)

More answers in [docs/FAQ.md](docs/FAQ.md).

---

## Support & Security

- Found a bug or broken link extractor? Open an issue in [Issues](https://github.com/hamdanraza433-ai/Media-Tool-/issues).
- Found a security vulnerability? Report it privately through [GitHub Security Advisories](https://github.com/hamdanraza433-ai/Media-Tool-/security/advisories/new). See [SECURITY.md](SECURITY.md).

---

## License & Disclaimer

Copyright © 2026 Hamdan Raza. **All rights reserved.** See [LICENSE](LICENSE).

MediaFlow is not affiliated with YouTube, Instagram, TikTok, X, Facebook, Pinterest, Reddit, or WhatsApp. All trademarks belong to their respective owners. MediaFlow does not host or own any media — use it only for content you own or are authorized to download, and comply with copyright law and each platform’s terms of service. The software is provided “as is”, without warranty of any kind.
