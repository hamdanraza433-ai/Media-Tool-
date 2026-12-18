# Changelog

All notable releases of **MediaFlow Downloader & Studio** are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and releases follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-18

### Added

- Brand system: master logo, README header, social preview, and feature graphic.
- User documentation suite: features matrix, installation guide, FAQ, and privacy policy.
- WhatsApp modern 2025/2026 light/obsidian header toggle, `"Today"` date divider pill, and dense micro-doodle wallpaper texture.

### Changed

- **Instagram Extraction Engine**: Upgraded public Instagram extraction to support posts, reels, photos, carousels, and `/share/` links reliably without failing on login-walled embeds.
- **UI & Visual Design**: Redesigned with an editorial Material 3 palette — Deep Pine Teal (`#0D7C66`), Warm Terracotta (`#C25E2A`), Warm Studio Ivory (`#FAF9F6`), and True Obsidian Charcoal (`#0E0F11`) with crisp 1dp bordered cards.
- **Real-App Mockup Fidelity**: Upgraded X/Twitter, Instagram/TikTok, WhatsApp, and Breaking News / Newspaper generators with native vector action icons, verification burst badges, Instagram gradient rings, curved message bubble tails, voice note avatar/mic badges, newsprint paper grain, and angled broadcast lower-third ribbons.

### Fixed

- Broken Instagram link extraction on public posts, reels, and share links.
- Documentation claims aligned accurately with shipped features (`v1.1.0`, `versionCode 2`).

## [1.0.0] - 2026-12-13

The first public, signed APK release.

### Added

- Downloader for YouTube, Instagram, TikTok, Facebook, X/Twitter, Pinterest, Reddit, and direct media links.
- Quality selection, audio-only extraction, image downloads, and multi-item carousel breakdowns.
- Concurrent download queue with live progress, speed, pause/resume, cancel, and HTTP range resume.
- Local download history and a built-in Media Library browser.
- Gallery / MediaStore output (`Movies/MediaDownloader`, `Music/MediaDownloader`, `Pictures/MediaDownloader`, `Downloads/MediaDownloader`) and custom folder picker support.
- Android Share-sheet URL intake and clipboard detection.
- 22 video tools (convert, compress, trim, merge, split, crop, rotate, reverse, speed, FPS/aspect, deshake, audio extraction/mute, GIF, animated WebP, frame extraction, contact sheet, subtitles, metadata, batch).
- 28 audio tools (convert, compress, edit, enhance, record, TTS/STT, tags/artwork, ringtone, analysis, Base64, comparison, duplicate detection, batch).
- 22 image tools (convert, compress, resize, crop, AI background removal, chroma key, background replacement, effects, upscaling, EXIF, PDF, Base64, duplicate detection, batch).
- GIF & Sticker Studio with WhatsApp/Telegram `512 × 512` WebP and square GIF modes.
- Four mockup studios: WhatsApp, X/Twitter, Breaking News / Newspaper, and Instagram/TikTok.
- Material 3 light/dark themes, optional dynamic colour, and five-tab navigation.
- In-app privacy policy, terms, and open-source licence dialogs.

### Known issues

- Downloads run while the app is open; Android may stop transfers if backgrounded under memory pressure.
- Download notifications are not yet active despite the optional permission prompt.
- Some Settings switches are placeholders for future updates (see [docs/FEATURES.md](docs/FEATURES.md)).
- Instagram stories, private accounts, and login-gated content cannot be downloaded without signing in.
- Bundled FFmpeg does not support H.265, VP9/VP8, WEBM output, OGG/Vorbis, or Opus (marked unsupported in-app).
- Universal APK (~55 MB) bundles all CPU architectures.

[1.1.0]: https://github.com/hamdanraza433-ai/Media-Tool-/releases/tag/v1.1.0
[1.0.0]: https://github.com/hamdanraza433-ai/Media-Tool-/releases/tag/v1.0.0
