# Orchis Fluent — design foundation

## Visual target

A polished dark desktop theme inspired by Fluent Design and WinUI 3. The target is calm, precise, and consistent rather than glossy: layered graphite surfaces, restrained outlines, soft depth, clear typography, and one recognizable blue accent.

## Core palette

| Role | Color |
|---|---|
| Canvas | `#202020` |
| Secondary surface | `#252525` |
| Card / menu surface | `#2C2C2C` |
| Elevated surface | `#343434` |
| Primary text | `#F3F3F3` |
| Secondary text | `#C8C8C8` |
| Fluent accent (dark) | `#60CDFF` |
| Fluent accent (light) | `#0078D4` |

The palette is implemented in `src/_sass/_color-palette-fluent.scss` using the same variable names as the upstream Orchis palette, keeping existing Cinnamon and GTK mixins compatible.

## Geometry and depth

The current Orchis corner-radius system is retained as the first baseline. Refinements will be made at component level after screenshots are reviewed, with a consistent hierarchy for windows, menus, cards, controls, and small indicators. Borders should be low-contrast and shadows restrained; avoid pure-black canvases and bright white text.

## Typography

Use Inter when installed, followed by Segoe UI, Noto Sans, and Cantarell fallbacks. This preserves a modern Fluent-like rhythm on Linux without requiring a proprietary font.

## Implementation sequence

1. Establish the shared palette and font stack.
2. Refine Cinnamon shell components: panel, applets, menus, calendar, notifications, OSD, and workspace previews.
3. Bring GTK 3 and GTK 4/libadwaita into visual alignment.
4. Review SVG assets and window-control states.
5. Compile every supported variant and perform a visual regression pass on the target Cinnamon version.

## Upstream and license

This repository is a derivative of [Orchis by vinceliuice](https://github.com/vinceliuice/Orchis-theme), itself based on nana-4's Materia theme. Preserve the upstream notices and GPL license in `COPYING`. Keep custom work clearly distinguishable from upstream code.
