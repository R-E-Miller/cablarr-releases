# Cablarr

A cable-box style whole-home IPTV, On Demand, DVR, and Camera NVR platform for Android TV, Google TV, Android Phones/Tablets (`Android 7.0+`), Windows Media Center, Linux HTPC, macOS, and CablarrOS.

**Latest: 2.0.0 (`versionCode 10`)** · [Download cablarr.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr.apk) · [Versioned APK (cablarr-2.0.0.apk)](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-2.0.0.apk)

## What's new in 2.0.0

- **Cablarr Hub ("The Hopper" Whole-Home Multi-Box Server) & Unified 3-Service Docker Stack**: Coordinates 1/1 upstream IPTV tuner leases across rooms (same-channel sharing, room-named conflict prompts, force takeover, and 30 s lease preemption), **Follow-Me TV** pause/resume handoffs across living room, bedroom, desktop, and mobile (`Resume from <Room>` cards on Home), Smart Home **Motion PiP webhooks**, **Channel Health dead-feed failover telemetry**, **Comskip `.edl` commercial markers**, embedded `/mag/` portal, and a Fleet Web Dashboard — packaged as a unified `dispatcharr` + `vod-organizer` + `cablarr-hub` Docker Compose stack managed by the **Desktop-only Server Manager** (`Windows`, `Linux`, `macOS`, and opt-in `CablarrOS`; Android TV strictly client-only; Android Mobile gated to `>= 8 GB` 64-bit Android 10+ flagships).
- **Universal Android TV + Android Mobile & Tablet (`minSdk = 24` / Android 7.0+)**: Single signed APK works across Android TV boxes, Google TV sticks, and Android 7.0–16 phones & tablets with true single-tap touch navigation, compact portrait phone top bar & Settings rail, Android 15/16 edge-to-edge status-bar/cutout insets, 2-line stacked `SidePanel` rows for long values, vertical left/right player brightness & volume touch swipes, responsive poster grids, and Cast-to-TV Hub handoffs.
- **Auto-Sizing 1–24 Camera NVR Wall & Unified Voice Router**: Auto-sizes `1×1`..`6×4` camera layouts with RAM-safe rotating pages, pinned doorway camera, `CH±` page flipping, FFmpeg `xstack` server-side mosaic support on Cablarr Hub, and unified voice command routing across live channels, VOD, sports, cameras, and DVR.
- **Cross-Platform Desktop & CablarrOS Appliance Edition**: Shared 10-foot Desktop GUI + hardware-accelerated `mpv` launcher for **Windows Media Center Edition** (`d3d11va` + MCE RC6), **Linux HTPC** (`vaapi` + `libcec`), **macOS** (`videotoolbox`), **Legacy x86** (`--legacy` software decode for Core 2 Duo / Pentium 4 / Atom), reversible per-OS debloat/kiosk scripts, and the **CablarrOS** x86_64 live appliance kit.

## Install

- **From a computer:** turn on network debugging on the box/device, then `adb install -r cablarr.apk`.
- **On the box or phone:** in a browser or downloader app allowed to install unknown apps, open
  `https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr.apk`.

## Updates

Cablarr checks here once a day and offers each new version by itself (`Settings > System > About > Check for updates`). Android asks before it installs.

## Previous Releases (Retained)

- **1.7.0** · [Download cablarr-1.7.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.7.0.apk)
- **1.6.0** · [Download cablarr-1.6.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.6.0.apk)
- **1.5.0** · [Download cablarr-1.5.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.5.0.apk)
- **1.4.0** · [Download cablarr-1.4.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.4.0.apk)
- **1.3.0** · [Download cablarr-1.3.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.3.0.apk)
- **1.2.0** · [Download cablarr-1.2.0.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/cablarr-1.2.0.apk)
- **1.0.0-beta1 (Legacy Zapparr)** · [Download zapparr.apk](https://github.com/R-E-Miller/cablarr-releases/raw/main/zapparr.apk)

## Checksums (SHA-256)

- **2.0.0** (`cablarr.apk` / `cablarr-2.0.0.apk`): `288db9bc921e204e4c6abde60c52ea4f970de5640cd348791e0b25aef6504343`
- **1.7.0** (`cablarr-1.7.0.apk`, retained): `4e9b935c4d7a3b6da2f8de9fd4d510ec4f9bd0055e5c34b464a421d304584e17`
- **1.6.0** (`cablarr-1.6.0.apk`, retained): `8bf27e33cb58d6ad7fa47c84547ad25b307cdc0ce75612dfaee6ce76def2fa8d`
- **1.5.0** (`cablarr-1.5.0.apk`, retained): `b44d423d672bf9ebda8716c6330a83e9783f0f1711f0f61f7fa7ccb227268ae5`
- **1.4.0** (`cablarr-1.4.0.apk`, retained): `1d1a5c54ad9a6d5e0d6f614c66974e2e3ca1728765f8329a315825fd00f7709c`
- **1.3.0** (`cablarr-1.3.0.apk`, retained): `1e1eb3574bb541adee504b11312b6f66207c58d82b85eab7a0740109dc5a0f3b`
- **1.2.0** (`cablarr-1.2.0.apk`, retained): `8e8d67fe9ce655b1f6620d6598eb13bba90de0321415b766680a5906254f9826`
- **1.0.0-beta1** (`zapparr.apk`, retained): `07e5c1be8612917952ac1e0be024f77ca8a213d945c6524ac7b783ce66fc4b1b`
