# Cablarr

A cable-box style home screen for Android TV and Google TV: your apps, a live TV guide, an On Demand library, and DVR recordings, in one place.

**Latest: 1.4.0 (`versionCode 6`)** · [Download cablarr.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr.apk) · [Versioned APK (cablarr-1.4.0.apk)](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.4.0.apk)

## What's new in 1.4.0

- **Persistent Date, Time & Weather in Guide**: Compact rounded `date · VPN · weather · clock` pill automatically docks in the Guide header while scrolling channels so date, weather, and time never disappear.
- **2-Way Multi-View Split Screen**: Watch 2 live channels side by side with D-pad Left/Right audio switching, Up/Down channel zapping, and OK quick actions (`Maximize`, `Swap`, `Change channel`, `Exit`) — strictly capped at 2 streams for smooth 2 GB box playback.
- **Live Sports Hub / Game-Day Center**: Full league-filtered sports hub (`NFL / NBA / NHL / MLB / CFB / CBB`) with ESPN team logos, live game clock/situation, one-click `Watch 2 live` Multi-View, and smart US local-affiliate channel mapping (`WOLF → FOX`, `WYOU / KDKA → CBS`, `WBRE → NBC`, `WNEP → ABC`).
- **On Demand Streaming Hub**: Quick filter chips (`All`, `4K`, `2025–2026`, `8.0+`, genres), Trending / Top 10 hero banner carousel, clickable Director & Cast row on Details pages, floating `Skip intro ›` pill, and Next Episode overlay card with thumbnail preview & countdown.
- **One-Tap OpenSubtitles Download**: Download `.srt` subtitles directly from the VOD player's `Subtitles` chip and attach them live without restarting playback.
- **Pinned Channel Groups & Color-Coded EPG Genres**: Pin (`★`) favorite groups to the top of both the Guide and 2-column player drawer, plus optional category tinting (`Sports`, `Movies`, `News`, `Kids`) on Guide cells (`Settings > Guide > Color-coded genres`).
- **USB / SMB Live TV Timeshift Buffer**: Configurable 30 / 60 / 90 minute rolling live TV pause/rewind buffer (`Settings > Player > Timeshift buffer / storage`).
- **Built-in Speed Test & Stream Health Diagnostics**: One-tap LAN throughput & latency to Dispatcharr / VOD Organizer, internet speed test, VPN & public IP, stream buffer/drop counters, and RAM/storage health under `Settings > System`.
- **Zero-Stutter Channel Zapping & Per-Channel Volume Offset**: Background DNS/HTTP redirect pre-warming on hover plus per-channel `-12 dB..+6 dB` volume trim in the player settings row.

## Install

- **From a computer:** turn on network debugging on the box, then `adb install -r cablarr.apk`.
- **On the box:** in a downloader app allowed to install unknown apps, open
  `https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr.apk`.

## Updates

Cablarr checks here once a day and offers each new version by itself (`Settings > System > About > Check for updates`). Android asks before it installs.

## Previous Releases (Retained)

- **1.3.0** · [Download cablarr-1.3.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.3.0.apk)
- **1.2.0** · [Download cablarr-1.2.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.2.0.apk)
- **1.0.0-beta1 (Legacy Zapparr)** · [Download zapparr.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/zapparr.apk)

## Checksums (SHA-256)

- **1.4.0** (`cablarr.apk` / `cablarr-1.4.0.apk`): `1d1a5c54ad9a6d5e0d6f614c66974e2e3ca1728765f8329a315825fd00f7709c`
- **1.3.0** (`cablarr-1.3.0.apk`, retained): `1e1eb3574bb541adee504b11312b6f66207c58d82b85eab7a0740109dc5a0f3b`
- **1.2.0** (`cablarr-1.2.0.apk`, retained): `8e8d67fe9ce655b1f6620d6598eb13bba90de0321415b766680a5906254f9826`
- **1.0.0-beta1** (`zapparr.apk`, retained): `07e5c1be8612917952ac1e0be024f77ca8a213d945c6524ac7b783ce66fc4b1b`
