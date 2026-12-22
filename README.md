<div align="center">

# Frost Echo — 寒星雪偶

A washed-out steel-blue light theme for [Omarchy Linux](https://omarchy.org/) 4.6. Includes a standalone [Ghostty](https://ghostty.org/) theme, a custom snowman-robot [Fastfetch](https://github.com/fastfetch-cli/fastfetch) theme, and an optional FFmpeg zoom intro.

[![Omarchy 4.6](https://img.shields.io/badge/Omarchy-4.6-2F5D8A?style=flat-square&labelColor=C6D6E4)](https://omarchy.org/)
[![Light Theme](https://img.shields.io/badge/Mode-Steel%20Blue%20Light-3E72A6?style=flat-square&labelColor=C6D6E4)](#color-palette)
[![Winter Competition](https://img.shields.io/badge/Omarchy%20Marketplace-Winter%20Competition-587A9C?style=flat-square&labelColor=C6D6E4)](#credits-and-license)
[![Ghostty Extra](https://img.shields.io/badge/Ghostty-Standalone%20Theme-226A7A?style=flat-square&labelColor=C6D6E4)](#2-standalone-ghostty-theme)
[![Fastfetch Extra](https://img.shields.io/badge/Fastfetch-Snowman%20Robot%20Theme-3E7F69?style=flat-square&labelColor=C6D6E4)](#4-optional-snowman-robot-fastfetch-theme)
[![FFmpeg Zoom Effect](https://img.shields.io/badge/Intro-FFmpeg%20Zoom-326B58?style=flat-square&labelColor=C6D6E4)](#3-optional-ffmpeg-zoom-in-effect-on-load)
[![MIT License](https://img.shields.io/badge/License-MIT-65508A?style=flat-square&labelColor=C6D6E4)](LICENSE)

</div>

![Frost Echo live desktop](screenshots/desktop-hero.png)

## Snow Companion of the Frozen Star

A pale ringed planet hangs low over a wide plain of snow. A small crescent moon sits to its left. On the far left horizon, a jagged spire rises from a rocky ridge into pale cream mist.

A lone automaton in scuffed ivory ceramic walks across the crust and leaves a line of footprints behind. Its dark slate joints click in the cold air. Midway across the flat snow, it stops and drops to both knees.

With slow fingers, it packs two round balls of snow and sets the smaller one on top. It presses two stubby arms onto the sides. Then it holds the round head between both hands and smooths the front flat. The snow figure has no eyes and no mouth, only a blank face like its builder. Both sit still under the washed-out steel-blue sky.

## Gallery

| Ghostty steel-blue theme, Neovim, ANSI colors, and btop | Tiled Hyprland layout, Omarchy menu, and notifications |
|---|---|
| ![Ghostty coding, ANSI check, and btop](screenshots/ghostty-coding.png) | ![Tiled workspace and Omarchy Shell menu](screenshots/workflow-tiled.png) |

### Zoom-in load effect

Run the included FFmpeg script to render a 3-second, 60 fps ease-out zoom intro from the wallpaper. The clip eases to the exact 1.00x static wallpaper frame, so the handoff shows no jump.

![Zoom-in load effect preview](screenshots/zoom-preview.webp)

### Palette overview

![Frost Echo color palette](screenshots/palette.png)

## Color palette

Every tone comes from the pigments in `backgrounds/01-frost-echo.jpeg`. Primary text (`#1B2A3B`) reaches 11.07:1 WCAG 2.1 contrast on the `#D6E2EC` washed-out steel-blue canvas and 9.81:1 on the `#C6D6E4` top bar. Every normal ANSI color (`1` through `6`, plus `8`) passes 4.5:1 AA contrast on `#D6E2EC`.

### Surfaces, ink, and borders

| Token | Role | Hex | OKLCH | Contrast on `#D6E2EC` | Artwork source |
|---|---|---|---|---|---|
| `background` | Primary canvas (Ghostty and UI) | `#D6E2EC` | `oklch(0.907 0.0188 243.0)` | 1.00:1 | Pale icy lower-sky mist |
| `lighter_background` | Elevated cards and tooltips | `#E5EDF4` | `oklch(0.942 0.0128 244.3)` | 1.11:1 | Sunlit snow highlight |
| `dark_background` | Frosted top bar (`0.88` alpha) | `#C6D6E4` | `oklch(0.868 0.0260 244.5)` | 1.13:1 | Pale steel-blue sky band |
| `darker_background` | Tracks and depressed surfaces | `#B5C8DA` | `oklch(0.824 0.0327 246.8)` | 1.30:1 | Mid-sky frost wash |
| `selection` | Active selection wash | `#B3C7DA` | `oklch(0.821 0.0346 246.9)` | 1.32:1 | Cool snow shadow |
| `selection_foreground` | Selected text (9.48:1 on `#B3C7DA`) | `#14202E` | `oklch(0.239 0.0320 252.9)` | 12.50:1 | Deep joint crevice |
| `foreground` | Primary body text | `#1B2A3B` | `oklch(0.280 0.0376 252.2)` | 11.07:1 | Dark titanium-slate joints |
| `bright_foreground` | Bold ink and emphasis | `#111C28` | `oklch(0.222 0.0284 251.3)` | 13.07:1 | Deep mechanical shadow |
| `light_foreground` | Secondary ink | `#32485E` | `oklch(0.393 0.0465 249.1)` | 7.17:1 | Shaded zenith steel blue |
| `muted` | Comments and dim labels (4.59:1 on bar) | `#455D76` | `oklch(0.469 0.0501 250.0)` | 5.18:1 | Upper-sky slate and distant spire |
| `accent` / `icon_mark` | Active focus, cursor, and icons | `#2F5D8A` | `oklch(0.467 0.0893 249.8)` | 5.22:1 | Glacial steel blue |
| `hyprland_active_border` | Active window border | `#2F5D8A` to `#7D9AB7` | `oklch(0.467 0.0893 249.8)` to `oklch(0.675 0.0540 248.6)` | border | Upper-sky steel gradient |
| `hyprland_inactive_border` | Inactive window border | `#9BB3C9` | `oklch(0.756 0.0413 246.0)` | border | Snow-robot shadow blue |

### Semantic and ANSI 16 colors

| Slot | Name | Hex | OKLCH | Contrast on `#D6E2EC` | Artwork source |
|---|---|---|---|---|---|
| Black (`0`) | Deep slate | `#243447` | `oklch(0.320 0.0402 253.2)` | 9.62:1 | Articulated joint plating |
| Bright Black (`8`) | Steel slate | `#4B637A` | `oklch(0.490 0.0470 247.7)` | 4.74:1 | Distant rock shadow |
| Red (`1`) | Cold twilight rose | `#9E3E47` | `oklch(0.497 0.1279 17.4)` | 4.93:1 | Dusk rose accent |
| Bright Red (`9`) | Bright twilight rose | `#B54B55` | `oklch(0.554 0.1378 17.1)` | 3.89:1 | Warm dusk highlight |
| Green (`2`) | Boreal pine-sage | `#326B58` | `oklch(0.483 0.0681 169.2)` | 4.72:1 | Cold polar pine |
| Bright Green (`10`) | Bright boreal sage | `#3E7F69` | `oklch(0.547 0.0759 169.0)` | 3.59:1 | Frosted lichen |
| Yellow (`3`) | Horizon ochre | `#7D5A1F` | `oklch(0.493 0.0873 76.9)` | 4.75:1 | Darkened warm horizon haze |
| Bright Yellow (`11`) | Bright horizon ochre | `#926A27` | `oklch(0.553 0.0970 76.9)` | 3.70:1 | Ceramic rim warmth |
| Blue (`4`) | Arctic steel blue | `#2F5D8A` | `oklch(0.467 0.0893 249.8)` | 5.22:1 | Upper polar sky |
| Bright Blue (`12`) | Bright steel blue | `#3E72A6` | `oklch(0.540 0.0993 250.1)` | 3.83:1 | Mid-sky frost tone |
| Magenta (`5`) | Twilight slate-violet | `#65508A` | `oklch(0.478 0.0936 299.5)` | 5.20:1 | High-altitude twilight |
| Bright Magenta (`13`) | Bright slate-violet | `#7A63A1` | `oklch(0.548 0.0973 300.3)` | 3.86:1 | Soft upper-sky violet |
| Cyan (`6`) | Glacier teal | `#226A7A` | `oklch(0.487 0.0735 215.6)` | 4.68:1 | Deep snow-drift shadow |
| Bright Cyan (`14`) | Bright glacier teal | `#2D7F91` | `oklch(0.555 0.0819 215.1)` | 3.50:1 | Translucent gas-giant mist |
| White (`7`) | Ceramic mist | `#C3D2DF` | `oklch(0.856 0.0243 244.2)` | 1.17:1 | Shaded ceramic plating |
| Bright White (`15`) | Glacial snow | `#EDF3F8` | `oklch(0.961 0.0093 242.8)` | 1.18:1 | Sunlit windblown snow |
| Orange | Ceramic ochre | `#914D22` | `oklch(0.495 0.1072 50.1)` | 4.85:1 | Darkened ivory-ochre rim |
| Brown | Weathered alloy | `#6A533E` | `oklch(0.460 0.0444 63.8)` | 5.46:1 | Scuffed ceramic edge |

## What this theme includes

This repository follows Omarchy 4.6 security rules. It keeps Lua and terminal config files out of the root directory so `omarchy-theme-install` finishes with zero warnings.

- `colors.toml`: Complete washed-out steel-blue light palette (`mode = "light"`). Omarchy generates configs for Hyprland borders, Alacritty, Kitty, Ghostty, Foot, Neovim, Helix, VS Code, Obsidian, Qt, GTK, Chromium, and CLI tools from this file.
- `shell.toml`: Omarchy Shell overrides for the frosted `#C6D6E4` top bar (`0.88` alpha), `#2F5D8A` focus borders, `#587A9C` notification countdowns, `#B3C7DA` launcher selections, tooltips, menus, polkit dialogs, and lock screen.
- `btop.theme`: Light steel-blue palette for `btop` CPU, memory, disk, network, and process views.
- `chromium.theme`: Washed-out steel-blue window frame tint (`198,214,228`) for Chromium.
- `light.mode`: Empty light-mode marker file for compatibility across Omarchy versions.
- `backgrounds/01-frost-echo.jpeg`: Full-resolution `2720x1530` artwork preserved without recompression.
- `extras/ghostty/frost-echo`: Standalone drop-in Ghostty theme with `#D6E2EC` background, `#1B2A3B` text, `#2F5D8A` cursor, `#B3C7DA` selection, `#9BB3C9` split divider, and all 16 ANSI colors.
- `extras/zoom-on-load/`: Reproducible FFmpeg generator (`render-zoom-intro.sh`), non-blocking Wayland player (`play-zoom-on-load.sh`), and opt-in Omarchy hook installer (`install-hook.sh`).
- `extras/fastfetch/`: Custom snowman-robot pixel art (`logo.txt`), light steel-blue Fastfetch layout (`config.jsonc`), and Omarchy `theme-set.d` hook installer (`install-hook.sh`) that switches Fastfetch automatically when Frost Echo is active.
- `preview.png` and `screenshots/`: Live desktop hero, Ghostty coding and ANSI view, tiled Hyprland layout with Omarchy menu, palette card, and looping WebP zoom preview.

## Installation

### 1. Omarchy Linux 4.6

Run the Omarchy theme installer:

```bash
omarchy-theme-install https://github.com/hexawulf/omarchy-frost-echo
```

Or use the newer `omarchy` CLI syntax:

```bash
omarchy theme install https://github.com/hexawulf/omarchy-frost-echo
omarchy theme set frost-echo
```

You can also install it from the Omarchy menu. Open **Install > Style > Theme**, paste `https://github.com/hexawulf/omarchy-frost-echo`, and pick **Frost Echo** under **Appearance > Theme**.

### 2. Standalone Ghostty theme

Use `extras/ghostty/frost-echo` on any Linux or macOS system running Ghostty, with or without Omarchy.

1. Copy the theme file into your Ghostty themes directory:

```bash
mkdir -p ~/.config/ghostty/themes
cp ~/.config/omarchy/themes/frost-echo/extras/ghostty/frost-echo \
  ~/.config/ghostty/themes/frost-echo
```

If you cloned this repository directly, copy `extras/ghostty/frost-echo` from your clone instead.

2. Select the theme in `~/.config/ghostty/config`:

```ini
theme = frost-echo
```

3. Reload open Ghostty windows with `Ctrl + Shift + ,` or `omarchy-restart-terminal`.

### 3. Optional FFmpeg zoom-in effect on load

This repository keeps raw video files out of Git. Render the 60 fps intro locally from `backgrounds/01-frost-echo.jpeg` with FFmpeg.

Dependencies: `ffmpeg` (required to render), plus either Omarchy's built-in `owe` wallpaper engine or `mpvpaper` for playback.

1. Preview the command with a dry run:

```bash
~/.config/omarchy/themes/frost-echo/extras/zoom-on-load/render-zoom-intro.sh --dry-run
```

2. Render a 1080p or 1440p clip on demand:

```bash
~/.config/omarchy/themes/frost-echo/extras/zoom-on-load/render-zoom-intro.sh \
  --res 2560x1440 --fps 60 --duration 3.0 --zoom 1.08
```

Pass `--direction in` if you prefer a gentle push-in (`1.00x` to `1.08x`). The default `--direction settle` eases out from `1.08x` to `1.00x` around the kneeling robot and snow-robot so the last frame matches the static wallpaper.

3. Install the on-load effect as an Omarchy `theme-set.d` hook:

```bash
~/.config/omarchy/themes/frost-echo/extras/zoom-on-load/install-hook.sh
```

Or render directly into Omarchy's native `backgrounds/intros/` folder so `owe` plays it at login and on theme switches:

```bash
~/.config/omarchy/themes/frost-echo/extras/zoom-on-load/install-hook.sh --mode native --res 2560x1440
```

4. Test playback directly at any time:

```bash
~/.config/omarchy/themes/frost-echo/extras/zoom-on-load/play-zoom-on-load.sh
```

To remove the hook and cached video later, run `install-hook.sh --uninstall`.

### 4. Optional snowman-robot Fastfetch theme

Frost Echo ships a custom Fastfetch layout with true-color half-block pixel art of the kneeling robot, its snow companion, and the ringed gas giant.

1. Preview the installer changes with a dry run:

```bash
~/.config/omarchy/themes/frost-echo/extras/fastfetch/install-hook.sh --dry-run
```

2. Install the Fastfetch theme and Omarchy `theme-set.d` hook:

```bash
~/.config/omarchy/themes/frost-echo/extras/fastfetch/install-hook.sh
```

The installer saves your existing `~/.config/fastfetch/config.jsonc` at `~/.config/fastfetch/default.jsonc`. When you switch to `frost-echo`, the hook points Fastfetch to the snowman-robot theme. When you switch to another theme, the hook restores `default.jsonc`.

3. Run `fastfetch` to view it, or run `install-hook.sh --uninstall` to remove it later.

## Credits and license

Artwork: `寒星雪偶 / Frost Echo` (`backgrounds/01-frost-echo.jpeg`), an entry for the Omarchy Marketplace Winter Landscape Competition.
Built for [Omarchy Linux](https://omarchy.org/) and [Ghostty](https://ghostty.org/).
Created by **Erling Wulf Weinreich (0xWulf)** (`dev@0xwulf.dev`).
Licensed under the [MIT License](LICENSE).
