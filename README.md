# Cablarr

A cable-box style home screen for Android TV and Google TV: your apps, a live TV guide, an On Demand library, and DVR recordings, in one place.

**Latest: 1.7.0 (`versionCode 9`)** · [Download cablarr.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr.apk) · [Versioned APK (cablarr-1.7.0.apk)](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.7.0.apk)

## What's new in 1.7.0

- **Dispatcharr & Single-Connection IPTV Proxy Fixes**: Strictly tears down and closes the previous live HTTP MPEG-TS stream (`Connection: close` + synchronous player release) before opening the next channel, adds 450 ms fast-zap debouncing, 22 s slow-channel startup timeout, conservative 2-retry backoff (`2 s`, then `5 s`), versioned `Cablarr/<version>` User-Agent, disables stealth Guide `HEAD` probes, releases streams immediately on background/screen saver, and keeps dark-background logos clean without white backing plates.
- **Built-in Cablarr Applets Inside Home `Apps`**: First-class reorderable/hideable vector tiles for **Weather (live temp)**, **Sports Hub**, **Multi-View**, **Camera Wall**, **All Apps** (categorized launcher drawer), **Quick Controls** (Wi-Fi, Bluetooth, Display, Free Memory, Diagnostics, Settings), **Phone Remote**, and **Diagnostics**.
- **Bold 14-Variant Animated Day/Night Weather Widget & Local Weather Channel Tuning**: Real-time GPU animated weather sky right on Home's **At a glance** row (distinct Day & Night animations for Clear, Partly Cloudy, Cloudy, Fog, Rain, Snow, and Thunderstorm), clickable top-bar Weather pill, and 1-click **▶ Watch live local weather channel** right inside the 12-hour forecast panel.
- **Official League, Team & Broadcast Network Logos on Live Sports**: Home **Live sports** cards now display official league shields (NFL, NBA, NHL, MLB, NCAA), away/home team logos, and matched Dispatcharr broadcast network logos.
- **Live YouTube, YouTube Music & Cross-App Universal Search**: Search live **YouTube** and **YouTube Music** directly inside Cablarr while Live TV / On Demand keeps playing in `CornerBox`, plus **"Search in your apps"** deep-links for installed streaming apps and live **YouTube Music / Media Now Playing** Home widget with Play/Pause/Next/Prev transport controls.
- **360p-to-16K Display Normalization & Top-75 Box Auto-Tuning**: Automatic DPI normalization across misconfigured 360p/480p sticks up to 8K/16K displays, plus SoC/RAM auto-optimization for Allwinner, Rockchip, Amlogic, MediaTek, NVIDIA Tegra, and Realtek boxes (including 1 GB Ultra-Low RAM mode) and expanded OEM/carrier/budget debloat lists (`tools/lists/`).
- **Cable-Box Guide Parity & Security Hardening**: New `News`, `Kids`, and `HD / 4K` Guide quick filters, dedicated `CC` & `Audio/SAP` remote key support, hardened R8 obfuscation (`-repackageclasses 'z'`, stripped logs & source filenames), release APK signing-cert integrity check, and constant-time + security-header hardening on the Phone Companion HTTP server.

## Install

- **From a computer:** turn on network debugging on the box, then `adb install -r cablarr.apk`.
- **On the box:** in a downloader app allowed to install unknown apps, open
  `https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr.apk`.

## Updates

Cablarr checks here once a day and offers each new version by itself (`Settings > System > About > Check for updates`). Android asks before it installs.

## Previous Releases (Retained)

- **1.6.0** · [Download cablarr-1.6.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.6.0.apk)
- **1.5.0** · [Download cablarr-1.5.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.5.0.apk)
- **1.4.0** · [Download cablarr-1.4.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.4.0.apk)
- **1.3.0** · [Download cablarr-1.3.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.3.0.apk)
- **1.2.0** · [Download cablarr-1.2.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.2.0.apk)
- **1.0.0-beta1 (Legacy Zapparr)** · [Download zapparr.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/zapparr.apk)

## Checksums (SHA-256)

- **1.7.0** (`cablarr.apk` / `cablarr-1.7.0.apk`): `4e9b935c4d7a3b6da2f8de9fd4d510ec4f9bd0055e5c34b464a421d304584e17`
- **1.6.0** (`cablarr-1.6.0.apk`, retained): `8bf27e33cb58d6ad7fa47c84547ad25b307cdc0ce75612dfaee6ce76def2fa8d`
- **1.5.0** (`cablarr-1.5.0.apk`, retained): `b44d423d672bf9ebda8716c6330a83e9783f0f1711f0f61f7fa7ccb227268ae5`
- **1.4.0** (`cablarr-1.4.0.apk`, retained): `1d1a5c54ad9a6d5e0d6f614c66974e2e3ca1728765f8329a315825fd00f7709c`
- **1.3.0** (`cablarr-1.3.0.apk`, retained): `1e1eb3574bb541adee504b11312b6f66207c58d82b85eab7a0740109dc5a0f3b`
- **1.2.0** (`cablarr-1.2.0.apk`, retained): `8e8d67fe9ce655b1f6620d6598eb13bba90de0321415b766680a5906254f9826`
- **1.0.0-beta1** (`zapparr.apk`, retained): `07e5c1be8612917952ac1e0be024f77ca8a213d945c6524ac7b783ce66fc4b1b`
