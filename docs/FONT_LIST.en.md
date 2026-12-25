# Font Inventory

[简体中文](字体清单.md) | **English**

Documents the local Chinese fonts kept under `fonts/` (not distributed in this repository). PS2 localization typically rasterizes fonts into 12–16 px bitmap atlases, making pixel fonts the preferred choice.

## Overview

| Path | Font | Format | Notes |
|---|---|---|---|
| `zpix.ttf` | Zpix (最像素) | TTF, 12 px, 4.5 MB | Popular Chinese pixel font covering common GBK characters |
| `unifont.otf` | GNU Unifont | OTF, 16 px, 5.3 MB | Wide Unicode bitmap coverage (fallback for rare glyphs/symbols) |
| `fusion10/fusion-pixel-10px-monospaced-zh_hans.ttf` | Fusion Pixel 10px | TTF | 10 px monospaced Simplified Chinese pixel font |
| `fusion12/fusion-pixel-12px-monospaced-zh_hans.ttf` | Fusion Pixel 12px | TTF | 12 px monospaced Simplified Chinese pixel font |
| `ark-12px/ark-pixel-12px-monospaced-zh_hans.ttf` | Ark Pixel 12px | TTF | Ark Pixel Simplified Chinese (also offers JP/KR/TC subsets) |
| `xiaodianzhen/xiaodianzhen-8px.ttf` | Xiaodianzhen 8px | TTF | Ultra-compact 8 px pixel font for tight UI |
| `MuzaiPixel/MZPXorig.ttf` | MuzaiPixel | TTF | Japanese-styled pixel font |
| `MuzaiPixel/MZPXflat.ttf` | MuzaiPixel flat | TTF | Flat variant |

## Licenses

- `zpix.ttf` — Zpix: free for personal use; commercial use requires licensing.
- `unifont.otf` — GNU GPLv2+ with font exception.
- `fusion*` / `ark-12px` — SIL Open Font License (OFL).
- `xiaodianzhen` — See folder's `README.md`.
- `MuzaiPixel` — See folder's `LICENSE.txt`.

## Usage Notes

1. Fonts are **inputs for generating bitmap texture atlases** and are not embedded directly in the ISO.
2. Match the game's original atlas cell grid with crisp pixel alignment (no blurry anti-aliasing).
3. Preserve original shadow/outline palette channels when redrawing glyphs.
