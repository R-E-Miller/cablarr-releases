# Cablarr

A cable-box style whole-home IPTV, On Demand, DVR, and Camera NVR platform for Android TV, Google TV, Android Phones/Tablets (`Android 7.0+`), Windows Media Center, Linux HTPC, macOS, and CablarrOS.

**Latest: 4.0.0 (`versionCode 40`)** · [Download cablarr.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr.apk) · [Versioned APK (cablarr-4.0.0.apk)](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-4.0.0.apk)

## What's new in 4.0.0

- **Official `tv.cablarr` Package Rename & Automatic Settings Handover**: Moves from `tv.zapparr` to `tv.cablarr` (`Cablarr.*` styles, `Palette.Cablarr`) with automatic first-start migration of sources, favorites, resume points, remote buttons, and settings.
- **2 GB RAM Zero-Buffering & External HLS Keep-Alive**: Fixes 2 GB boxes hitting the 1 GB 8 MB buffer cap (`32 MB` forward buffer + prioritize time), enables chunkless HLS preparation and a `4.5 s` live edge, and restricts `Connection: close` to Dispatcharr/LAN proxies so external HLS streams (Pluto, Samsung, Plex, Emby, XC) reuse TCP+TLS keep-alive sockets.
- **Long-Session Stability & Instant Reboot Caching**: Defers guide reloads while video plays, adds OOM-safe Guide arrange and image cache clearing, 10-minute Wi-Fi drop recovery, fixed HLS retry, Back-key Guide refocus (0 reconnects on preview ↔ full screen ↔ back), always-written `FeedCache` (`< 2 s` reboot draw), and Wi-Fi reconnect auto-retry.
- **Universal `Movies | Series | XXX` On Demand Tab & Optional Free EPG Fallback**: Cleanly separates adult VOD, series, and live channels into a dedicated `XXX` tab when `Settings > Guide > XXX content` is enabled, plus an optional `Settings > Guide > Free EPG fallback` for non-Dispatcharr sources (Dispatcharr XMLTV untouched) and zero-RAM cross-source EPG sharing.
- **Automatic Weekly Backups & Cablarr Hub 4.0.0**: Runs automatic weekly local + Cablarr Hub backups (and immediately on first launch if none has run yet); Hub 4.0.0 adds live **Now Playing**, persistent **Rename Device**, and rolling **Box Backups** with 1-click download.
- **Android 14 Device Owner Hardening**: Automatically enforces `DISALLOW_FACTORY_RESET`, `DISALLOW_SAFE_BOOT`, and `pinHome` on Device Owner boxes (unless unlocked).

## Install

- **From a computer:** turn on network debugging on the box/device, then `adb install -r cablarr.apk`.
- **On the box or phone:** in a browser or downloader app allowed to install unknown apps, open
  `https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr.apk`.

## Updates

Cablarr checks here once a day and offers each new version by itself (`Settings > System > About > Check for updates`). Android asks before it installs.

## Previous Releases (Retained)

- **3.0.0** · [Download cablarr-3.0.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-3.0.0.apk)
- **2.0.5** · [Download cablarr-2.0.5.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-2.0.5.apk)
- **2.0.0** · [Download cablarr-2.0.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-2.0.0.apk)
- **1.7.0** · [Download cablarr-1.7.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.7.0.apk)
- **1.6.0** · [Download cablarr-1.6.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.6.0.apk)
- **1.5.0** · [Download cablarr-1.5.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.5.0.apk)
- **1.4.0** · [Download cablarr-1.4.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.4.0.apk)
- **1.3.0** · [Download cablarr-1.3.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.3.0.apk)
- **1.2.0** · [Download cablarr-1.2.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.2.0.apk)
- **1.0.0-beta1 (Legacy Zapparr)** · [Download zapparr.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/zapparr.apk)

## Checksums (SHA-256)

- **4.0.0** (`cablarr.apk` / `cablarr-4.0.0.apk`): `02ce9e2ead448c41e836eb80e836b36264282d1861d7a4967cc4021ce5713480`
- **3.0.0** (`cablarr-3.0.0.apk`, retained): `6c7ba7564bdc5731c5e529ec6675a6fcf84c475cf64020bd8f72959a5c9690b9`
- **2.0.5** (`cablarr-2.0.5.apk`, retained): `a1f6be47d1cbbdb4af7ff309fee095dd5080ea175618f829b38c39f49c61d60f`
- **2.0.0** (`cablarr-2.0.0.apk`, retained): `288db9bc921e204e4c6abde60c52ea4f970de5640cd348791e0b25aef6504343`
- **1.7.0** (`cablarr-1.7.0.apk`, retained): `4e9b935c4d7a3b6da2f8de9fd4d510ec4f9bd0055e5c34b464a421d304584e17`
- **1.6.0** (`cablarr-1.6.0.apk`, retained): `8bf27e33cb58d6ad7fa47c84547ad25b307cdc0ce75612dfaee6ce76def2fa8d`
- **1.5.0** (`cablarr-1.5.0.apk`, retained): `b44d423d672bf9ebda8716c6330a83e9783f0f1711f0f61f7fa7ccb227268ae5`
- **1.4.0** (`cablarr-1.4.0.apk`, retained): `1d1a5c54ad9a6d5e0d6f614c66974e2e3ca1728765f8329a315825fd00f7709c`
- **1.3.0** (`cablarr-1.3.0.apk`, retained): `1e1eb3574bb541adee504b11312b6f66207c58d82b85eab7a0740109dc5a0f3b`
- **1.2.0** (`cablarr-1.2.0.apk`, retained): `8e8d67fe9ce655b1f6620d6598eb13bba90de0321415b766680a5906254f9826`
- **1.0.0-beta1** (`zapparr.apk`, retained): `07e5c1be8612917952ac1e0be024f77ca8a213d945c6524ac7b783ce66fc4b1b`
