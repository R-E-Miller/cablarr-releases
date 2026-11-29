# Cablarr

A cable-box style home screen for Android TV and Google TV: your apps, a live TV guide, an On Demand library, and DVR recordings, in one place.

**Latest: 1.2.0 (`versionCode 3`)** · [Download cablarr.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr.apk) · [Versioned APK (cablarr-1.2.0.apk)](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.2.0.apk)

## What's new in 1.2.0

- **Home Apps Carousel & Dynamic Ambient Backdrops**: Single horizontal rounded-tile Apps carousel with Google TV-style D-pad reordering, Continue watching at the bottom, and lightweight GPU ambient color washes.
- **Clean Rounded PiP Mini-Player (`CornerBox`)**: 12dp rounded mini-player with live badge that docks at bottom-right PiP on Home/On Demand/Search/Details and in reserved header slots on Guide/DVR/Shelf without covering tiles or controls.
- **Live TV & Player Upgrades**: `Recent` & `Catch-up` Guide filters, 7-day catch-up window, `Open on` startup (Home / Guide / Last channel), in-player Quick Favorite (`★`), manual Backup Stream switcher, in-player Group switcher, optional live Stream Speed readout, and Settings maintenance (`Reload guide now`, `Clear watch history`, `Clear cache`).
- **Native TV OS Chrome & Key-Caps**: Underline top tabs and Guide filters, crisp single-stroke focus rims, two-pane Settings with toggle pills and chevrons, and Canvas-drawn hardware remote button key-caps.

## Install

- **From a computer:** turn on network debugging on the box, then `adb install -r cablarr.apk`.
- **On the box:** in a downloader app allowed to install unknown apps, open
  `https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr.apk`.

## Updates

Cablarr checks here once a day and offers each new version by itself (`Settings > System > About > Check for updates`). Android asks before it installs.

## Previous Releases (Retained)

- **1.0.0-beta1 (Legacy Zapparr)** · [Download zapparr.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/zapparr.apk)

## Checksums (SHA-256)

- **1.2.0** (`cablarr.apk` / `cablarr-1.2.0.apk`): `8e8d67fe9ce655b1f6620d6598eb13bba90de0321415b766680a5906254f9826`
- **1.0.0-beta1** (`zapparr.apk`, retained): `07e5c1be8612917952ac1e0be024f77ca8a213d945c6524ac7b783ce66fc4b1b`
