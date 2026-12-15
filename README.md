# TrekReel 2.2 — 4-Color 3D-Printable Map, Art Poster & 4K Route Video Studio

> **Turn any city, mountain, or GPX trail on Earth into a multi-color `.3mf` 3D print model, gallery-grade map poster, or 4K 60fps 3D route video — 100% locally on macOS & Windows. No subscriptions, no cloud uploads.**

<p align="center">
  <a href="https://trekreel.hooosberg.com/?utm_source=github"><img src="https://img.shields.io/badge/Official_Website-trekreel.hooosberg.com-0ea5e9?style=for-the-badge" alt="Official Website"></a>
  <a href="https://github.com/hooosberg/TrekReel/releases/latest"><img src="https://img.shields.io/github/v/release/hooosberg/TrekReel?style=for-the-badge&color=10b981" alt="Latest Release"></a>
  <img src="https://img.shields.io/badge/macOS-Apple_Silicon_%26_Intel_Notarized-111827?style=for-the-badge&logo=apple" alt="macOS Apple Silicon & Intel">
  <img src="https://img.shields.io/badge/Windows-x64_%26_ARM64-2563eb?style=for-the-badge&logo=windows" alt="Windows x64 & ARM64">
  <img src="https://img.shields.io/badge/Pricing-Free_Core_%2B_$39.99_One--Time-f59e0b?style=for-the-badge" alt="Pricing">
</p>

> [!NOTE]
> **Official Releases, Documentation & Issue Tracker (Closed-Source Software)**: This public repository hosts macOS & Windows release packages, SHA-256 checksums, product documentation, and issue tracking for **TrekReel**. The application source code is proprietary and maintained privately.

<p align="center">
  <img src="assets/00_compare_nyc_centralpark.jpg" alt="Satellite Map to 4-Color .3MF 3D-Printable Model — NYC Central Park" width="96%">
</p>

<p align="center">
  <img src="assets/04_paris_desk_3d.jpg" alt="Paris 4-Color 3D-Printable City Model" width="32%">
  <img src="assets/jp_01_fuji_3d.jpg" alt="Mount Fuji 4-Color 3D Terrain Model" width="32%">
  <img src="assets/09_obsidian_gold_baseplate.jpg" alt="Obsidian Gold Engraved Survey Baseplate" width="32%">
</p>

---

## What's New in v2.2.0

- **Free-Edge Polygon Stitching (Honeycomb & 45° Diagonal Octagon)**: Choose Rectangle, Circle, Hexagon, or Octagon right in Step 1, and stitch tiles edge-to-edge along any face — including flush 6-edge hexagonal honeycombs and 45° diagonal octagonal walls with overlap prevention and hover ghost previews.
- **Exact Polygon Clipping & Flush Hollow Frames**: Zero out-of-frame building/road overhangs on hexagonal and octagonal reliefs, true 4-color desktop/wall previews, and watertight manifold `.3MF` / `.STL` output verified with Bambu Studio.
- **Minimal Locating Frame & Unified Studio Workflow**: Direct drag-to-reposition frame with crosshair cursor, clean generated model/stage lists, and full 12-language + RTL (`ar-SA`) UI parity.
- **Native A4 PDF Commercial License Certificate & Cross-Platform Header**: Instant A4 `.pdf` certificate export (`TR-COM-XXXX`) for Studio Commercial licensees and refined Windows/macOS fullscreen adaptive top bar.

---

## Why TrekReel?

Most map-to-3D workflows force you to stitch together QGIS, BlenderGIS, heightmap downloads, manual boolean cuts, and painstaking slicer painting just to print one city block or mountain peak.

**TrekReel** replaces that entire pipeline with a single local-first desktop studio:

1. **4-Color `.3MF` & Monochrome `.STL` 3D Print Studio**
   - Pick any location worldwide (cities, coastlines, alpine peaks, national parks) or drop in a GPX / KML / KMZ track.
   - Automatic multi-material separation (buildings, roads, water, parks, terrain, hollow frames & custom titles) exported directly as watertight, manifold **4-color `.3mf`** files with 68 official Bambu Lab filament presets ready for **Bambu Studio (AMS)**, **OrcaSlicer**, and **PrusaSlicer (MMU)**.
   - **Free Core out of the box**: Full-detail single-plate 4-color `.3MF` up to 200mm (A1 mini 17cm / 8×8" frame / 20cm golden bed) with recessed underside attribution + unlimited 1×1 monochrome `.STL` export.
2. **13 Gallery-Grade Art Map Posters**
   - Architectural Blueprint, Obsidian Gold, Swiss Topo, Minimalist Editorial, and more — with live wall-frame previews, elevation profiles, coordinate legends, and print-ready 300DPI PNG / PDF exports (A4 / A3 / 1:1 / 4:3 / 16:9).
3. **4K 60fps 3D Route & Terrain Videos**
   - Turn GPX / KML / KMZ outdoor adventures (hiking, cycling, marathons, road trips) into cinema-grade 3D flythrough animations with 64 HD stickers, multi-camera storyboards, and local encoding.

<p align="center">
  <img src="assets/01_ui_print3d.jpg" alt="TrekReel Desktop Studio — 3D Print Mode" width="92%">
</p>

---

## Direct Download (v2.2.0)

### Homebrew (macOS · Recommended)

```bash
brew install --cask hooosberg/tap/trekreel
```

Signed with Apple Developer ID and notarized for both Apple Silicon and Intel Macs.


| Platform | Architecture | Installer | Notes |
|---|---|---|---|
| **macOS** | Apple Silicon (M1 / M2 / M3 / M4) | [`TrekReel-2.2.0-arm64.dmg`](https://github.com/hooosberg/TrekReel/releases/latest/download/TrekReel-2.2.0-arm64.dmg) | Signed & Apple Notarized `.dmg` |
| **macOS** | Intel (x86_64) | [`TrekReel-2.2.0-x64.dmg`](https://github.com/hooosberg/TrekReel/releases/latest/download/TrekReel-2.2.0-x64.dmg) | Signed & Apple Notarized `.dmg` |
| **Windows 10 / 11** | x64 (Intel / AMD — Recommended) | [`TrekReel-Setup-2.2.0-x64.exe`](https://github.com/hooosberg/TrekReel/releases/latest/download/TrekReel-Setup-2.2.0-x64.exe) | Standalone NSIS installer |
| **Windows 10 / 11** | ARM64 (Snapdragon / Surface ARM) | [`TrekReel-Setup-2.2.0-arm64.exe`](https://github.com/hooosberg/TrekReel/releases/latest/download/TrekReel-Setup-2.2.0-arm64.exe) | Native ARM64 installer |
| **Checksums** | SHA-256 Verification | [`SHA256SUMS-2.2.0.txt`](https://github.com/hooosberg/TrekReel/releases/latest/download/SHA256SUMS-2.2.0.txt) | Verify download integrity |

> **Windows SmartScreen Note:** The standalone Windows `.exe` installer is currently unsigned during direct rollout. If Windows Defender SmartScreen displays *"Windows protected your PC"*, click **More info → Run anyway**, and verify the file hash against [`SHA256SUMS-2.2.0.txt`](https://github.com/hooosberg/TrekReel/releases/latest/download/SHA256SUMS-2.2.0.txt).

---

## Free Core vs One-Time Pro & Studio Commercial License

No recurring SaaS subscription. Pay once, keep offline forever (14-day money-back guarantee).

| Feature | Free Core ($0) | Personal Pro (**$39.99** one-time) | Studio Commercial (**$99.00** one-time) |
|---|---|---|---|
| 3D city & terrain studio preview | Free | Included | Included |
| **Monochrome `.STL` 3D print export (1×1)** | **Free unlimited** | **Included** | **Included** |
| **4-Color `.3MF` (AMS / MMU)** | **Up to 200mm (1×1, underside mark)** | **Up to 30cm H2D & custom beds, clean/custom underside** | **All sizes + custom studio underside brand** |
| Multi-tile wall mosaics (Rect / Hex / Octa) & full-color `.OBJ` | Preview | **Unlimited** | **Unlimited** |
| Art map posters (13 themes) | Starter themes (1080px PNG) | All 13 themes (300DPI PNG / PDF) | All 13 themes (300DPI PNG / PDF) |
| 3D route video export (GPX / KML / KMZ) | 720p 30fps | Up to 4K 60fps, watermark-free | Up to 4K 60fps, watermark-free |
| Commercial physical resale rights & A4 PDF certificate | Personal only | Personal non-commercial | **Included (`TR-COM-XXXX`)** |
| Device activations (macOS + Windows mix) | Unlimited | **3 devices** (self-service transfer) | **10 devices** (self-service transfer) |

- **Official Website (12 Languages):** https://trekreel.hooosberg.com/?utm_source=github
- **Pricing & Instant License Key:** https://trekreel.hooosberg.com/pricing?utm_source=github
- **Japanese / 日本語:** https://trekreel.hooosberg.com/ja/?utm_source=github
- **Chinese / 简体中文:** https://trekreel.hooosberg.com/zh/?utm_source=github

---

## Privacy & Local-First Architecture

- **No account required** to launch, design, or export.
- **100% local geometry & rendering**: Your GPX/KML tracks, custom locations, `.3mf`/`.stl` meshes, posters, and 4K videos are generated directly on your machine — never uploaded to third-party servers.
- **Offline Ed25519 licensing**: Works offline with self-service device deactivation and instant key recovery.
- **Bug Reports & Feature Requests:** Please open an [Issue](https://github.com/hooosberg/TrekReel/issues) or email `support@hooosberg.com`.

---

*© Hooosberg · This public repository hosts TrekReel release packages, SHA-256 checksums, documentation, and issue tracking only.*
