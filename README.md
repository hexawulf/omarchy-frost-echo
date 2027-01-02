<div align="center">

# Frost Echo — 寒星雪偶

A washed-out steel-blue light theme for [Omarchy Linux](https://omarchy.org/) 4.6. Includes a standalone [Ghostty](https://ghostty.org/) theme, a custom snowman-robot [Fastfetch](https://github.com/fastfetch-cli/fastfetch) theme, a zoom intro with falling snow, and an animated snow loop.

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/frost-echo)

[![Omarchy 4.6](https://img.shields.io/badge/Omarchy-4.6-2B5685?style=flat-square&labelColor=C6D6E4)](https://omarchy.org/)
[![Light Theme](https://img.shields.io/badge/Mode-Steel%20Blue%20Light-3A6CA1?style=flat-square&labelColor=C6D6E4)](#color-palette)
[![Winter Competition](https://img.shields.io/badge/Omarchy%20Marketplace-Winter%20Competition-587A9C?style=flat-square&labelColor=C6D6E4)](#credits-and-license)
[![Ghostty Extra](https://img.shields.io/badge/Ghostty-Standalone%20Theme-006763?style=flat-square&labelColor=C6D6E4)](#2-standalone-ghostty-theme)
[![Fastfetch Extra](https://img.shields.io/badge/Fastfetch-Snowman%20Robot%20Theme-458033?style=flat-square&labelColor=C6D6E4)](#4-optional-snowman-robot-fastfetch-theme)
[![Snow Intro and Loop](https://img.shields.io/badge/Wallpaper-Snow%20Intro%20%26%20Loop-336822?style=flat-square&labelColor=C6D6E4)](#snow-intro-and-animated-loop)
[![MIT License](https://img.shields.io/badge/License-MIT-674BA8?style=flat-square&labelColor=C6D6E4)](LICENSE)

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

### Snow intro and animated loop

At login and when you select the theme, Omarchy plays a 5-second, 60 fps zoom intro. It starts slightly closer and eases out to the full wallpaper while snow begins to fall.

Then `backgrounds/loops/01-frost-echo.mp4` plays without end (8 seconds). Snow falls behind and in front of the robot, the wind blows thin veils of snow over the plain, and a faint light moves along the rings of the planet. The loop starts with the same snowflakes in the same places as the end of the intro. You can [turn the animated wallpaper off or on](#disable-or-enable-the-animated-wallpaper) with one command.

A script calculates all movement from the original wallpaper, without AI video.

| Snow intro (plays once) | Animated loop (plays continuously) |
|---|---|
| ![Frost Echo snow intro preview](screenshots/intro-preview.webp) | ![Frost Echo animated snow loop preview](screenshots/loop-preview.webp) |

#### Disable or enable the animated wallpaper

Copy one of these commands into a terminal. You do not need to download anything first.

**Off** (show the still wallpaper):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s off
```

**On** (play the animated wallpaper again):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s on
```

The switch works for every Omarchy theme with an animated wallpaper. It stays set after a restart, a theme change, or a theme update. The intro still plays once.

**Power use:** The animated wallpaper plays all the time, like the ones in the stock Omarchy themes. It stops behind a fullscreen window. On a GeForce RTX 2080 Ti desktop, the card drew about 90 W with a loop and about 50 W with the still wallpaper. Other graphics cards can differ. The [Omarchy manual](https://github.com/omacom/omarchy/blob/HEAD/manual/40-backgrounds.md) says that laptops on battery show the still wallpaper.

### Palette overview

![Frost Echo color palette](screenshots/palette.png)

## Color palette

The surfaces, the ink, and the accent come from the pigments in `backgrounds/01-frost-echo.jpeg`. Primary text (`#1B2A3B`) reaches 11.07:1 WCAG 2.1 contrast on the `#D6E2EC` washed-out steel-blue canvas and 9.81:1 on the `#C6D6E4` top bar. Every normal ANSI color (`1` through `6`, plus `8`) passes 4.5:1 AA contrast on `#D6E2EC`. The lowest is 5.07:1. The code colors stay clearly apart, also in simulated red-green color blindness.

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
| `muted` | Comments and dim labels (4.87:1 on bar) | `#425972` | `oklch(0.456 0.0498 251.0)` | 5.49:1 | Upper-sky slate and distant spire |
| `accent` / `icon_mark` | Active focus, cursor, and icons | `#2B5685` | `oklch(0.446 0.0913 252.4)` | 5.75:1 | Glacial steel blue |
| `hyprland_active_border` | Active window border | `#2B5685` to `#7D9AB7` | `oklch(0.446 0.0913 252.4)` to `oklch(0.675 0.0540 248.6)` | border | Upper-sky steel gradient |
| `hyprland_inactive_border` | Inactive window border | `#9BB3C9` | `oklch(0.756 0.0413 246.0)` | border | Snow-robot shadow blue |

### Semantic and ANSI 16 colors

| Slot | Name | Hex | OKLCH | Contrast on `#D6E2EC` | Artwork source |
|---|---|---|---|---|---|
| Black (`0`) | Deep slate | `#243447` | `oklch(0.320 0.0402 253.2)` | 9.62:1 | Articulated joint plating |
| Bright Black (`8`) | Steel slate | `#425972` | `oklch(0.456 0.0498 251.0)` | 5.49:1 | Distant rock shadow |
| Red (`1`) | Cold twilight rose | `#7F2C41` | `oklch(0.421 0.1158 8.1)` | 6.82:1 | Dusk rose accent |
| Bright Red (`9`) | Bright twilight rose | `#9E4157` | `oklch(0.506 0.1251 8.0)` | 4.76:1 | Warm dusk highlight |
| Green (`2`) | Boreal moss green | `#336822` | `oklch(0.464 0.1166 138.9)` | 5.07:1 | Cold polar pine |
| Bright Green (`10`) | Bright boreal moss | `#458033` | `oklch(0.542 0.1264 139.0)` | 3.63:1 | Frosted lichen |
| Yellow (`3`) | Dark horizon umber | `#683D04` | `oklch(0.403 0.0877 65.5)` | 7.06:1 | Darkened warm horizon haze |
| Bright Yellow (`11`) | Horizon umber | `#84531B` | `oklch(0.487 0.0950 65.1)` | 4.93:1 | Ceramic rim warmth |
| Blue (`4`) | Arctic steel blue | `#2B5685` | `oklch(0.446 0.0913 252.4)` | 5.75:1 | Upper polar sky |
| Bright Blue (`12`) | Bright steel blue | `#3A6CA1` | `oklch(0.521 0.1002 251.5)` | 4.15:1 | Mid-sky frost tone |
| Magenta (`5`) | Twilight slate-violet | `#674BA8` | `oklch(0.489 0.1436 294.4)` | 5.07:1 | High-altitude twilight |
| Bright Magenta (`13`) | Bright slate-violet | `#7E5FC7` | `oklch(0.566 0.1559 294.7)` | 3.67:1 | Soft upper-sky violet |
| Cyan (`6`) | Glacier teal | `#006763` | `oklch(0.464 0.0800 190.1)` | 5.11:1 | Deep snow-drift shadow |
| Bright Cyan (`14`) | Bright glacier teal | `#1D807B` | `oklch(0.545 0.0866 189.8)` | 3.60:1 | Translucent gas-giant mist |
| White (`7`) | Ceramic mist | `#C3D2DF` | `oklch(0.856 0.0243 244.2)` | 1.17:1 | Shaded ceramic plating |
| Bright White (`15`) | Glacial snow | `#EDF3F8` | `oklch(0.961 0.0093 242.8)` | 1.18:1 | Sunlit windblown snow |
| Orange | Ceramic ochre | `#8C481E` | `oklch(0.478 0.1071 49.2)` | 5.21:1 | Darkened ivory-ochre rim |
| Brown | Weathered alloy | `#674F47` | `oklch(0.450 0.0350 39.2)` | 5.72:1 | Scuffed ceramic edge |

## What this theme includes

This repository follows Omarchy 4.6 security rules. It keeps Lua and terminal config files out of the root directory so `omarchy-theme-install` finishes with zero warnings.

- `colors.toml`: Complete washed-out steel-blue light palette (`mode = "light"`). Omarchy generates configs for Hyprland borders, Alacritty, Kitty, Ghostty, Foot, Neovim, Helix, VS Code, Obsidian, Qt, GTK, Chromium, and CLI tools from this file.
- `shell.toml`: Omarchy Shell overrides for the frosted `#C6D6E4` top bar (`0.88` alpha), `#2B5685` focus borders, `#587A9C` notification countdowns, `#B3C7DA` launcher selections, tooltips, menus, polkit dialogs, and lock screen.
- `btop.theme`: Light steel-blue palette for `btop` CPU, memory, disk, network, and process views.
- `chromium.theme`: Washed-out steel-blue window frame tint (`198,214,228`) for Chromium.
- `light.mode`: Empty light-mode marker file for compatibility across Omarchy versions.
- `backgrounds/01-frost-echo.jpeg`: Full-resolution `2720x1530` artwork preserved without recompression.
- `backgrounds/intros/01-frost-echo.mp4`: 5-second zoom intro with falling snow (2720x1530, 60 fps, H.264, bt709, no audio, 5.1 MB).
- `backgrounds/loops/01-frost-echo.mp4`: 8-second animated snow loop (2720x1530, 24 fps, H.264, bt709, no audio, 3.3 MB).
- `extras/ghostty/frost-echo`: Standalone drop-in Ghostty theme with `#D6E2EC` background, `#1B2A3B` text, `#2B5685` cursor, `#B3C7DA` selection, `#9BB3C9` split divider, and all 16 ANSI colors.
- `extras/fastfetch/`: Custom snowman-robot pixel art (`logo.txt`) and light steel-blue Fastfetch layout (`config.jsonc`), and a compact version of both (`config-compact.jsonc`, `logo-compact.txt`).
- `preview.png` and `screenshots/`: Live desktop hero, Ghostty coding and ANSI view, tiled Hyprland layout with Omarchy menu, palette card, and WebP previews of the intro and the loop.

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

### 3. Intro

You do not need to install anything. Omarchy plays `backgrounds/intros/01-frost-echo.mp4` at login and when you select the theme.

If you prefer a plain zoom without snow, or another size, use `render-intro.sh` from [omarchy-theme-extras](https://github.com/hexawulf/omarchy-theme-extras). It needs `ffmpeg`. This example replaces the snow intro in your installed theme with a plain 4K zoom:

```bash
git clone https://github.com/hexawulf/omarchy-theme-extras.git
cd omarchy-theme-extras
./render-intro.sh frost-echo --res 3840x2160
```

To turn all Omarchy intros off, run `omarchy theme bg intro disable`.

### 4. Optional snowman-robot Fastfetch theme

Frost Echo has its own Fastfetch layout with true-color pixel art. It shows the kneeling robot, its snowman, and the ringed planet.

![Frost Echo Fastfetch theme in Ghostty](screenshots/fastfetch.png)

The [omarchy-theme-extras](https://github.com/hexawulf/omarchy-theme-extras) repository has an installer. It adds this layout and an Omarchy hook. Fastfetch then uses the layout while the theme is active and returns to your own layout with other themes. It keeps a copy of your current config as `default.jsonc`.

```bash
git clone https://github.com/hexawulf/omarchy-theme-extras.git
cd omarchy-theme-extras
./fastfetch-theme.sh install frost-echo --dry-run
./fastfetch-theme.sh install frost-echo
```

Run `./fastfetch-theme.sh uninstall frost-echo` to remove it. The layout needs a Nerd Font and a terminal with true color. This also works if you installed the theme from the Omarchy Marketplace.

#### Compact layout for small screens

The compact layout needs only 61 columns and 18 rows. It fits half of a 1366x768 laptop screen.

![Frost Echo compact Fastfetch layout](screenshots/fastfetch-compact.png)

```bash
./fastfetch-theme.sh install frost-echo --compact
```

To go back to the full layout, run the same command without `--compact`.

## Credits and license

Artwork: `寒星雪偶 / Frost Echo` (`backgrounds/01-frost-echo.jpeg`), an entry for the Omarchy Marketplace Winter Landscape Competition.
Built for [Omarchy Linux](https://omarchy.org/) and [Ghostty](https://ghostty.org/).
Created by **Erling Wulf Weinreich (0xWulf)** (`dev@0xwulf.dev`).
Licensed under the [MIT License](LICENSE).
