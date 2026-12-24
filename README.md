<div align="center">
  <img src="assets/logo.svg" width="88" height="88" alt="Papercraft Valley Logo" />
  <h1>Papercraft Valley</h1>
  <p><strong>A paired Light + Dark 3D miniature cut-paper diorama UI theme plugin for Google Antigravity</strong></p>
  <p>2K 300gsm fibrous cardstock 3D scenes · 60fps CSS-animated 3D clouds &amp; origami crane · WCAG AA verified</p>
</div>

---

## Preview

### Home — 3D Miniature Paper Diorama (60fps Animated)

| ☾ Dark · Charcoal Shadowbox | ☀ Light · Cotton Paper |
| :---: | :---: |
| ![Home Dark Preview](docs/preview-home-dark.jpg) | ![Home Light Preview](docs/preview-home-light.jpg) |

### Chat & Syntax — Feathered Reading Sanctuary (`chat` + `chatColumn`)

| ☾ Dark · Charcoal + Misty Sky Blue | ☀ Light · Warm Paper + Misty Sky Blue |
| :---: | :---: |
| ![Chat Dark Preview](docs/preview-chat-dark.jpg) | ![Chat Light Preview](docs/preview-chat-light.jpg) |

> **Motion note:** Home and Chat wallpapers are self-contained SVGs embedding 2K WebP 3D diorama plates and native RGBA 3D cut-paper sprites, animated smoothly at 60fps via CSS `@keyframes` (slow 60s–112s parallax drifting clouds, buoyant floating origami crane, gentle sun/moon aura, twinkling stars, and glowing castle windows) with full `@media (prefers-reduced-motion: reduce)` support.

---

## Highlights

- **Dark Mode (炭黑暗夜)**: Pure neutral matte charcoal-black surfaces (`#121315` / `#0C0D0F` / `#1A1C1F`, zero green cast), paper-white ink (`#ECECE8`), and Misty Sky Blue accents (`#7EB4D6` / `#95C4E0`).
- **Light Mode (纸艺晴日)**: Warm cotton-paper surfaces (`#F4F2EB` / `#EAE6DA` / `#FCFBF7`), deep pine-charcoal ink (`#242D28`), and Misty Sky Blue accents (`#2D6483` / `#265773`).
- **Distraction-Free Reading Column**: `wallpapers.chatColumn` dynamically anchors a feathered reading sanctuary to your prose column at any window width or side-panel split, keeping bottom 3D mountain silhouettes framed cleanly in the outer margins.
- **WCAG AA Contrast Verified**: Every core UI token and all 18 Prism syntax tokens meet `>= 4.5:1` contrast over both `background` and `card`.

---

## Color Palette

| Token | ☾ Dark (Charcoal) | ☀ Light (Cotton Paper) |
| :--- | :--- | :--- |
| `background` | `#121315` | `#F4F2EB` |
| `sidebar` | `#0C0D0F` | `#EAE6DA` |
| `card` | `#1A1C1F` | `#FCFBF7` |
| `foreground` | `#ECECE8` | `#242D28` |
| `primary` | `#7EB4D6` | `#2D6483` |
| `codeForeground` | `#95C4E0` | `#265773` |
| `link` | `#95C4E0` | `#2D6483` |
| `success` / `warning` / `error` | `#7BC49D` / `#E8C468` / `#EB7B70` | `#2D6A4F` / `#966510` / `#B53832` |

---

## Install & Sync Across Devices

### macOS / Linux

```bash
git clone https://github.com/TheOverflowing/papercraft-valley-theme.git ~/.gemini/config/plugins/papercraft-valley
```

### Windows (PowerShell)

```powershell
git clone https://github.com/TheOverflowing/papercraft-valley-theme.git "$env:USERPROFILE\.gemini\config\plugins\papercraft-valley"
```

### Update on Another Device

```bash
git -C ~/.gemini/config/plugins/papercraft-valley pull
```

### Apply the Theme

1. Open **Customizations / Plugins** → **Papercraft Valley** → click **Apply** under **Themes** (refresh or restart the desktop app if the new directory hasn't appeared yet).
2. Or switch anytime under **Settings > Appearance > Preset** → **Papercraft Valley**.

---

## Bundle Structure

```text
papercraft-valley/
├── plugin.json
├── README.md
├── assets/
│   ├── logo.svg
│   ├── home-light.svg
│   ├── home-dark.svg
│   ├── chat-light.svg
│   ├── chat-dark.svg
│   ├── chat-column-light.svg
│   └── chat-column-dark.svg
├── themes/
│   ├── papercraft-valley-light.json
│   └── papercraft-valley-dark.json
└── docs/
    ├── preview-home-dark.jpg
    ├── preview-home-light.jpg
    ├── preview-chat-dark.jpg
    └── preview-chat-light.jpg
```
