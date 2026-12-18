# Security Policy

## Supported versions

Security fixes are prioritized for the latest published APK release (`1.2.x`). Older builds may not receive fixes.

## Reporting a vulnerability

**Do not publish vulnerability details in a public issue.**

Report privately through GitHub Security Advisories:

https://github.com/hamdanraza433-ai/Media-Tool-/security/advisories/new

Include:

- affected feature and app version
- Android version and device model if relevant
- steps to reproduce
- expected vs. actual behaviour
- screenshots or details that do not expose private links, cookies, or personal media

You will receive an acknowledgement through the advisory thread. Please allow time to reproduce and prepare a fix before public disclosure.

## Scope

Security fixes are prioritized for:

- Android application behaviour and exported components
- URL parsing, redirects, and content extraction
- Download, file naming, and storage handling
- Clipboard, share intents, and permission handling
- On-device media processing

Out of scope:

- Platforms blocking anonymous extraction, or content that requires a login
- DRM circumvention requests
- Third-party mirror availability
- Issues that require a rooted device or a modified APK

## Dependency and platform risk

The app relies on public platform endpoints and community mirrors for link resolution. It does not send account credentials to them, and parses responses strictly as untrusted data.
