# Cablarr

A cable-box style whole-home IPTV, On Demand, DVR, and Camera NVR platform for Android TV, Google TV, Android Phones/Tablets (`Android 7.0+`), Windows Media Center, Linux HTPC, macOS, and CablarrOS.

**Latest: 2.0.5 (`versionCode 15`)** · [Download cablarr.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr.apk) · [Versioned APK (cablarr-2.0.5.apk)](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-2.0.5.apk)

## What's new in 2.0.5

- **Global Hardware App-Button Remapper & 15 Cablarr-Branded 3D Remotes**: Remap Netflix, YouTube, Disney+, Paramount+, Star, color keys, or any custom remote button (`Settings > System > Remote buttons`, with 1-click **Apply Cablarr 4-button preset** & **Capture any remote button…**), backed by a minimal key-filter AccessibilityService and auto-detected device remote guides (onn G10/4K Pro, Google TV/G10/G20, TiVo Stream 4K & S6A Peanut, G20S Pro BT, DirecTV Gemini, Dish AirTV, Verizon Stream, Formuler/BuzzTV, NVIDIA SHIELD, Xiaomi Mi, Smart TV).
- **Fast Low-RAM Dispatcharr EPG, Hub Tuner Lease Fix & Unified DVR**: Requests `&days=1`/`&days=2` XMLTV on Dispatcharr with a bounded string pool so 2 GB boxes load huge lineups fast with low heap usage; fixes Hub tuner-lease preemption on Guide-to-player launches; routes *Record now* and *Time slot* recordings through Dispatcharr's DVR when configured.
- **3-Row TV Home Scaling & Clean Top Bar**: Balanced TV compact tile, card, and scoreboard scaling fits `Cablarr Apps`, `My apps`, and `Right now` (animated Weather, live sports scores, Sports Hub, and On now) comfortably above the bottom `KeyHints` bar with zero vertical or horizontal text cutoff. Top-bar Now Playing strictly checks local audio playback so remote Spotify Connect or paused sessions on other devices never clutter the TV bar.
- **Full Mobile Touch Video HUD, Deck Swipe & Phone QR Source Setup**: Translucent touch player HUD (`48dp+` targets: Back, Send to TV Follow-Me, PiP, Touch Lock, `−15s`/`Play`/`+15s`, Subtitles, Audio, Mirror, Options, 4 s auto-hide), smooth mobile horizontal deck swipes, non-blocking *Get started with Cablarr* Home onboarding when no sources are configured, and 1-click **Paste from your phone (QR)** inside *Add a source*.
- **Smooth Guide Fling, Jump to Now, Group Search & Live Status Captions**: Added `OverScroller` touch fling + axis locking on the EPG grid, floating **Jump to Now** pill when scrolled `> 1h` ahead, quick `Filter groups…` search on large lineups, dynamic short-cell padding & marquee program titles, live status captions on Home utility tiles & Settings (`Sources` + `Cablarr Hub`), and consistent touch/TV `KeyHints` across DVR, Details, Guide, On Demand, and Multi-View.
- **Interactive Remote & Touch Shortcuts Guide, Kids Safe Mode & Voice Execution**: Added **Settings > System > Remote & touch guide** (also in Quick Controls) with an animated vector remote highlight and demo clip playback, 1-click **Kids safe mode** (PIN-guarded exit), and live voice command execution in Search (`Tune 105`, `Show Front Door camera`, `Put on Eagles game`, `Record Jeopardy`, `Play on YouTube / YouTube Music`).
- **Desktop 10-Foot Spatial Navigation, Cablarr Hub Branding & CablarrOS Graphical Kiosk**: Upgraded Desktop 10-Foot UI with geometric arrow-key focus navigation, glowing focus rings, Camera Wall previews, inline `.env` Configuration Wizard, and official Cablarr coax-C SVG logo & favicon across both Cablarr Hub and Desktop UI, plus a Wayland `cage` graphical kiosk shell (`cablarr.kiosk=graphical|console`) for CablarrOS.

## Install

- **From a computer:** turn on network debugging on the box/device, then `adb install -r cablarr.apk`.
- **On the box or phone:** in a browser or downloader app allowed to install unknown apps, open
  `https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr.apk`.

## Updates

Cablarr checks here once a day and offers each new version by itself (`Settings > System > About > Check for updates`). Android asks before it installs.

## Previous Releases (Retained)

- **2.0.0** · [Download cablarr-2.0.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-2.0.0.apk)
- **1.7.0** · [Download cablarr-1.7.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.7.0.apk)
- **1.6.0** · [Download cablarr-1.6.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.6.0.apk)
- **1.5.0** · [Download cablarr-1.5.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.5.0.apk)
- **1.4.0** · [Download cablarr-1.4.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.4.0.apk)
- **1.3.0** · [Download cablarr-1.3.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.3.0.apk)
- **1.2.0** · [Download cablarr-1.2.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.2.0.apk)
- **1.0.0-beta1 (Legacy Zapparr)** · [Download zapparr.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/zapparr.apk)

## Checksums (SHA-256)

- **2.0.5** (`cablarr.apk` / `cablarr-2.0.5.apk`): `a1f6be47d1cbbdb4af7ff309fee095dd5080ea175618f829b38c39f49c61d60f`
- **2.0.0** (`cablarr-2.0.0.apk`, retained): `288db9bc921e204e4c6abde60c52ea4f970de5640cd348791e0b25aef6504343`
- **1.7.0** (`cablarr-1.7.0.apk`, retained): `4e9b935c4d7a3b6da2f8de9fd4d510ec4f9bd0055e5c34b464a421d304584e17`
- **1.6.0** (`cablarr-1.6.0.apk`, retained): `8bf27e33cb58d6ad7fa47c84547ad25b307cdc0ce75612dfaee6ce76def2fa8d`
- **1.5.0** (`cablarr-1.5.0.apk`, retained): `b44d423d672bf9ebda8716c6330a83e9783f0f1711f0f61f7fa7ccb227268ae5`
- **1.4.0** (`cablarr-1.4.0.apk`, retained): `1d1a5c54ad9a6d5e0d6f614c66974e2e3ca1728765f8329a315825fd00f7709c`
- **1.3.0** (`cablarr-1.3.0.apk`, retained): `1e1eb3574bb541adee504b11312b6f66207c58d82b85eab7a0740109dc5a0f3b`
- **1.2.0** (`cablarr-1.2.0.apk`, retained): `8e8d67fe9ce655b1f6620d6598eb13bba90de0321415b766680a5906254f9826`
- **1.0.0-beta1** (`zapparr.apk`, retained): `07e5c1be8612917952ac1e0be024f77ca8a213d945c6524ac7b783ce66fc4b1b`
