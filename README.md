# Papercraft Valley — Antigravity UI Theme Plugin

A paired **Light + Dark** UI theme plugin for Google Antigravity, inspired by layered cut-paper fairy-tale valley dioramas.

## Highlights

- **Light Mode (纸艺晴日)**: Warm cotton-paper surfaces (`#F4F2EB` / `#EAE6DA` / `#FCFBF7`), deep pine-charcoal ink (`#242D28`), and Misty Sky Blue accents (`#2D6483` / `#265773`).
- **Dark Mode (炭黑暗夜)**: Pure matte charcoal-black surfaces (`#121315` / `#0C0D0F` / `#1A1C1F`, no green cast), paper-white ink (`#ECECE8`), and Misty Sky Blue accents (`#7EB4D6` / `#95C4E0`).
- **Animated 2K 3D Miniature Paper Diorama Home Wallpapers** (`~379–451 KiB` self-contained SVG): Studio-lit 300gsm fibrous torn-edge cotton cardstock 3D diorama base paired with independent 60fps CSS-animated 3D cut-paper clouds, floating hand-folded origami crane, gentle sun/moon glow, twinkling night stars, warm glowing castle windows, and `prefers-reduced-motion` support.
- **3D Matte Paper Mountain-Mist Chat Backgrounds** (`~93–243 KiB` self-contained SVG): Ultra-calm distraction-free reading center framed by low-contrast 3D torn-paper distant mountain silhouettes along the bottom edge and whisper-slow clouds at the top.
- **WCAG AA Verified**: Every core UI token and syntax highlighting color passes `>= 4.5:1` contrast on both `background` and `card`.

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

## Structure

```text
papercraft-valley/
├── plugin.json
├── assets/
│   ├── logo.svg
│   ├── home-light.svg
│   ├── home-dark.svg
│   ├── chat-light.svg
│   └── chat-dark.svg
└── themes/
    ├── papercraft-valley-light.json
    └── papercraft-valley-dark.json
```
