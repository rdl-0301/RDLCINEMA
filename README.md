# RDLCINEMA

**Independent third-party Android TV & Google TV media client compatible with Plex and Jellyfin servers.**  
Built for couch D-pad navigation, Direct Play playback, vector `libass` ASS/SSA subtitles, and wide audio codec support.

> **Latest Download:** Grab the APK from the [**Releases**](https://github.com/rdl-0301/RDLCINEMA/releases/latest) page.

---

## Screenshots

*(Captured live using a self-hosted Jellyfin prototype library with original copyright-free titles and artwork.)*

| Splash & Brand | Profile Picker |
| --- | --- |
| ![Splash](screenshots/01-splash.png) | ![Profile Picker](screenshots/02-profile-picker.png) |

| Home & Frosted Top Bar | Movie Detail |
| --- | --- |
| ![Home](screenshots/03-home.png) | ![Movie Detail](screenshots/04-movie-detail.png) |

| Series Detail (Season 1) | Player OSD & Stream Badges |
| --- | --- |
| ![Series Detail](screenshots/05-series-detail.png) | ![Player OSD](screenshots/06-player-osd.png) |

| Search & Cast Filmography | Live Subtitle Styling |
| --- | --- |
| ![Search & Cast Filmography](screenshots/07-search-filmography.png) | ![Subtitles Settings](screenshots/08-subtitles-settings.png) |

---

## Highlights

- **Multi-Server Support:** Connect via QR/PIN OAuth, QuickConnect, or server URL + credentials with PIN-protected user profiles and quick profile/server switching.
- **Direct Play First:** Hardware-prioritized Media3 playback paired with FFmpeg decoders (`DTS`, `TrueHD`, `EAC3/AC3`, `FLAC`, `Vorbis`) and optional HDMI audio passthrough.
- **Vector ASS/SSA + Styled Subtitles:** Native `libass` rendering for styled subtitles plus customizable SRT/text subtitles with font, size, color, edge shadow, and live preview in Settings.
- **TV-First Dark UI:** Matte monochrome interface with Apple TV-style frosted top capsule navigation (`Haze` backdrop blur on Android 12+ with smooth fallback on Android 8–11), poster-reactive ambient lighting, alphabet-jump library browser, and modal PIN unlock popup.
- **Rich Media Details:** Movie & Series pages with resume / next episode, season strips, cast & crew, related items, reviews, and IMDb / TMDB / Rotten Tomatoes (Fresh, Certified Fresh, Rotten, Popcornmeter, Verified Hot) badges.
- **Built-in Player Tools:** Auto-hiding OSD, mini seek bar on Left/Right D-pad seek, interactive chapter timeline, audio sync delay, display scale modes, keep-screen-awake, and **Stats for Nerds**.

---

## Requirements

- **Android TV / Google TV** running **Android 8.0 (API 26)** or newer
- A compatible self-hosted media server

---

## Installation

### Option 1 — Via Downloader / File Manager on TV
1. Download the latest `RDLCINEMA-v*.apk` from [**Releases**](https://github.com/rdl-0301/RDLCINEMA/releases/latest).
2. Enable **Install unknown apps** for your browser / file manager / Downloader app in Android TV settings.
3. Open and install the APK.

### Option 2 — Sideload via ADB
```bash
adb connect <TV_IP_ADDRESS>:5555
adb install -r RDLCINEMA-v1.0.0.apk
```

---

## Bug Reports & Feature Requests

Found a playback issue, D-pad focus quirk, or layout bug on your TV/STB?  
Please open an [**Issue**](https://github.com/rdl-0301/RDLCINEMA/issues) with:
- Device model & Android TV version
- Media server type & version
- Steps to reproduce (and media codec/subtitle format if playback-related)

---

## Disclaimer

RDLCINEMA is an independent third-party application and is **not** affiliated with, endorsed by, or sponsored by Plex Inc. or the Jellyfin project. All product names, trademarks, and registered trademarks are property of their respective owners.
