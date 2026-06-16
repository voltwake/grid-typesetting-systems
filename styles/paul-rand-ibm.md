---
version: 1

meta:
  id: paul-rand-ibm
  name: Paul Rand / IBM Corporate Identity
  description: American corporate modernism — primary color blocks, 8-bar stripes, and Bodoni rebus clarity built to last forever.
  isDark: false
  tags: [modernist, professional, bold, minimal, historical]
  status: published
  tier: pro
  generatedBy: claude

origin:
  era: "1956 Rand begins IBM work; peak 1960s–1980s; principles endure"
  region: "New York City / Armonk, NY (IBM HQ)"
  regionZh: "美国纽约 / 康涅狄格州韦斯顿 / 纽约州阿蒙克（IBM 总部）"
  keyFigures: ["Paul Rand", "Eliot Noyes", "Thomas J. Watson Jr."]
  movements: ["American corporate modernism", "International Typographic Style", "Swiss-American graphic design"]

introduction: |
  Paul Rand built American corporate identity from the ground up: the IBM 8-bar logo, the ABC eye, the UPS shield, the NeXT cube. From 1956 to 1996 at IBM, he proved a mark could work at any size, in any medium, for decades — through rigorous grids, primary color blocks, and Bodoni rebus posters that turned business communication into art.

  This system channels that conviction. Flat primary rectangles, IBM Blue as anchor, slab-serif subheads beside geometric sans body text, zero ornament. Every element looks like it was printed on a well-made corporate manual in 1972 and will still look correct in 2072.

introductionZh: |
  保罗·兰德（Paul Rand，1914–1996）几乎以一人之力定义了美国企业视觉识别系统。从 1956 年起，他在 IBM 工作了四十年，创造了著名的 8 条横纹 IBM 标志（1972）、ABC 电视台的眼睛（1962）、UPS 盾牌（1961）、以及乔布斯委托的 NeXT 立方体（1986）。他坚持："一个标志必须在任何尺寸、任何媒介、永远都能成立。"

  这套系统继承了兰德的信念：IBM 蓝作为企业锚点，搭配红、绿、黄三原色作为扁平色块；Bodoni Moda 用于标题（兰德著名 rebus 海报的字体），IBM Plex Sans 处理正文，IBM Plex Serif 承担小标题。所有元素都像 1972 年印在企业手册上一样扁平、精确、严肃，并且确信它在五十年后仍然正确。

colors:
  primary:
    "50":  "#E8EEFB"
    "100": "#CAD6F5"
    "200": "#9BB0EC"
    "300": "#6B8AE2"
    "400": "#3C64D9"
    "500": "#0530AD"
    "600": "#042793"
    "700": "#03207A"
    "800": "#021860"
    "900": "#021347"
    "950": "#010A2E"
  secondary:
    "50":  "#FDE8E9"
    "100": "#FBD1D3"
    "200": "#F6A3A7"
    "300": "#F1757B"
    "400": "#EC474F"
    "500": "#E8000B"
    "600": "#C4000A"
    "700": "#9F0008"
    "800": "#7B0006"
    "900": "#560004"
    "950": "#2E0002"
  accent:
    "50":  "#E3F5E8"
    "100": "#C7EBD1"
    "200": "#90D7A3"
    "300": "#58C375"
    "400": "#21AF47"
    "500": "#198038"
    "600": "#146A2E"
    "700": "#105525"
    "800": "#0C3F1C"
    "900": "#082A12"
    "950": "#041509"
  neutral:
    "50":  "#F4F4F4"
    "100": "#E0E0E0"
    "200": "#C6C6C6"
    "300": "#A8A8A8"
    "400": "#8D8D8D"
    "500": "#6F6F6F"
    "600": "#525252"
    "700": "#393939"
    "800": "#262626"
    "900": "#161616"
    "950": "#000000"
  semantic:
    success: { bg: "#E3F5E8", text: "#105525", light: "#C7EBD1", border: "#198038" }
    warning: { bg: "#FEF5CC", text: "#7D5A00", light: "#FDE89E", border: "#F1C21B" }
    error:   { bg: "#FDE8E9", text: "#9F0008", light: "#FBD1D3", border: "#E8000B" }
    info:    { bg: "#E8EEFB", text: "#03207A", light: "#CAD6F5", border: "#0530AD" }
  background:
    page:    "#FFFFFF"
    surface: "#F4F4F4"
    subtle:  "#E0E0E0"
  text:
    primary:   "#000000"
    secondary: "#525252"
    muted:     "#8D8D8D"
    inverse:   "#FFFFFF"

typography:
  families:
    heading: "'Bodoni Moda', 'Didot', 'Bodoni 72', Georgia, serif"
    body:    "'IBM Plex Sans', 'Helvetica Neue', Arial, sans-serif"
    mono:    "'IBM Plex Mono', 'SF Mono', Menlo, Consolas, monospace"
    googleFontsImport: "https://fonts.googleapis.com/css2?family=Bodoni+Moda:ital,opsz,wght@0,6..96,400..900;1,6..96,400..900&family=IBM+Plex+Mono:wght@400;500;600&family=IBM+Plex+Sans:wght@300;400;500;600;700&family=IBM+Plex+Serif:wght@300;400;500;600;700&display=swap"
  scale:
    "2xs": "0.625rem"
    xs:    "0.75rem"
    sm:    "0.875rem"
    base:  "1rem"
    lg:    "1.125rem"
    xl:    "1.25rem"
    "2xl": "1.5rem"
    "3xl": "1.875rem"
    "4xl": "2.25rem"
    "5xl": "3rem"
    "6xl": "4rem"
    "7xl": "6rem"
  weights: {light: 300, normal: 400, medium: 500, semibold: 600, bold: 700, extrabold: 800}
  lineHeights: {tight: 1.1, snug: 1.25, normal: 1.5, relaxed: 1.625, loose: 1.8}
  letterSpacing: {tighter: "-0.04em", tight: "-0.02em", normal: "0", wide: "0.05em"}

spacing:
  base: "4px"
  scale: ["2px","4px","6px","8px","12px","16px","24px","32px","48px","64px","96px","128px"]
  container:      {sm: "640px", md: "768px", lg: "1024px", xl: "1280px", full: "100%"}
  gridGap:        {sm: "8px",  md: "16px", lg: "24px", xl: "48px"}
  sectionPadding: {sm: "32px", md: "64px", lg: "96px", xl: "128px"}

borders:
  radius: {none: "0", sm: "2px", md: "4px", lg: "4px", xl: "4px", full: "9999px"}
  color:  {default: "#E0E0E0", subtle: "#F4F4F4", strong: "#000000", focus: "#0530AD"}
  width:  {thin: "1px", default: "1px", thick: "2px"}
  style:  "solid"

shadows:
  none:  "none"
  xs:    "none"
  sm:    "none"
  md:    "none"
  lg:    "none"
  xl:    "none"
  "2xl": "none"
  inner: "none"
  focus: "0 0 0 3px rgba(5, 48, 173, 0.35)"

motion:
  level: "restrained"
  durations: {instant: "0ms", fast: "120ms", normal: "200ms", slow: "320ms", slower: "480ms"}
  easings:
    default: "cubic-bezier(0.4, 0, 0.2, 1)"
    in:      "cubic-bezier(0.4, 0, 1, 1)"
    out:     "cubic-bezier(0, 0, 0.2, 1)"
    spring:  "cubic-bezier(0.2, 0, 0.1, 1)"
  hoverPatterns: [tint, underline, stroke]
  reducedMotion: true

composition:
  layout:        "grid"
  contentWidth:  "container"
  framing:       "bordered"
  gridIntensity: "strong"
  rhythm:        "8px"

surfaceStyle: "flat"
blur:         "none"

iconography:
  treatment: "linear"
  set:       "custom"
  size:      {sm: "16px", md: "20px", lg: "24px"}
  stroke:    "2px"

components:
  button:
    primary:
      background: "#0530AD"
      color: "#FFFFFF"
      border: "1px solid #0530AD"
      shadow: "none"
      hoverBackground: "#042793"
      hoverShadow: "none"
      hoverColor: "#FFFFFF"
    secondary:
      background: "#FFFFFF"
      color: "#0530AD"
      border: "1px solid #0530AD"
      shadow: "none"
      hoverBackground: "#E8EEFB"
      hoverShadow: "none"
      hoverColor: "#03207A"
    ghost:
      background: "transparent"
      color: "#000000"
      border: "1px solid transparent"
      shadow: "none"
      hoverBackground: "#F4F4F4"
      hoverShadow: "none"
      hoverColor: "#000000"
    danger:
      background: "#E8000B"
      color: "#FFFFFF"
      border: "1px solid #E8000B"
      shadow: "none"
      hoverBackground: "#C4000A"
      hoverShadow: "none"
      hoverColor: "#FFFFFF"
    sizes:
      sm: { height: "32px", padding: "0 12px", fontSize: "0.875rem" }
      md: { height: "40px", padding: "0 16px", fontSize: "1rem" }
      lg: { height: "48px", padding: "0 24px", fontSize: "1.125rem" }
    borderRadius: "4px"
    fontWeight: 600
    letterSpacing: "0"
    textTransform: "none"
  input:
    background: "#FFFFFF"
    color: "#000000"
    border: "1px solid #8D8D8D"
    borderRadius: "4px"
    padding: "10px 12px"
    focusBorder: "2px solid #0530AD"
    placeholderColor: "#8D8D8D"
  card:
    base:
      background: "#FFFFFF"
      border: "1px solid #E0E0E0"
      borderRadius: "4px"
      padding: "24px"
      shadow: "none"
    hover:
      shadow: "none"
      transform: "none"
---

# Paul Rand / IBM Corporate Identity

> American corporate modernism — primary color blocks, 8-bar stripes, and Bodoni rebus clarity built to last forever.

## Origin

Paul Rand (1914–1996) is the father of American corporate identity. Hired in 1956 by IBM design director Eliot Noyes under CEO Thomas J. Watson Jr., Rand spent four decades teaching a skeptical business world that a logo was not decoration but infrastructure — it had to work at any size, in any medium, forever. His IBM 8-bar logo (1972) compressed the three letters into horizontal stripes; his Eye-Bee-M rebus poster (1981) proved corporate communication could be witty without being soft.

Rand synthesized Swiss International Typographic Style with American commercial confidence. Rigorous grids, primary color blocks inherited from the Bauhaus, Bodoni for display, slab serifs for subheads, and Helvetica-family sans for body text. The ABC eye (1962), UPS shield (1961), and NeXT cube (1986, commissioned by Steve Jobs) all share the same DNA: flat color, mathematical spacing, zero ornament, and the conviction that seriousness is itself a style.

## Overview

Composition cues:
- **Layout**: Strict 12-column grid with strong column alignment; rectangular color-block compositions
- **Content width**: Container (1280px max) with generous gutters; never full-bleed text
- **Framing**: Bordered — 1px hairline dividers and clean rectangular panels, no glass or blur
- **Grid intensity**: Strong — every element sits on the grid; 8px rhythm is non-negotiable
- **Rhythm**: 8px base with 4px micro-adjustments

## Colors

IBM Blue `#0530AD` is the corporate anchor. Around it, Rand's primary system — red `#E8000B`, green `#198038`, yellow `#F1C21B` — appears as flat Bauhaus-influenced blocks, never as gradients or tints. White is the default page; black is the default type. The palette is deliberately primary, deliberately reduced, and deliberately confident. A single accent color per composition is the rule; two is a decision; three is a poster.

**Role usage**:
- Page background → `colors.background.page` (`#FFFFFF`)
- Surface panels → `colors.background.surface` (`#F4F4F4`)
- Body text → `colors.text.primary` (`#000000`)
- Secondary text → `colors.text.secondary` (`#525252`)
- Primary actions & links → `colors.primary.500` (IBM Blue `#0530AD`)
- Accent color blocks → `colors.secondary.500` / `colors.accent.500`
- Hairline borders → `colors.neutral.100` (`#E0E0E0`)
- Focus rings → `colors.primary.500` at 35% alpha

## Typography

Type voice: mathematical, editorial, serious. Bodoni Moda for display captures Rand's signature rebus-poster headlines with their high-contrast stroke modulation. IBM Plex Serif (a slab descendant of City Medium) handles subheads and editorial callouts. IBM Plex Sans carries all body copy with a geometric, legible precision. Weights are used structurally, never decoratively — bold is for emphasis, not flavor.

**Text styles**:
- `display-xl` — Bodoni Moda, 96px, weight 700, line-height 1.0, letter-spacing -0.04em
- `display-lg` — Bodoni Moda, 64px, weight 700, line-height 1.05, letter-spacing -0.03em
- `display-md` — Bodoni Moda, 48px, weight 600, line-height 1.1, letter-spacing -0.02em
- `heading-1` — IBM Plex Serif, 36px, weight 600, line-height 1.2, letter-spacing -0.01em
- `heading-2` — IBM Plex Serif, 28px, weight 600, line-height 1.25, letter-spacing -0.01em
- `heading-3` — IBM Plex Sans, 20px, weight 600, line-height 1.3, letter-spacing 0
- `body-lg` — IBM Plex Sans, 18px, weight 400, line-height 1.55, letter-spacing 0
- `body-md` — IBM Plex Sans, 16px, weight 400, line-height 1.5, letter-spacing 0
- `caption` — IBM Plex Sans, 12px, weight 500, line-height 1.4, letter-spacing 0.05em, uppercase
- `mono-md` — IBM Plex Mono, 14px, weight 400, line-height 1.5, letter-spacing 0

## Spacing & Layout

- Base unit: **4px**, primary rhythm **8px** — every dimension is a multiple
- Scale: 2 / 4 / 6 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128 px
- Container max: **1280px** (xl) with 24–48px horizontal gutters
- Grid gap default: **24px**; hero layouts use **48px**
- Section padding: **96px** desktop / **64px** tablet / **32px** mobile
- Typographic baseline: 8px vertical rhythm; body leading 24px (1.5 × 16px)

## Elevation & Depth

Materiality is **printed ink on paper**. No drop shadows, no blur, no translucency, no gradients. Elevation is communicated structurally — through color contrast, hairline borders, and placement on the grid. A card is a card because it has a 1px `#E0E0E0` border and sits on a `#F4F4F4` surface, not because it floats.

- Surface style: **flat** — single plane, no layering
- Blur: **none**
- Shadow ladder: all `none` except `focus` (a 3px `#0530AD` ring at 35% alpha for accessibility)
- Depth cues: hairline borders, color-block backgrounds, grid positioning

## Shapes

- Corner radius: **4px** across the board — buttons, inputs, cards, panels
- Small tokens (chips, dots, inline tags): **2px**
- Pills & avatars: full round only when required by function (e.g., status dots)
- Primary vocabulary: rectangles, hard-edged squares, perfect circles; no rounded blobs or organic curves
- Dividers: 1px solid `#E0E0E0` or 2px solid `#000000` for structural rules

## Motion

Motion is **restrained and purposeful** — the temperament of a corporate film from 1975. Transitions exist only to clarify state changes, never to entertain. Color fills, underline draws, and stroke-weight shifts carry the load. No bounces, no springs that overshoot, no parallax.

- Level: **restrained**
- Durations: instant 0ms, fast 120ms, normal 200ms, slow 320ms, slower 480ms
- Easings: `cubic-bezier(0.4, 0, 0.2, 1)` as default; `cubic-bezier(0, 0, 0.2, 1)` for entrances
- Hover patterns: **tint** (color fill on buttons), **underline** (draws on links), **stroke** (border thickens on focus)
- Reduced motion: honor `prefers-reduced-motion` — cut durations to 0 and drop transitions

## Techniques

### 8-Bar Stripe Motif

The DNA of the IBM logo — eight horizontal stripes compressed into letterforms. Use as a background fill, a decorative divider, or a loading indicator.

```css
.ibm-8bar {
  --bar-color: #0530AD;
  --bar-count: 8;
  background-image: repeating-linear-gradient(
    to bottom,
    var(--bar-color) 0,
    var(--bar-color) 6px,
    transparent 6px,
    transparent 12px
  );
  background-size: 100% 96px; /* 8 bars × 12px */
  background-repeat: no-repeat;
  min-height: 96px;
}

.ibm-8bar--horizontal {
  background-image: repeating-linear-gradient(
    to right,
    var(--bar-color) 0,
    var(--bar-color) 6px,
    transparent 6px,
    transparent 12px
  );
  background-size: 96px 100%;
}
```

### Primary Color Block

Rand's Bauhaus-inherited composition tool — a full-saturation rectangle used to chunk a page into zones. One block per region; never overlap color blocks with text of a clashing primary.

```css
.rand-block {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0; /* color blocks touch, never separated */
  border: 1px solid #000000;
}
.rand-block > .block-red    { background: #E8000B; color: #FFFFFF; padding: 48px; }
.rand-block > .block-blue   { background: #0530AD; color: #FFFFFF; padding: 48px; }
.rand-block > .block-yellow { background: #F1C21B; color: #000000; padding: 48px; }
.rand-block > .block-white  { background: #FFFFFF; color: #000000; padding: 48px; }

.rand-block h2 {
  font-family: 'Bodoni Moda', Georgia, serif;
  font-size: 3rem;
  font-weight: 700;
  line-height: 1.05;
  letter-spacing: -0.02em;
  margin: 0;
}
```

### Rebus Composition

The logic of the Eye-Bee-M poster — a three-cell horizontal grid where each cell holds a single object (image, glyph, or word) of equal visual weight, joined by implied reading order.

```css
.rand-rebus {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  align-items: center;
  gap: 24px;
  padding: 48px;
  background: #FFFFFF;
  border: 2px solid #000000;
  font-family: 'Bodoni Moda', Georgia, serif;
  font-size: clamp(4rem, 12vw, 9rem);
  font-weight: 700;
  line-height: 1;
  text-align: center;
  color: #000000;
}
.rand-rebus > .cell {
  aspect-ratio: 1 / 1;
  display: flex;
  align-items: center;
  justify-content: center;
}
.rand-rebus > .cell--accent { background: #F1C21B; }
.rand-rebus > .cell--bars {
  background: repeating-linear-gradient(
    to bottom, #0530AD 0 12%, transparent 12% 25%
  );
}
```

## Iconography

Linear, 2px stroke, perfectly geometric — icons are drawn with the same ruler as the grid. Use a custom set built from circles, squares, and straight lines; fall back to Lucide when custom assets aren't available. No filled or duotone icons, no rounded caps without a functional reason.

- Treatment: **linear** outlines only
- Set: **custom** preferred; Lucide as fallback
- Stroke: **2px**, square linecaps, miter joins
- Sizes: 16 / 20 / 24 px

## Do's & Don'ts

### ✓ Do
- Use IBM Blue `#0530AD` as the anchor for primary actions, links, and brand moments
- Compose pages from flat primary color blocks aligned to the grid
- Set display headlines in Bodoni Moda with tight negative tracking
- Let hairline 1px borders and white space do the work of shadows
- Keep every dimension on the 8px rhythm

### ✗ Don't
- Introduce decorative or playful elements — ornament has no place here
- Use script, handwritten, or novelty fonts in any role
- Round corners beyond 4px or use soft organic shapes
- Apply gradients, glassmorphism, or drop shadows
- Reach for dark moody palettes — this system is bright, printed, and confident
- Add hand-drawn, textured, or organic elements that would make Paul Rand uncomfortable

## Applications

Best-fit for enterprise and B2B interfaces, financial dashboards, corporate marketing sites, technical documentation portals, annual reports, and any brand that wants to project trustworthy institutional gravitas. The system excels where clarity, seriousness, and a printed-manual sensibility are assets — think IBM, consulting firms, research institutions, and legacy industries repositioning for the future. Avoid for consumer lifestyle, children's products, or any context that rewards warmth over rigor.
