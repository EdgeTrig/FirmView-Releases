# FirmView — Official Releases

![Latest Version](https://img.shields.io/badge/release-v2.0.0-0284c7?style=flat-square)
![Web Studio](https://img.shields.io/badge/Web_Studio-firmview.edgetrig.com-059669?style=flat-square)
![Privacy](https://img.shields.io/badge/100%25_Local-Zero_Telemetry-10b981?style=flat-square)

**FirmView** by **EdgeTrig Labs** is a 100% local-first firmware & binary inspection studio powered by pure Rust + WebAssembly. Proprietary binaries, keys, and IVs never leave your machine.

**Launch Web Studio instantly (no install):** [https://firmview.edgetrig.com](https://firmview.edgetrig.com) · [EdgeTrig Labs](https://edgetrig.com) · [communications@edgetrig.com](mailto:communications@edgetrig.com)

---

## Desktop Downloads (v2.0.0)

| Platform | Package | Download |
| :--- | :--- | :--- |
| **Apple macOS** (Apple Silicon) | `.dmg` (`aarch64`) | [Latest Release Assets](https://github.com/EdgeTrig/FirmView-Releases/releases/latest) |
| **Windows** (64-bit) | `.msi` / `.exe` (`x64`) | [Latest Release Assets](https://github.com/EdgeTrig/FirmView-Releases/releases/latest) |
| **Linux** (64-bit) | `.AppImage` / `.deb` / `.rpm` | [Latest Release Assets](https://github.com/EdgeTrig/FirmView-Releases/releases/latest) |

## Minimum System Requirements

| Platform | OS &amp; Architecture | Disk &amp; Runtime |
| :--- | :--- | :--- |
| **Apple macOS** | macOS 10.15 (Catalina)+ · Apple Silicon (M1–M4) | ~20 MB · Built-in WKWebView |
| **Windows (64-bit)** | Windows 10 (v1803+) or Windows 11 (x64) | ~20 MB · Edge WebView2 (pre-installed) |
| **Linux (64-bit)** | Ubuntu 22.04+, Debian 12+, or Fedora 38+ (x86_64) | `libwebkit2gtk-4.1` &amp; `libgtk-3` (FUSE for `.AppImage`) |

> **Unsigned Build Note:**
> - **Windows SmartScreen:** Click **More info → Run anyway**
> - **macOS Gatekeeper:** **Privacy & Security → Open Anyway** (or move to `/Applications` and run `xattr -cr /Applications/FirmView.app`)

---

## Standalone Offline Documentation & Verification

- **Offline Reference Manual:** [FirmView-Manual.html](https://github.com/EdgeTrig/FirmView-Releases/releases/latest/download/FirmView-Manual.html)
- **License & OSS Notices:** [FirmView-License-and-OSS.txt](https://github.com/EdgeTrig/FirmView-Releases/releases/latest/download/FirmView-License-and-OSS.txt)
- **SHA-256 Checksums:** [SHA256SUMS.txt](https://github.com/EdgeTrig/FirmView-Releases/releases/latest/download/SHA256SUMS.txt)

---

> _This repository hosts official compiled releases and documentation only. GitHub's auto-generated "Source code" archives contain only this `README.md` (zero application source code)._
