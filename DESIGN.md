# SetiaLabs Design System

> Software you can count on. By Don Setiawan.

This document defines the visual identity of **SetiaLabs**, Don Setiawan's personal brand for content and portfolio work. Use it as the single source of truth for websites, thumbnails, slides, social graphics and data visuals.

_Last updated: 2026-12-08_

---

## 1. Brand essence

| | |
|---|---|
| **Name** | SetiaLabs (always camel case: capital S, capital L) |
| **Meaning** | *Setia* means "loyal" in Indonesian; *Setiawan* means "a loyal person." |
| **Promise** | Dependable software. |
| **Positioning** | I'm Don, a research software engineer and co-founder of BitBarrel. SetiaLabs is where I share how to build dependable software. |
| **Personality** | Clear, calm, practical, honest |
| **Relationship to BitBarrel** | SetiaLabs is the personal brand; BitBarrel is the company. Keep them visually distinct but compatible side by side. |

---

## 2. Colour palette: "Deep sea + turmeric"

Deep ocean teal for calm, dependable and technical work (with a nod to maps and water). Turmeric gold as a warm accent drawn from Indonesian spice and batik tones. Ink and paper neutrals keep everything clean.

### 2.1 Core colours

| Swatch | Name | Hex | RGB | Role |
|---|---|---|---|---|
| ![#0F4C5C](https://placehold.co/24x24/0F4C5C/0F4C5C.png) | **Deep sea** | `#0F4C5C` | 15, 76, 92 | Primary: logo, headings, buttons, links |
| ![#E9A23B](https://placehold.co/24x24/E9A23B/E9A23B.png) | **Turmeric** | `#E9A23B` | 233, 162, 59 | Accent: highlights, tags, key words in thumbnails |
| ![#7FA39A](https://placehold.co/24x24/7FA39A/7FA39A.png) | **Sage contour** | `#7FA39A` | 127, 163, 154 | Support: lines, dividers, charts, map lines; text on dark backgrounds |
| ![#4F7268](https://placehold.co/24x24/4F7268/4F7268.png) | **Deep sage** | `#4F7268` | 79, 114, 104 | Secondary text, captions and links on light backgrounds |
| ![#14181B](https://placehold.co/24x24/14181B/14181B.png) | **Ink** | `#14181B` | 20, 24, 27 | Body text; dark backgrounds |
| ![#F6F3EC](https://placehold.co/24x24/F6F3EC/F6F3EC.png) | **Paper** | `#F6F3EC` | 246, 243, 236 | Light backgrounds |

### 2.2 Proportions

Aim for roughly this balance in any single design:

```
Paper / Ink (neutrals)  ██████████████████████████████  60%
Deep sea (primary)      ███████████████                 25%
Turmeric (accent)       █████                           10%
Sage / Deep sage        ██                               5%
```

Turmeric is the spice: a little goes a long way.

### 2.3 Themes

| Token | Light theme | Dark theme |
|---|---|---|
| Background | Paper `#F6F3EC` | Ink `#14181B` |
| Primary text | Ink `#14181B` | Paper `#F6F3EC` |
| Secondary text | Deep sage `#4F7268` | Sage contour `#7FA39A` |
| Brand / headings | Deep sea `#0F4C5C` | Paper `#F6F3EC` or Turmeric `#E9A23B` |
| Accent fill | Turmeric `#E9A23B` with Ink text | Turmeric `#E9A23B` with Ink text |
| Button fill | Deep sea `#0F4C5C` with Paper text | Deep sea `#0F4C5C` with Paper text |
| Lines / dividers | Sage contour `#7FA39A` | Sage contour `#7FA39A` |

Wordmark treatment:
- **Light:** "Setia" in Deep sea + "Labs" in Ink, on Paper
- **Dark:** "Setia" in Paper + "Labs" in Turmeric, on Ink

### 2.4 Design tokens

**CSS**

```css
:root {
  /* Core palette */
  --setia-deep-sea:  #0F4C5C;
  --setia-turmeric:  #E9A23B;
  --setia-sage:      #7FA39A;
  --setia-deep-sage: #4F7268;
  --setia-ink:       #14181B;
  --setia-paper:     #F6F3EC;

  /* Light theme (default) */
  --color-bg:             var(--setia-paper);
  --color-text:           var(--setia-ink);
  --color-text-secondary: var(--setia-deep-sage);
  --color-brand:          var(--setia-deep-sea);
  --color-accent:         var(--setia-turmeric);
  --color-on-accent:      var(--setia-ink);
  --color-on-brand:       var(--setia-paper);
  --color-border:         var(--setia-sage);
}

[data-theme="dark"] {
  --color-bg:             var(--setia-ink);
  --color-text:           var(--setia-paper);
  --color-text-secondary: var(--setia-sage);
  --color-brand:          var(--setia-paper);
  --color-accent:         var(--setia-turmeric);
  --color-on-accent:      var(--setia-ink);
  --color-on-brand:       var(--setia-paper);
  --color-border:         var(--setia-sage);
}
```

**JSON** (for Figma Tokens, Python plotting, etc.)

```json
{
  "deep-sea":  "#0F4C5C",
  "turmeric":  "#E9A23B",
  "sage":      "#7FA39A",
  "deep-sage": "#4F7268",
  "ink":       "#14181B",
  "paper":     "#F6F3EC"
}
```

**Python / matplotlib**

```python
SETIA = {
    "deep_sea":  "#0F4C5C",
    "turmeric":  "#E9A23B",
    "sage":      "#7FA39A",
    "deep_sage": "#4F7268",
    "ink":       "#14181B",
    "paper":     "#F6F3EC",
}

import matplotlib.pyplot as plt
from cycler import cycler

plt.rcParams.update({
    "axes.prop_cycle": cycler(color=[SETIA["deep_sea"], SETIA["turmeric"], SETIA["sage"]]),
    "axes.facecolor": SETIA["paper"],
    "figure.facecolor": SETIA["paper"],
    "axes.edgecolor": SETIA["sage"],
    "text.color": SETIA["ink"],
    "axes.labelcolor": SETIA["ink"],
    "xtick.color": SETIA["deep_sage"],
    "ytick.color": SETIA["deep_sage"],
})
```

---

## 3. Accessibility

The palette was checked against WCAG 2.x contrast ratios and simulated for protanopia, deuteranopia and tritanopia.

### 3.1 Text contrast

| Text on background | Ratio | Use |
|---|---|---|
| Ink on Paper | 16.1 : 1 | ✅ Any text |
| Deep sea on Paper | 8.6 : 1 | ✅ Any text |
| Ink on Turmeric | 8.2 : 1 | ✅ Any text (tags, highlights) |
| Paper on Deep sea | 8.6 : 1 | ✅ Any text (buttons) |
| Sage contour on Ink | 6.5 : 1 | ✅ Any text (dark mode secondary) |
| Deep sage on Paper | 4.8 : 1 | ✅ Normal text (light mode secondary) |
| Deep sea on Turmeric | 4.4 : 1 | ⚠️ Large text only (≥ 24px, or ≥ 19px bold) |
| Deep sage on Ink | 3.4 : 1 | ❌ Not for text |
| Sage contour on Paper | 2.5 : 1 | ❌ Not for text |
| Turmeric on Paper | 2.0 : 1 | ❌ Not for text |
| Deep sea on Ink | 1.9 : 1 | ❌ Not for text |

### 3.2 Colour blindness

| Colour | Normal | Protanopia | Deuteranopia | Tritanopia |
|---|---|---|---|---|
| Deep sea | `#0F4C5C` | `#424A5D` slate | `#38425C` slate | `#005151` teal |
| Turmeric | `#E9A23B` | `#BBA62C` mustard | `#CBB73E` mustard | `#FE908D` salmon |
| Sage contour | `#7FA39A` | `#A09F9A` grey | `#999A9B` grey | `#76A4A0` sage |
| Deep sage | `#4F7268` | `#706E68` grey | `#696969` grey | `#46736F` sage |

- ✅ **Deep sea vs Turmeric** stays clearly distinct for every type. This is the pair to use when two things must be told apart.
- ⚠️ **Sage and Deep sage turn grey** for red–green colour blindness. Never use them against Deep sea as the only difference between two things.

### 3.3 Rules

1. Put **Ink text on Turmeric**, never white or Paper text.
2. Never use **Turmeric or Sage as text** on light backgrounds.
3. Never use **Deep sea as text** on dark backgrounds.
4. In charts and maps, **never rely on colour alone**: add direct labels, line styles (solid / dashed / dotted), markers or patterns.
5. Keep body text at 16px or larger on the web.

---

## 4. Data visualisation

Geospatial and data content is core to SetiaLabs, so charts get their own rules.

- **Categorical (up to 3 series):** Deep sea → Turmeric → Sage contour. For more than 3 series, add line styles or markers rather than new colours.
- **Sequential (low → high):** Paper → Sage contour → Deep sea.
- **Diverging (negative ↔ positive):** Turmeric ← Paper → Deep sea.
- **Gridlines and axes:** Sage contour at low opacity; tick labels in Deep sage.
- **Highlight one thing:** grey everything else out and use Turmeric for the item that matters.
- **Maps:** use Deep sea for water, Sage contour for contour lines and boundaries, and Turmeric only for points of interest.

---

## 5. Typography

### 5.1 Typefaces

| Role | Font | Weights | Source |
|---|---|---|---|
| Headings, body, UI | **Plus Jakarta Sans** | 400, 500, 700, 800 (+ 400 italic) | [Google Fonts](https://fonts.google.com/specimen/Plus+Jakarta+Sans) · [GitHub](https://github.com/tokotype/PlusJakartaSans) |
| Code, data, terminal | **JetBrains Mono** | 400, 500 | [Google Fonts](https://fonts.google.com/specimen/JetBrains+Mono) |

Both are free and open source under the SIL Open Font License, so they're fine for personal and commercial use.

**Why Plus Jakarta Sans:** it was designed by Gumpita Rahayu of the Indonesian foundry Tokotype, originally for Jakarta's "+Jakarta City of Collaboration" identity. It carries the brand's Indonesian roots quietly, next to the name *Setia*, while looking modern, friendly and clean.

**Why JetBrains Mono:** clear, distinct characters (`0O`, `1lI`) for code screenshots and tutorials.

### 5.2 Type scale

Based on a 16px body size with a ~1.25 ratio.

| Style | Size (px / rem) | Weight | Line height | Letter spacing | Use |
|---|---|---|---|---|---|
| Display | 48 / 3.0 | 800 | 1.1 | -0.02em | Hero headings, thumbnails |
| H1 | 36 / 2.25 | 800 | 1.15 | -0.02em | Page titles |
| H2 | 28 / 1.75 | 700 | 1.2 | -0.01em | Section headings |
| H3 | 22 / 1.375 | 700 | 1.3 | 0 | Sub-sections |
| H4 | 18 / 1.125 | 700 | 1.4 | 0 | Card titles |
| Body | 16 / 1.0 | 400 | 1.65 | 0 | Paragraphs |
| Body small | 14 / 0.875 | 400 | 1.6 | 0 | Captions, metadata |
| Label | 13 / 0.8125 | 500 | 1.4 | 0.02em | Tags, buttons, nav |
| Code | 14 / 0.875 | 400 | 1.6 | 0 | Inline and block code |

### 5.3 Rules

1. **Use one family.** Create hierarchy with weight and size, not extra fonts.
2. **Headings use 700–800 weight**, body text 400 and labels 500. Avoid weights below 400 on screen.
3. **The wordmark** is Plus Jakarta Sans ExtraBold (800) with -0.02em letter spacing: **Setia** in Deep sea, **Labs** in Ink (light) or Turmeric (dark).
4. **Sentence case** for headings and buttons ("Mapping flood risk with Python"), not Title Case.
5. **Keep line length** at 60–75 characters for body text (about `max-width: 68ch`).
6. **Code** always uses JetBrains Mono. Recommended code block: Ink background, Paper text, Turmeric for highlights.
7. **Thumbnails:** Display size at 800 weight, maximum 5 words, with one key word in Turmeric.

### 5.4 Setup

**HTML (Google Fonts)**

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:ital,wght@0,400;0,500;0,700;0,800;1,400&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

**npm (self-hosted)**

```bash
npm install @fontsource-variable/plus-jakarta-sans @fontsource-variable/jetbrains-mono
```

**CSS**

```css
:root {
  --font-sans: "Plus Jakarta Sans", system-ui, -apple-system, "Segoe UI", sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, "SFMono-Regular", Menlo, monospace;

  --text-display: 3rem;
  --text-h1: 2.25rem;
  --text-h2: 1.75rem;
  --text-h3: 1.375rem;
  --text-h4: 1.125rem;
  --text-body: 1rem;
  --text-small: 0.875rem;
  --text-label: 0.8125rem;
}

body {
  font-family: var(--font-sans);
  font-size: var(--text-body);
  line-height: 1.65;
  color: var(--color-text);
  background: var(--color-bg);
}

h1, h2 { font-weight: 800; letter-spacing: -0.02em; color: var(--color-brand); }
h3, h4 { font-weight: 700; }
h1 { font-size: var(--text-h1); line-height: 1.15; }
h2 { font-size: var(--text-h2); line-height: 1.2; letter-spacing: -0.01em; }
h3 { font-size: var(--text-h3); line-height: 1.3; }
h4 { font-size: var(--text-h4); line-height: 1.4; }
p  { max-width: 68ch; }

code, pre, kbd { font-family: var(--font-mono); font-size: var(--text-small); }
pre {
  background: var(--setia-ink);
  color: var(--setia-paper);
  padding: 1rem 1.25rem;
  border-radius: 8px;
  overflow-x: auto;
}
```

**Python / matplotlib** (install the fonts on your system first)

```python
import matplotlib.pyplot as plt

plt.rcParams.update({
    "font.family": "Plus Jakarta Sans",
    "font.size": 11,
    "axes.titlesize": 14,
    "axes.titleweight": "bold",
    "axes.labelsize": 11,
})
```

> Tip: if matplotlib doesn't find the font after installing it, clear the font cache by deleting the `fontlist-*.json` file in `matplotlib.get_cachedir()` and restart Python.

---

## 6. Logo: "Terrain"

### 6.1 The idea

Three hand-drawn contour lines rise to a Turmeric summit, like a small hill on a topographic map.

- **Contours** come straight from Don's geospatial work: they read as a real map, not a letter or a generic tech shape.
- **The Turmeric peak** marks the high point, a fixed reference you can rely on (*setia*).
- **Irregular lines** keep it personal and human, and the rings bunch closer on one side like a real slope.

### 6.2 Versions

Master files are in `logo/master/`; one-colour exports are in `logo/lockups/` and `logo/symbol/`; web icons are in `web/`.

| File | Use |
|---|---|
| `setialabs-horizontal.svg` | **Primary logo.** Website header, slides, documents, README |
| `setialabs-stacked.svg` | Square or centred layouts: title cards, stickers, posters |
| `setialabs-symbol.svg` | Symbol on its own when the name is already nearby (≥ 40 px) |
| `setialabs-symbol-small.svg` | **Small-size cut** (two heavier rings, larger peak): 16–40 px, favicons, tiny avatars |
| `setialabs-symbol-on-tile.svg` | App icon and avatar art on a Deep sea rounded tile |
| `setialabs-wordmark.svg` | Name only, when the symbol appears elsewhere on the same page |
| `png/setialabs-logo-substack.png` | Substack publication logo: the app-icon art on a full Deep sea square with no rounded corners, because Substack rounds the image itself |
| `png/setialabs-wordmark-substack.png`, `png/setialabs-wordmark-reversed-substack.png` | Substack header wordmark: transparent for a light header, or reversed on a rounded Deep sea panel for any header |
| `*-reversed.svg` | Dark backgrounds: Paper lines (slightly thinner to offset glow), Turmeric peak, "Labs" in Turmeric |
| `lockups/*-black/-white/-mono-0f4c5c.svg`, `symbol/*-black/-white/-mono-*.svg` | One-colour printing, engraving, embroidery, watermarks |

All artwork is outlined (no live fonts or strokes), so it scales and prints exactly.

### 6.3 Colour

| Element | On light (Paper, white) | On dark (Ink, Deep sea) |
|---|---|---|
| Contour lines | Deep sea `#0F4C5C` | Paper `#F6F3EC` |
| Peak | Turmeric `#E9A23B` | Turmeric `#E9A23B` |
| "Setia" | Deep sea `#0F4C5C` | Paper `#F6F3EC` |
| "Labs" | Ink `#14181B` | Turmeric `#E9A23B` |

When only one colour is possible, use the all-black, all-white or all-Deep-sea version. The peak simply becomes the same colour as the lines.

### 6.4 Clear space and minimum size

- **Clear space:** keep at least **¼ of the symbol's height** empty on every side of any version. Nothing (text, edges, other logos) enters that zone.
- **Minimum sizes**

| Version | Minimum |
|---|---|
| Horizontal logo | 120 px wide on screen · 30 mm in print |
| Stacked logo | 80 px wide · 20 mm |
| Symbol (full) | 40 px · 10 mm |
| Symbol (small cut) | 16 px · 5 mm |

Below 40 px, always switch to the small cut. The three thin lines of the full symbol merge together at small sizes.

### 6.5 Lockup proportions

- **Horizontal:** symbol height = 1.7 × the wordmark's cap height; gap between them = 0.55 × cap height; wordmark centred vertically on the symbol.
- **Stacked:** symbol height = 2.2 × cap height, centred above the wordmark; gap = 0.6 × cap height.
- Don't rebuild lockups by hand. Use the supplied files so the spacing stays consistent.

### 6.6 Approved backgrounds

- ✅ Paper, white, light greys
- ✅ Ink and Deep sea (use the reversed files)
- ✅ Simple, low-detail photos with enough contrast (use the reversed or white version)
- ❌ Turmeric or Sage backgrounds (the peak or lines lose contrast)
- ❌ Busy photos, patterns or maps where the contours get lost

### 6.7 Don'ts

- Don't stretch, squash, rotate or tilt the logo.
- Don't recolour individual rings, add gradients, shadows, outlines or glows.
- Don't move the Turmeric peak, change its size or turn it into another shape.
- Don't add or remove contour lines (except by using the supplied small cut).
- Don't retype the wordmark in another font or change the two-tone split.
- Don't put the full symbol below 40 px.
- Don't place the logo inside another shape. The only exceptions are the supplied app-icon tile and the supplied Substack header wordmark, which sits on a rounded Deep sea panel so it reads on both light and dark headers.

### 6.8 Web setup

Copy the files from `web/` to your site's root and add this to `<head>`:

```html
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
<meta name="theme-color" content="#0F4C5C">
```

---

## 7. Changelog

| Date | Change |
|---|---|
| 2026-12-07 | Initial palette "Deep sea + turmeric" defined; Deep sage added for accessible secondary text. |
| 2026-12-07 | Typography set: Plus Jakarta Sans (headings, body) + JetBrains Mono (code); type scale and setup added. |
| 2026-12-08 | Logo "Terrain" finalised: versions, colour, clear space, minimum sizes, don'ts and web setup added. |
| 2026-12-08 | Substack header wordmarks added; the reversed one on a rounded Deep sea panel is an approved exception to the "no other shapes" rule. |
| 2026-12-08 | Square Substack logo added; stacked logo trimmed to remove empty space below the wordmark; clipped "S" fixed in the wordmark files. |
