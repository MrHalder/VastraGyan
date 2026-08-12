# VastraGyan

Brand and store assets for [vastragyan.myinstamojo.com](https://vastragyan.myinstamojo.com/).

## `assets/`

Web-ready exports, cut to the exact slots the Instamojo **Cipher** theme renders
them in. Sources are the originals in the local ASSET LIBRARY (57MB); these are
1.8MB total.

| File | Size | Slot |
|---|---|---|
| `product-style-guide.jpg` | 1400×1400 | Style Optimization Guide — product image |
| `product-color-bible.jpg` | 1400×1400 | The Color Combination Bible — product image |
| `product-bundle.jpg` | 1400×1400 | The Complete System — product image |
| `product-swatches.jpg` | 1400×1400 | Colour Bible — secondary image |
| `hero-1.jpg` | 1920×640 | Home banner, slide 1 |
| `hero-2.jpg` | 1920×640 | Home banner, slide 2 |
| `hero-3.jpg` | 1920×640 | Home banner, slide 3 |
| `why-vastragyan.jpg` | 1440×1080 | "Why VastraGyan" image-and-text block |
| `logo-wordmark.png` | 374×64 | Header wordmark — transparent |
| `logo-monogram.png` | 139×128 | Favicon / social avatar — transparent |
| `logo-stacked.png` | 368×260 | Full lockup — transparent |
| `portrait-square.jpg` | 1000×1000 | Spare editorial portrait |

### Why these dimensions

**Banners are 3:1, not 16:9.** Cipher renders the slider at
`padding-bottom: 33.33%`. Each is cropped with the frame anchored on the face —
a centre crop of the 16:9 originals decapitates him, since every shot puts the
head in the upper third.

**"Why VastraGyan" is 4:3.** That block renders at `padding-bottom: 75%`.

**Logos are keyed to transparent.** The originals are cream artwork on a solid
`#510309` maroon field. Luminance was used as the alpha channel rather than a
colour-distance key, which fringes on the hairline Didone serifs.

## Brand palette

Sampled from the assets themselves, not specified separately.

| Token | Hex | Source |
|---|---|---|
| Oxblood | `#510309` | logo ground |
| Wine | `#790E0F` | banner red field, peak |
| Ember | `#B8323C` | lifted for contrast |
| Near-black | `#0B0B0C` | page ground |
| Panel | `#141315` | card / panel surfaces |
| Cream | `#F4EEE6` | primary text |
| Sand | `#D8CBB3` | body text |

Cream on wine is **9.68:1** (WCAG AAA). Ember on near-black is **3.34:1** — it
clears the 3:1 bar for large display text only, and is never used for body copy.
