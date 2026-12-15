<p align="center">
  <img src="app/src/main/res/drawable-nodpi/brand_icon_legacy.png" width="96" alt="SwiftTV app icon">
</p>

<h1 align="center">SwiftTV</h1>

<p align="center"><strong>A lightweight, local-first live-stream player for Android TV — no bundled content sources</strong></p>

<p align="center">
  <a href="https://morangse.github.io/SwiftTV/"><strong>Website</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/morangse/SwiftTV/releases/download/v0.4.5/SwiftTV-0.4.5.apk"><strong>Download SwiftTV 0.4.5</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/morangse/SwiftTV/releases/download/v0.4.5/SwiftTV-Lite-0.4.5.apk"><strong>Download SwiftTV Lite (Android 4.4+)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/morangse/SwiftTV/releases/tag/v0.4.5">Release notes</a>
  &nbsp;·&nbsp;
  <a href="#install--import">Quick start</a>
  &nbsp;·&nbsp;
  <a href="README.zh-CN.md">中文说明</a>
</p>

<p align="center">Standard: Android 6.0+ (API 23) &nbsp;·&nbsp; Lite: Android 4.4+ (API 19) &nbsp;·&nbsp; Bundled FFmpeg audio decoding &nbsp;·&nbsp; Apache-2.0</p>

> **Positioning:** SwiftTV is a **pure player shell**. The app and its source code bundle, preset, and distribute **no** third-party live sources, channel lists, or media content. Every playlist, stream URL, and programme guide is added, hosted, or pushed by the user.

<p align="center">
  <img src="docs/screenshots/channel-gallery.jpg" width="900" alt="SwiftTV transparent channel gallery over playing video">
</p>

<p align="center"><sub>Press OK or tap the screen during playback to open the two-column channel drawer.</sub></p>

## Key features

| Feature | Description |
| :--- | :--- |
| **Scan-to-pair source import** | On first launch (or when the channel list is empty), SwiftTV shows a **LAN pairing QR code**. Scan it with a phone browser — or use the [SwiftTV Installer](installer/) companion app — to push a subscription URL, a single-channel `.m3u8`, or a local playlist file from your phone. No typing long URLs with a TV remote. |
| **Auto-sync on launch, broad codec support** | Remote subscriptions refresh in the background at startup (can be disabled). Both builds bundle an **FFmpeg audio-decoding extension** for MP2 / AC-3 / E-AC-3 audio tracks common in IPTV multicast, so streams never play silent. |
| **Concurrent stream racing** | Channel changes never wait on a single slow line: up to **3 hosts are probed concurrently** (2.5 s timeout, ≤4 KB header read), the fastest playable stream wins and the rest are cancelled. Tiered watchdogs (3.5 s no-track, 7.5 s first-frame) with exponential-backoff cooldown handle stalls. |
| **Protocol-aware routing** | Detects global IPv6 connectivity (`LinkProperties`) in real time and schedules multi-line channels by policy: auto / IPv6-first / IPv4-first / fastest-history. |
| **Remote-first transparent UI** | D-pad browses focus, OK switches — full-screen, unobstructed. The left two-column drawer integrates channel groups, `0`-key jump-to-current, in-place line/favourite details, and settings (4-step senior large-text mode, pure-black theme, XMLTV guide). |
| **Speed tests & redacted diagnostics** | Per-channel and per-group line speed tests; scan a QR code to export a diagnostics JSON with paths and keys redacted, for troubleshooting network and decoder issues. |

| Lines & favourites | In-drawer settings |
| :---: | :---: |
| [<img src="docs/screenshots/channel-details.jpg" width="430" alt="Channel details: favourites, programme, lines and first-frame results">](docs/screenshots/channel-details.jpg) | [<img src="docs/screenshots/control-center.jpg" width="430" alt="Settings: playback, boot behaviour and M3U subscriptions">](docs/screenshots/control-center.jpg) |
| Switch backup lines, run speed tests, or favourite — in place. | Manage M3U/HLS import, programme guide, large-text mode and boot restore in the same drawer. |

<sub>Screenshots from an emulator test environment; demo footage from NASA SVS <a href="https://svs.gsfc.nasa.gov/30180/">30180</a>.</sub>

## Engineering highlights

- **Two product flavours from one codebase:** `standard` (Android TV 6.0+, Media3 1.11, OkHttp 4.12) and `lite` (Android 4.4+, Media3 1.4.1, OkHttp 3.12, TLS 1.2 compatibility layer for API 19, zero-effect flat `SurfaceView` rendering) for legacy TVs and operator set-top boxes.
- **Resilience-first playback:** concurrent host probing, tiered watchdogs, exponential-backoff cooldown, and defensive codec retry (e.g., H.265 4K50) driven by real user reports.
- **Tested:** 150+ unit tests across both flavours (catalogue parsing, network racing, playback recovery), plus lint in the release pipeline.
- **Privacy by design:** no accounts, no telemetry; diagnostics export is user-initiated and redacted.

## Install & import

1. **Pick the build for your TV:**
   - **Standard (Android 6.0+ / API 23):** [SwiftTV-0.4.5.apk](https://github.com/morangse/SwiftTV/releases/download/v0.4.5/SwiftTV-0.4.5.apk) (`app.swifttv.player`) — full interface and concurrent-racing experience.
   - **Lite (Android 4.4+ / API 19):** [SwiftTV-Lite-0.4.5.apk](https://github.com/morangse/SwiftTV/releases/download/v0.4.5/SwiftTV-Lite-0.4.5.apk) (`app.swifttv.player.lite`, installs alongside Standard) — all playback, racing, FFmpeg audio, auto-sync and QR-import features with lightweight rendering and low-memory buffering.
   - Checksums in [SHA256SUMS.txt](https://github.com/morangse/SwiftTV/releases/download/v0.4.5/SHA256SUMS.txt). The **SwiftTV Installer** phone app can also push the APK over LAN — no USB drive needed.
2. **Pair on first launch:** with no channels imported, SwiftTV shows the phone-pairing QR code plus quick entries (manual URL / local file / settings).
3. **Push sources from your phone (recommended):**
   - **Option A — phone browser:** on the same Wi-Fi, scan the on-screen QR code, paste a remote `.m3u` / single-channel `.m3u8` URL or upload a local `.m3u/.m3u8` file, send, and confirm on the TV.
   - **Option B — Installer app:** connect to the TV and push a subscription URL, single-channel link, or local file in one tap; the TV shows a confirmation dialog.
4. **Single-channel links:** a lone `.m3u8` (media or master playlist) or `.ts`/`.flv` URL is auto-recognised as a "direct channel" group. Local relative-segment playlists without a base URL prompt you to use an online URL instead.

> A format sample for building your own list: [samples/example.m3u](samples/example.m3u).

## Companion installer app

The [`installer/`](installer/) folder is a standalone Android phone app (**SwiftTV Installer 1.1.5**) that installs SwiftTV over LAN ADB and pushes sources to the TV:

- Scans the local subnet for port `5555` and discovers Android 11+ wireless-debugging devices via mDNS
- Manual IP entry, automatic authorisation retry, 6-digit pairing code (SPAKE2 + Conscrypt), and signature-conflict reinstall handling
- Bundles the SwiftTV 0.4.5 APK, or installs any local APK you pick
- **Source pushing:** paste an M3U subscription / single-channel `.m3u8` link (optional list name and EPG) or pick a local file (hosted briefly on LAN with a one-time token) and wake the TV's import confirmation

Build (standalone Gradle project):

```powershell
cd installer
.\gradlew.bat :app:assembleRelease --no-daemon
```

Or use `.\scripts\build-installer.ps1`. See [installer/README.md](installer/README.md).

## Remote controls

| Screen | Action | Effect |
| :--- | :--- | :--- |
| Full-screen playback | <kbd>↑</kbd> / <kbd>↓</kbd> or channel keys | Change channel (↓ next, ↑ previous by default; reversible in settings) |
| Full-screen playback | <kbd>OK</kbd> / <kbd>←</kbd>, or tap screen | Open the two-column channel drawer |
| Full-screen playback | <kbd>→</kbd> | Open current channel's lines & favourites |
| Full-screen playback | <kbd>Menu</kbd> | Jump to drawer Settings, or collapse it |
| Full-screen playback | Number keys | Jump by global channel number |
| Channel drawer | D-pad / page keys / <kbd>0</kbd> | Select group or channel, page quickly, `0` locates the playing channel; <kbd>→</kbd> shows lines & favourites in place |
| Any menu | Back, or tap outside the drawer | Go back / close menu |

## Build from source

Requires JDK 17, Android SDK Platform 36 and Build Tools 36:

```powershell
.\gradlew.bat :app:testStandardDebugUnitTest :app:testLiteDebugUnitTest :app:lintStandardDebug :app:lintLiteDebug :app:assembleStandardRelease :app:assembleLiteRelease
```

4K / HEVC decoding depends on TV hardware; check **Settings → Hardware decoding capability** on device. Signing, verification and privacy details: [docs/BUILD.md](docs/BUILD.md), [docs/DEVICE.md](docs/DEVICE.md). Licensed under [Apache-2.0](LICENSE); third-party notices in [NOTICE](NOTICE).
