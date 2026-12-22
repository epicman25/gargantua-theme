<div align="center">

<img src="./assets/logo.svg" alt="Gargantua Theme Logo" width="96" height="96" />

# Gargantua Theme

**An *Interstellar*-inspired UI theme plugin for Google Antigravity featuring 3D CSS-animated SVG wallpapers, champagne-amber accretion accents, and cool starlight highlights.**

[![Version](https://img.shields.io/badge/version-1.1.0-E2A466?style=flat-square&labelColor=0B0D10)](./plugin.json)
[![Modes](https://img.shields.io/badge/modes-Dark%20%26%20Light-8DC4E8?style=flat-square&labelColor=0B0D10)](#modes--previews)
[![Wallpapers](https://img.shields.io/badge/wallpapers-3D%20Animated%20SVG-F2CCA0?style=flat-square&labelColor=0B0D10)](https://epicman25.github.io/gargantua-theme/)
[![License: MIT](https://img.shields.io/badge/license-MIT-7FC49E?style=flat-square&labelColor=0B0D10)](./LICENSE)

**[Live Interactive Preview](https://epicman25.github.io/gargantua-theme/)** · **[Install via CLI](#installation)** · **[Color Palette](#color-palette)**

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/gargantua-home.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/gargantua-light-home.svg" />
  <img src="./assets/gargantua-home.svg" alt="Gargantua 3D Animated Wallpaper Preview" width="100%" />
</picture>

</div>

---

## Modes & Previews

Gargantua ships **both Dark and Light modes** under a single `Gargantua` preset—complete with dedicated Home and calm Chat wallpapers plus feathered reading-column scrims.

| Dark Mode — *Event Horizon* | Light Mode — *Miller's Planet* |
| :---: | :---: |
| <img src="./assets/gargantua-home.svg" alt="Gargantua Dark Mode" width="420" /> | <img src="./assets/gargantua-light-home.svg" alt="Gargantua Light Mode" width="420" /> |
| Deep cosmic obsidian (`#0B0D10`), turbulent 3D accretion plasma, warped gravitational lensing, IMAX anamorphic lens flare, and multi-plane starfield parallax. | Overcast glacial-blue daylight sky (`#E6E9EF`), crisp slate-obsidian Gargantua silhouette, rich bronze-copper accretion halo (`#9C4E18`), and subtle drifting cloud wisps. |

---

## Color Palette

| Token | Dark (*Event Horizon*) | Light (*Miller's Planet*) |
| :--- | :--- | :--- |
| **Background** | ![#0B0D10](https://img.shields.io/badge/%20-%230B0D10-0B0D10?style=flat-square) `#0B0D10` | ![#E6E9EF](https://img.shields.io/badge/%20-%23E6E9EF-E6E9EF?style=flat-square) `#E6E9EF` |
| **Card** | ![#13151A](https://img.shields.io/badge/%20-%2313151A-13151A?style=flat-square) `#13151A` | ![#F1F3F7](https://img.shields.io/badge/%20-%23F1F3F7-F1F3F7?style=flat-square) `#F1F3F7` |
| **Foreground** | ![#EDE6DC](https://img.shields.io/badge/%20-%23EDE6DC-EDE6DC?style=flat-square) `#EDE6DC` | ![#151922](https://img.shields.io/badge/%20-%23151922-151922?style=flat-square) `#151922` |
| **Primary** | ![#E2A466](https://img.shields.io/badge/%20-%23E2A466-E2A466?style=flat-square) `#E2A466` | ![#9C4E18](https://img.shields.io/badge/%20-%239C4E18-9C4E18?style=flat-square) `#9C4E18` |
| **Inline Code** | ![#F2CCA0](https://img.shields.io/badge/%20-%23F2CCA0-F2CCA0?style=flat-square) `#F2CCA0` | ![#7E3B10](https://img.shields.io/badge/%20-%237E3B10-7E3B10?style=flat-square) `#7E3B10` |
| **Link** | ![#8DC4E8](https://img.shields.io/badge/%20-%238DC4E8-8DC4E8?style=flat-square) `#8DC4E8` | ![#1A5480](https://img.shields.io/badge/%20-%231A5480-1A5480?style=flat-square) `#1A5480` |
| **Success** | ![#7FC49E](https://img.shields.io/badge/%20-%237FC49E-7FC49E?style=flat-square) `#7FC49E` | ![#1B6B43](https://img.shields.io/badge/%20-%231B6B43-1B6B43?style=flat-square) `#1B6B43` |
| **Warning** | ![#F0B96B](https://img.shields.io/badge/%20-%23F0B96B-F0B96B?style=flat-square) `#F0B96B` | ![#8A4E08](https://img.shields.io/badge/%20-%238A4E08-8A4E08?style=flat-square) `#8A4E08` |
| **Error** | ![#E87A6D](https://img.shields.io/badge/%20-%23E87A6D-E87A6D?style=flat-square) `#E87A6D` | ![#A8322A](https://img.shields.io/badge/%20-%23A8322A-A8322A?style=flat-square) `#A8322A` |

---

## Installation

### Via Antigravity CLI
```bash
agy plugin install https://github.com/epicman25/gargantua-theme
```

### Manual Installation
1. Clone or copy this repository into your global Antigravity plugins directory:
   - **Windows:** `%USERPROFILE%\.gemini\config\plugins\gargantua-theme`
   - **macOS / Linux:** `~/.gemini/config/plugins/gargantua-theme`
2. Open **Settings > Appearance > Preset** and select **Gargantua** (supports both **Dark** and **Light** modes).

---

## Accessibility & Architecture

- **WCAG AA Verified:** All body, control, code, link, status, and syntax comment pairings meet or exceed WCAG AA contrast thresholds in both Dark and Light modes.
- **Zero External Dependencies:** All wallpapers and icons are pure SVG + CSS `@keyframes` with `prefers-reduced-motion` support.

## License

[MIT](LICENSE) © 2026 Tejeshwar Reddy
