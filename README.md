# Cablarr

A cable-box style home screen for Android TV and Google TV: your apps, a live TV guide, an On Demand library, and DVR recordings, in one place.

**Latest: 1.5.0 (`versionCode 7`)** · [Download cablarr.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr.apk) · [Versioned APK (cablarr-1.5.0.apk)](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.5.0.apk)

## What's new in 1.5.0

- **On Demand VOD Polish**: Removed the bulky top hero box (fixing poster cutoff on 4K TVs and large text scales), replaced with a sleek `Top 10` quick filter chip + native `Top 10` poster row, crisp `4K` / `HDR` poster pill badges, and a `Surprise me` pick chip.
- **Sports Local-Affiliate Priority & Favorite Teams**: Boosted US local affiliates (`WOLF`, `WYOU`, `KDKA`, `WBRE`, `WNEP`, etc.) by `+85` over national feeds, plus a `★ Teams` picker pinning favorite teams first across Home, Sports Hub, and the in-player Sports Ticker.
- **Guide `"Movies"` Filter**: One-click `Movies` filter across the Guide, 2-column player drawer, and Multi-View channel picker.
- **In-Player Live Sports Score Ticker**: Xfinity X1-style top score bar over live TV (`Scores` chip or remote button — OK tunes, Hold OK launches 2-way Multi-View alongside your current channel).
- **Quick Recent-Channels Zap Strip & Commercial-Break Hold Countdown**: Press Down in full-screen live TV for a 1-row recent-channel zap strip; persistent top-right `Returning to <ch> in m:ss` countdown pill during Hold.
- **TiVo QuickMode `1.3×`, `+3m Skip break`, & Configurable Skip Steps**: Pitch-preserved `1.3×` speed, `+3m Skip break` chip, and `Settings > Player > Skip forward` / `Skip back`.
- **App Hiding & Pinned Channels / Cameras Row on Home**: Hold OK on any app → `Hide app` (reversible under `Settings > Home > Hidden apps`); Hold OK on any Guide channel → `Pin to Home`.
- **Persistent Phone Web Companion**: `Settings > System > Phone remote & guide` stays active across screens with `Split` Multi-View buttons on every Guide channel, `Last Ch`, `Sports Hub`, `Vol ± / Mute`, D-pad remote, and instant phone keyboard.
- **Native Emby / Jellyfin Media Server Source**: First-class `Emby / Jellyfin` source in `Sources` with username/password or API key auth, Movies & Series shelves, cast/director metadata, episodes, direct-play streams, and progress sync.
- **Grouped DVR Library & Auto-Cleanup Storage Guard**: Groups recordings by show with episode count badges, adds a visual DVR storage bar, and adds `Settings > DVR > Keep at most` (`All / 5 / 10 / 20 episodes` + low-space cleanup under 500 MB).
- **Multi-Box LAN Sync**: Zero-dependency mDNS (`_cablarr._tcp.`) discovery in `Backup & restore` to sync favorites, settings, and channel order between Cablarr TV boxes on Wi-Fi.

## Install

- **From a computer:** turn on network debugging on the box, then `adb install -r cablarr.apk`.
- **On the box:** in a downloader app allowed to install unknown apps, open
  `https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr.apk`.

## Updates

Cablarr checks here once a day and offers each new version by itself (`Settings > System > About > Check for updates`). Android asks before it installs.

## Previous Releases (Retained)

- **1.4.0** · [Download cablarr-1.4.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.4.0.apk)
- **1.3.0** · [Download cablarr-1.3.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.3.0.apk)
- **1.2.0** · [Download cablarr-1.2.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.2.0.apk)
- **1.0.0-beta1 (Legacy Zapparr)** · [Download zapparr.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/zapparr.apk)

## Checksums (SHA-256)

- **1.5.0** (`cablarr.apk` / `cablarr-1.5.0.apk`): `b44d423d672bf9ebda8716c6330a83e9783f0f1711f0f61f7fa7ccb227268ae5`
- **1.4.0** (`cablarr-1.4.0.apk`, retained): `1d1a5c54ad9a6d5e0d6f614c66974e2e3ca1728765f8329a315825fd00f7709c`
- **1.3.0** (`cablarr-1.3.0.apk`, retained): `1e1eb3574bb541adee504b11312b6f66207c58d82b85eab7a0740109dc5a0f3b`
- **1.2.0** (`cablarr-1.2.0.apk`, retained): `8e8d67fe9ce655b1f6620d6598eb13bba90de0321415b766680a5906254f9826`
- **1.0.0-beta1** (`zapparr.apk`, retained): `07e5c1be8612917952ac1e0be024f77ca8a213d945c6524ac7b783ce66fc4b1b`
