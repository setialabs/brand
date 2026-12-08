<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/master/setialabs-horizontal-reversed.svg">
  <source media="(prefers-color-scheme: light)" srcset="logo/master/setialabs-horizontal.svg">
  <img src="logo/master/setialabs-horizontal.svg" alt="SetiaLabs" height="64">
</picture>

# SetiaLabs brand

**Software you can count on. By Don Setiawan.**

This repository holds the official SetiaLabs identity: logo files, web icons and the design system
(colour, typography, accessibility and usage rules). For the full guidelines, read [DESIGN.md](DESIGN.md).

*Setia* means "loyal" in Indonesian. The logo, **Terrain**, is a set of hand-drawn contour lines rising to a
turmeric summit: steady ground you can build on.

## What's here

| Folder | Contents |
|---|---|
| [`logo/master/`](logo/master/) | Master SVGs: horizontal, stacked, symbol, small-size symbol, wordmark, app-icon tile, each with a reversed version for dark backgrounds |
| [`logo/png/`](logo/png/) | Ready-to-use PNGs of the main logos, a 1024 px avatar, and the Substack logo and header wordmarks |
| [`logo/lockups/`](logo/lockups/) | One-colour lockups: black, white and Deep sea |
| [`logo/symbol/`](logo/symbol/) | One-colour symbols, square, favicon and app-icon versions, as SVG and PNG |
| [`web/`](web/) | Favicons, Apple and Android icons, `site.webmanifest` and `head-snippet.html` |
| [`DESIGN.md`](DESIGN.md) | Colours, typography, accessibility, data-viz rules and logo guidelines |

## Which file do I need?

| I need… | Use |
|---|---|
| The logo on a light background | `logo/master/setialabs-horizontal.svg` |
| The logo on a dark background | `logo/master/setialabs-horizontal-reversed.svg` |
| A profile picture / avatar | `logo/png/setialabs-avatar-1024.png` |
| The Substack publication logo | `logo/png/setialabs-logo-substack.png` (square, colour to every corner) |
| The Substack header wordmark, light header | `logo/png/setialabs-wordmark-substack.png` |
| The Substack header wordmark, any header | `logo/png/setialabs-wordmark-reversed-substack.png` (on a Deep sea panel) |
| A tiny icon (16–40 px) | `logo/master/setialabs-symbol-small.svg` |
| A one-colour version for print or engraving | `logo/lockups/` or `logo/symbol/` |
| Website icons | everything in `web/` + paste `web/head-snippet.html` into `<head>` |

## Quick reference

| Colour | Hex |
|---|---|
| Deep sea (primary) | `#0F4C5C` |
| Turmeric (accent) | `#E9A23B` |
| Sage contour | `#7FA39A` |
| Deep sage | `#4F7268` |
| Ink | `#14181B` |
| Paper | `#F6F3EC` |

Fonts: **Plus Jakarta Sans** (headings, body, wordmark at 800) and **JetBrains Mono** (code).

Logo basics: keep clear space of ¼ the symbol's height on every side, don't use the full symbol below 40 px
(switch to the small version), and don't stretch, recolour or rearrange the logo.
See [DESIGN.md §6](DESIGN.md#6-logo-terrain) for the full rules.

## License

The SetiaLabs name and logo are **not** open source. All rights reserved; see [LICENSE.md](LICENSE.md) for what
you may and may not do. The colour values and code snippets in DESIGN.md are free to reuse under the MIT license.

Questions or permission requests: hello@setialabs.dev
