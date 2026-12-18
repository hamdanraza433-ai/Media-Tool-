<div align="center">

<img src="assets/banners/readme-header.png" alt="Pocket Studio — Download. Create. Transform." width="100%" />

<br />

**Pocket Studio — Download. Create. Transform.**
A native Android media workstation with a multi-platform downloader, 72 offline processing utilities, Sticker Studio, and 4 mockup studios — running completely on your device.

<br />

[![Download APK](https://img.shields.io/badge/Download-APK_v1.2.0-176B58?style=for-the-badge&logo=android&logoColor=white)](https://github.com/hamdanraza433-ai/Media-Tool-/releases/latest/download/MediaFlow-Downloader.apk)
[![Installation](https://img.shields.io/badge/Read-Installation-0EA5E9?style=for-the-badge&logo=readme&logoColor=white)](docs/INSTALLATION.md)
[![Features](https://img.shields.io/badge/Explore-Features-D97745?style=for-the-badge&logo=bookstack&logoColor=white)](docs/FEATURES.md)

<br />

[![Release](https://img.shields.io/github/v/release/hamdanraza433-ai/Media-Tool-?style=flat-square&color=176B58&label=release)](https://github.com/hamdanraza433-ai/Media-Tool-/releases)
[![Downloads](https://img.shields.io/github/downloads/hamdanraza433-ai/Media-Tool-/total?style=flat-square&color=06B6D4)](https://github.com/hamdanraza433-ai/Media-Tool-/releases)
[![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#requirements)
[![Offline Tools](https://img.shields.io/badge/72%2B_Tools-On--Device-D97745?style=flat-square)](#media-tools)
[![License](https://img.shields.io/badge/License-Proprietary-334155?style=flat-square)](LICENSE)

</div>

> **Official Release Repository:** This public repository distributes verified Android APK releases, release notes, and user documentation for **Pocket Studio**.

---

## Why Pocket Studio

Most downloaders stop at “save file”. Pocket Studio combines a full download manager with a complete on-device media workstation.

| Capability | What it means |
|---|---|
| **One intake, many sources** | YouTube, Instagram, TikTok, Facebook, X/Twitter, Pinterest, Reddit, and direct media links share a single analyser and format picker. |
| **A real download manager** | Concurrent queue, live progress and speed, pause/resume, collision-safe names, and persistent local history. |
| **72 media tools** | 22 video, 28 audio, and 22 image utilities with dedicated timelines, waveforms, before/after views, and offline execution. |
| **Sticker Studio** | Convert video clips on a `512 × 512` transparency canvas into animated GIF, WhatsApp, or Telegram stickers. |
| **Four mockup studios** | High-resolution PNG/JPG generators for WhatsApp, X/Twitter, Breaking News / Broadsheet Newspapers, and Instagram/TikTok. |
| **Private by construction** | No accounts, no ads, no analytics, no telemetry. All processing stays on your device. |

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
3. Install and launch **Pocket Studio**. Requires **Android 7.0 (API 24)** or newer.

See [Installation](docs/INSTALLATION.md) for storage setup, SHA-256 verification, and troubleshooting.

### Requirements

| Requirement | Value |
|---|---|
| Android | 7.0 (API 24) or newer |
| Architecture | Universal APK (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`) |
| Size | ~55 MB |
| Network | Needed for link analysis and downloading; all editing tools work offline |
| Permissions | Internet and network state; notifications and microphone are optional |

---

## What’s inside

<img src="assets/banners/feature-graphic.png" alt="Pocket Studio feature graphic: Downloader, 72 Media Tools, and Sticker + Mockup Studios" width="100%" />

### Downloader & Queue

- URL analysis with title, author, thumbnail, duration, and available qualities
- Video, audio-only, image, and multi-item carousel selection
- Android Share-sheet intake and clipboard URL detection
- Separate video + audio streams automatically muxed into MP4
- Active / Completed / Failed segmented queue with pause, resume, cancel, and HTTP range resume
- Persistent local history and Media Library browser saved under `PocketStudio` media folders or your custom SAF folder

### Media tools

| Suite | Count | Highlights |
|---|---:|---|
| **Video** | 22 | Timeline trimmer, before/after size estimator compressor, format/codec router, merger, splitter, crop/aspect frame, rotator, reverse, speed, deshake, audio extract/mute, GIF, animated WebP, frames, contact sheet, subtitles, metadata, batch |
| **Audio** | 28 | Waveform-overlay trimmer & ringtone maker, format/bitrate router, compressor, merger, splitter, reverse, tempo, gain, loudness normalizer, silence removal, fade in/out, mono/stereo, denoise, voice enhance, 2-band EQ, hum filter, recorder, TTS, STT, ID3/artwork, volume analyzer, Base64, compare, duplicate finder, batch |
| **Image** | 22 | Format/quality converter & compressor, visual resizer & cropper, on-device ML Kit background remover, chroma key, background replace, rotate/flip, blur/sharpen, watermark, borders, color adjust, upscaler, EXIF inspector/stripper, palette extractor, Base64, images→PDF, compare, duplicate scan, batch |
| **Stickers** | 4 modes | `512 × 512` WhatsApp WebP, Telegram WebP, Animated GIF, and Square GIF on transparency preview canvas |
| **Mockups** | 4 studios | WhatsApp (1-on-1, Group, Channel, Status), X/Twitter (Post, Thread, Profile, Quote/Reply), Breaking News & Broadsheet Newspaper (RTL/Urdu support), Instagram & TikTok Posts/Reels |

Full capability details and limitations are documented in [docs/FEATURES.md](docs/FEATURES.md).

---

## What’s new in v1.2.0

- **Complete Rebranding to POCKET STUDIO** (*Download. Create. Transform.*): new geometric launcher icon, cold-start dark/light splash screens, Settings/About branding, `PocketStudio` output folders, and updated studio defaults.
- **Workstation Visual Design System**: Warm `#F5F3EE` studio paper / `#FFFFFF` panel light mode and `#111312` obsidian dark mode with Deep Pine (`#176B58`), Terracotta (`#D97745`), restrained radii, 1dp hairline dividers, and tabular telemetry readouts.
- **Home Global Search & Tool-Specific Interfaces**: Instant Home search across all 72 tools + mockup studios + saved media, plus dedicated interfaces tailored to each Video, Audio, Image, and Sticker workspace.

See [CHANGELOG.md](CHANGELOG.md) for the complete version history.

---

## Support & Security

- Open bug reports in [Issues](https://github.com/hamdanraza433-ai/Media-Tool-/issues).
- Report security issues privately via [GitHub Security Advisories](https://github.com/hamdanraza433-ai/Media-Tool-/security/advisories/new). See [SECURITY.md](SECURITY.md).

---

## License & Disclaimer

Copyright © 2026 Hamdan Raza. **All rights reserved.** See [LICENSE](LICENSE).

Pocket Studio is not affiliated with YouTube, Instagram, TikTok, X, Facebook, Pinterest, Reddit, or WhatsApp. All trademarks belong to their respective owners. Pocket Studio does not host or own any media — use it only for content you own or are authorized to download.
