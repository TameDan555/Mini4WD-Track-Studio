<div align="center">

[简体中文](README.md) · **English** · [日本語](README.ja.md) · [User Guide (ZH)](docs/guide.md)

# Mini4WD Track Studio

**2D / 3D Mini 4WD Track Designer & Test Run Studio for Windows**

Version `V1.0.0 First Edition` · By **拜德威 ByTheWay** · Windows 10/11 (x64) · Free Download · No Login Required

</div>

![Mini4WD Track Studio 3D View](images/preview.png)

> Snap 3-lane or 5-lane tracks in 2D, inspect full 3D elevations and banked turns in real time, validate closed loops with a 3D test run, and export crisp 2D plans (with parts summary) or high-resolution 3D renders.

---

## Highlights

- **3-Lane & 5-Lane 2D / 3D Design**: Built-in straights, curves, start lines, banked transitions (20°/30°/45°/60°), lane changers (overpass, rainbow, phantom, 45°/60°/80°), jumps, waves, spirals, and 5-lane right-click **Drop** seams. Includes Auto/Fixed venue planning (walls, pillars, no-track zones) and real-time 3D views (Overview/Top/Side, Perspective/Orthographic, click-to-recolor).
- **Layout Check & 3D Test Run**: **Check** detects open ports, overlaps, out-of-bounds pieces, and elevation conflicts. Run a closed-loop **Test Run** with **Duolele · Blue Car** or **Duolaimi · Red Car** at `1× / 2× / 4×` speed across 4 cameras (Follow / Close-up / Driver / Overview) to verify lane-change completion.
- **Exports & Custom Models**: Export white-background 2D PNG plans with dimensions and piece counts, or `1600 / 2400 / 3840 px` 3D renders and transparent PNGs. Supports local glTF 2.0 / GLB custom pieces and instant **English / 简体中文 / 日本語** UI switching.

---

## Download, Signing & Verification

Download the **`V1.0.0`** official release assets from the **Releases** page (free, no account required):

| File | Best For | Notes |
| --- | --- | --- |
| `Mini4WD-Track-Studio-V1.0.0-First-Edition-Windows-x64-Setup.exe` | **Everyday desktop use (Recommended)** | Per-user installer (no admin rights required; Simplified Chinese wizard UI), adds shortcuts & uninstaller |
| `Mini4WD-Track-Studio-V1.0.0-First-Edition-Windows-x64-Portable.exe` | **Portable / USB / Quick try** | Single standalone executable — double-click to run without installing |
| `SHA256SUMS.txt` | Integrity verification | SHA-256 checksums for both Windows executables |
| `THIRD-PARTY-NOTICES.txt` | Third-party notices | Open-source library and font attributions |

> **Unsigned binary notice**: This free release is not code-signed, so Windows Defender SmartScreen may show an "Unknown publisher" warning. Verify the SHA-256 checksum against `SHA256SUMS.txt` in PowerShell before choosing **More info → Run anyway**:
> ```powershell
> Get-FileHash .\Mini4WD-Track-Studio-V1.0.0-First-Edition-Windows-x64-Portable.exe -Algorithm SHA256
> Get-FileHash .\Mini4WD-Track-Studio-V1.0.0-First-Edition-Windows-x64-Setup.exe -Algorithm SHA256
> ```

---

## Quick Start & 1-Minute Sample

Try the bundled 5-lane closed loop [`examples/Lightning-Phantom.json`](examples/Lightning-Phantom.json) (estimated 43.65 m across 5 lanes):

1. Launch the app and switch to **English** via the **bottom-right** language selector (saved automatically).
2. Click **Open** to load `Lightning-Phantom.json` (or **Sample** for built-in 3-lane / 5-lane demos).
3. Switch to **3D View** to orbit and inspect elevations, click **Test Run** to launch a car, or **Save** (`.m4wd.json`) and export 2D/3D PNGs.
4. For the full illustrated manual and troubleshooting (in Chinese), see [`docs/guide.md`](docs/guide.md).

| English Workspace (`2D Plan`) | Test Run Car Picker |
| :---: | :---: |
| ![English UI](images/en.png) | ![Test Run Car Picker](images/cars.png) |

---

## Known Compatibility & Scope

- **Supported OS**: 64-bit **Windows 10 (1607 / Build 14393+)** or **Windows 11**. Windows 7 / 8 / 8.1 and 32-bit Windows are **not supported**.
- **Runtime**: Requires **Microsoft Edge WebView2 Runtime** (pre-installed on Win11 and most updated Win10) and a **WebGL**-capable GPU/driver.
- **Languages**: Simplified Chinese installer wizard; full **English / 简体中文 / 日本語** in-app switcher at bottom-right.
- **Edition Scope**: Focused on local track design, 3D preview, test runs, and exports. **Event management is not included.**

---

## Offline Use & Network Disclosure

- Core design, 3D view, test run, save, and export features run **100% offline** with no login and no project telemetry.
- The top "ByTheWay Custom Shop" card may make an **anonymous, read-only** HTTPS request (no cookies/auth) to `item.taobao.com` and `img.alicdn.com` after startup and every 24 hours to refresh public thumbnails into local cache; offline mode falls back to bundled images automatically. External browser links open **only** when you click a product button.

---

## Feedback, Rights & Disclaimer

- **Feedback**: Report bugs or feature requests via **Issues** (include Windows version, Setup vs. Portable, screenshots, or `.m4wd.json`).
- **Rights**: Created by **拜德威 ByTheWay**. Free for hobbyists, clubs, and shops. **All Rights Reserved** — no open-source license is granted for source code or bundled 3D models, textures, icons, or audio assets.
- **Notices & Unofficial Status**: Third-party notices are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). Independent fan-made tool; not affiliated with or endorsed by Tamiya or any official organization.
