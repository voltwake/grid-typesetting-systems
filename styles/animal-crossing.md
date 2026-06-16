---
version: 1

meta:
  id: animal-crossing-horizons
  name: "Animal Crossing — New Horizons"
  description: "Pastel mint and sand cream cozy-game UI with marshmallow-rounded bubbles and kawaii typography"
  isDark: false
  tags: [playful, friendly, warm, organic, handmade]
  status: published
  tier: pro
  generatedBy: claude

origin:
  era: "2001 series debut; New Horizons March 2020"
  region: "Kyoto, Japan"
  regionZh: "日本京都"
  keyFigures: [Aya Kyogoku, Hisashi Nogami, Katsuya Eguchi, Nintendo EPD]
  movements: [Cozy gaming, Kawaii UI, Life-sim genre]

introduction: |
  Animal Crossing: New Horizons arrived in March 2020 as the world retreated indoors, becoming the defining comfort-media artifact of the pandemic era. Its visual language — pastel mint surfaces, sand-cream grounds, and marshmallow-rounded UI bubbles — channels a Sanrio-soft kawaii sensibility through Nintendo's meticulous craft.

  Every element radiates "no pressure": chunky lozenge buttons, leaf-shaped icons, and speech-balloon dialogs with character avatars create an interface that feels hand-held rather than engineered. The palette never rises above a gentle whisper of saturation, keeping the entire experience bathed in perpetual soft daylight.
introductionZh: |
  《集合啦！动物森友会》于2020年3月登陆Nintendo Switch，恰逢全球居家隔离，成为疫情时代最具代表性的治愈系游戏。其视觉语言以薄荷绿为主色调，搭配沙滩奶油色地面和棉花糖般圆润的气泡UI，将三丽鸥式的可爱美学融入任天堂精湛的界面设计之中。

  所有元素都传递着"不施压"的温柔：胖嘟嘟的药丸按钮、树叶形图标、带角色头像的对话气泡——整个界面像被轻轻捧在手心，而非冷冰冰的工程产物。配色永远不会超过柔和的低饱和度，让整个体验沐浴在永恒的柔光白昼之中。

colors:
  primary:
    "50": "#f0f9f2"
    "100": "#ddf3e2"
    "200": "#c8e8d0"
    "300": "#b8e3c3"
    "400": "#A8DEB6"
    "500": "#A8DEB6"
    "600": "#7cc494"
    "700": "#5da876"
    "800": "#438a5a"
    "900": "#2d6b42"
    "950": "#1a4d2d"
  secondary:
    "50": "#fefcf4"
    "100": "#fdf8e6"
    "200": "#fbf3d7"
    "300": "#f9eec8"
    "400": "#F8EFCF"
    "500": "#F8EFCF"
    "600": "#e8d89a"
    "700": "#d4be6a"
    "800": "#b89e44"
    "900": "#8c7730"
    "950": "#5e4f1f"
  accent:
    "50": "#fff5f0"
    "100": "#ffe8dc"
    "200": "#ffd4c0"
    "300": "#ffbfa3"
    "400": "#FFA07A"
    "500": "#FFA07A"
    "600": "#e87a4e"
    "700": "#cc5a30"
    "800": "#a3421f"
    "900": "#7a3018"
    "950": "#521e0f"
  neutral:
    "50": "#f6f8f4"
    "100": "#edf0ea"
    "200": "#dde2d8"
    "300": "#c4ccbc"
    "400": "#a3ad98"
    "500": "#7A8B6C"
    "600": "#657558"
    "700": "#4A5A3A"
    "800": "#3a4830"
    "900": "#2a3522"
    "950": "#1a2215"
  semantic:
    success: { bg: "#d4edda", text: "#2d6b42", light: "#e8f5ec", border: "#7cc494" }
    warning: { bg: "#fff3cd", text: "#8c7730", light: "#fffbe6", border: "#e8d89a" }
    error:   { bg: "#fde2e2", text: "#a3421f", light: "#fff0f0", border: "#f5a3a3" }
    info:    { bg: "#d6eef5", text: "#2a6a7a", light: "#e8f6fa", border: "#A7D8E8" }
  background:
    page: "#A8DEB6"
    surface: "#F8EFCF"
    subtle: "#C8E8D0"
  text:
    primary: "#4A5A3A"
    secondary: "#7A8B6C"
    muted: "#a3ad98"
    inverse: "#ffffff"

typography:
  families:
    heading: "'FOT-Rodin', 'Quicksand', 'Nunito', sans-serif"
    body: "'Quicksand', 'Nunito', sans-serif"
    mono: "'JetBrains Mono', 'Fira Code', monospace"
    googleFontsImport: "https://fonts.googleapis.com/css2?family=Quicksand:wght@400;500;600;700&family=Nunito:wght@400;600;700&family=JetBrains+Mono:wght@400;500&display=swap"
  scale:
    "2xs": "0.625rem"
    xs: "0.75rem"
    sm: "0.875rem"
    base: "1rem"
    lg: "1.125rem"
    xl: "1.25rem"
    "2xl": "1.5rem"
    "3xl": "1.875rem"
    "4xl": "2.25rem"
    "5xl": "3rem"
    "6xl": "4rem"
    "7xl": "6rem"
  weights: {light: 300, normal: 400, medium: 500, semibold: 600, bold: 700, extrabold: 800}
  lineHeights: {tight: 1.2, snug: 1.375, normal: 1.5, relaxed: 1.625, loose: 1.8}
  letterSpacing: {tighter: "-0.04em", tight: "-0.02em", normal: "0", wide: "0.05em"}

spacing:
  base: "4px"
  scale: ["2px","4px","6px","8px","12px","16px","24px","32px","48px","64px","96px","128px"]
  container: {sm: "640px", md: "768px", lg: "1024px", xl: "1280px", full: "100%"}
  gridGap: {sm: "8px", md: "16px", lg: "24px", xl: "48px"}
  sectionPadding: {sm: "32px", md: "64px", lg: "96px", xl: "128px"}

borders:
  radius: {none: "0", sm: "12px", md: "16px", lg: "20px", xl: "24px", full: "9999px"}
  color: {default: "#c8e8d0", subtle: "#ddf3e2", strong: "#7cc494", focus: "#A7D8E8"}
  width: {thin: "1px", default: "2px", thick: "3px"}
  style: "solid"

shadows:
  none: "none"
  xs: "0 1px 3px rgba(135,170,135,0.08)"
  sm: "0 2px 6px rgba(135,170,135,0.12)"
  md: "0 4px 12px rgba(135,170,135,0.18)"
  lg: "0 8px 24px rgba(135,170,135,0.22)"
  xl: "0 12px 36px rgba(135,170,135,0.26)"
  "2xl": "0 20px 48px rgba(135,170,135,0.30)"
  inner: "inset 0 2px 4px rgba(135,170,135,0.08)"
  focus: "0 0 0 3px rgba(167,216,232,0.45)"

motion:
  level: "playful"
  durations: {instant: "0ms", fast: "120ms", normal: "250ms", slow: "400ms", slower: "600ms"}
  easings:
    default: "cubic-bezier(0.34, 1.56, 0.64, 1)"
    in: "cubic-bezier(0.55, 0, 1, 0.45)"
    out: "cubic-bezier(0, 0.55, 0.45, 1)"
    spring: "cubic-bezier(0.34, 1.8, 0.64, 1)"
  hoverPatterns: [lift, scale, tint]
  reducedMotion: true

composition:
  layout: "grid"
  contentWidth: "container"
  framing: "solid"
  gridIntensity: "soft"
  rhythm: "8px"

surfaceStyle: "solid"
blur: "none"

iconography:
  treatment: "filled"
  set: "phosphor"
  size: {sm: "16px", md: "20px", lg: "24px"}
  stroke: "2px"

components:
  button:
    primary:
      background: "#A8DEB6"
      color: "#4A5A3A"
      border: "none"
      shadow: "0 4px 12px rgba(135,170,135,0.18)"
      hoverBackground: "#7cc494"
      hoverShadow: "0 6px 16px rgba(135,170,135,0.26)"
      hoverColor: "#ffffff"
    secondary:
      background: "#F8EFCF"
      color: "#4A5A3A"
      border: "2px solid #e8d89a"
      shadow: "0 2px 6px rgba(135,170,135,0.12)"
      hoverBackground: "#fbf3d7"
      hoverShadow: "0 4px 12px rgba(135,170,135,0.18)"
      hoverColor: "#4A5A3A"
    ghost:
      background: "transparent"
      color: "#4A5A3A"
      border: "none"
      shadow: "none"
      hoverBackground: "rgba(168,222,182,0.2)"
      hoverShadow: "none"
      hoverColor: "#4A5A3A"
    danger:
      background: "#fde2e2"
      color: "#a3421f"
      border: "2px solid #f5a3a3"
      shadow: "0 2px 6px rgba(163,66,31,0.1)"
      hoverBackground: "#f5a3a3"
      hoverShadow: "0 4px 12px rgba(163,66,31,0.18)"
      hoverColor: "#ffffff"
    sizes:
      sm: {height: "36px", padding: "0 16px", fontSize: "0.875rem"}
      md: {height: "44px", padding: "0 24px", fontSize: "1rem"}
      lg: {height: "52px", padding: "0 32px", fontSize: "1.125rem"}
    borderRadius: "24px"
    fontWeight: 600
    letterSpacing: "0"
    textTransform: "none"
  input:
    background: "#ffffff"
    color: "#4A5A3A"
    border: "2px solid #c8e8d0"
    borderRadius: "16px"
    padding: "12px 16px"
    focusBorder: "#A7D8E8"
    placeholderColor: "#a3ad98"
  card:
    base:
      background: "#F8EFCF"
      border: "none"
      borderRadius: "20px"
      padding: "24px"
      shadow: "0 4px 12px rgba(135,170,135,0.18)"
    hover:
      shadow: "0 8px 24px rgba(135,170,135,0.22)"
      transform: "translateY(-2px)"
---

# Animal Crossing — New Horizons

> Pastel mint and sand cream cozy-game UI with marshmallow-rounded bubbles and kawaii typography

## Origin

Animal Crossing: New Horizons launched on Nintendo Switch in March 2020, just as global lockdowns began. Directed by Aya Kyogoku and produced by Hisashi Nogami at Nintendo EPD in Kyoto, it became the defining comfort-media artifact of the pandemic — selling over 44 million copies and turning deserted-island decoration into a universal coping mechanism. The series originated in 2001 on GameCube under creator Katsuya Eguchi.

The visual identity descends from Nintendo's kawaii UI tradition and Sanrio-influenced character design. Every interface element — from the NookPhone home screen to Tom Nook's speech bubbles — uses marshmallow-rounded shapes, pastel mint and cream tones, and the proprietary FOT-Rodin typeface with its distinctive flat-bottom letterforms. The result is an interface that feels handmade, unhurried, and impossibly gentle.

## Overview

Composition cues:
- **Layout**: Grid-based (NookPhone app grid), with generous padding and breathing room
- **Content width**: Container — never edge-to-edge, always cushioned
- **Framing**: Solid rounded-rectangle bubbles floating on pastel backgrounds
- **Grid intensity**: Soft — visible structure but never rigid or mechanical

## Colors

The palette is permanently set to golden-hour daylight: soft pastel mint dominates as the world color, sand cream grounds every surface, and coral/pink/sky accents appear sparingly as character blush, floral highlights, and ambient sky. Saturation never exceeds a gentle whisper — nothing screams, everything hums.

**Role usage**:
- Page background → `colors.background.page` (pastel mint #A8DEB6)
- Card / surface panels → `colors.background.surface` (sand cream #F8EFCF)
- Subtle section dividers → `colors.background.subtle` (#C8E8D0)
- Primary actions / active states → `colors.primary.500`
- Warm accents / notifications → `colors.accent.500` (coral #FFA07A)
- Sky / info / focus rings → semantic info border (#A7D8E8)
- Floral / decorative touches → cherry pink #FFB6C8
- Body text → `colors.text.primary` (forest green #4A5A3A)

## Typography

The type voice is kawaii-rounded and disarmingly friendly — FOT-Rodin's flat-bottom letterforms give headings a toy-like quality, while Quicksand provides a bubbly geometric body. Everything reads lowercase-casual; uppercase is reserved only for single-word labels. Weight stays medium-to-bold, never thin or sharp.

**Text styles**:
- `display-xl` — Quicksand, 96px, weight 700, line-height 1.0, letter-spacing -0.02em
- `display-lg` — Quicksand, 64px, weight 700, line-height 1.1, letter-spacing -0.02em
- `heading-1` — Quicksand, 48px, weight 700, line-height 1.2, letter-spacing 0
- `heading-2` — Quicksand, 36px, weight 600, line-height 1.25, letter-spacing 0
- `body-lg` — Quicksand, 18px, weight 500, line-height 1.6, letter-spacing 0
- `body-md` — Quicksand, 16px, weight 400, line-height 1.5, letter-spacing 0
- `caption` — Quicksand, 13px, weight 500, line-height 1.4, letter-spacing 0.05em
- `mono-md` — JetBrains Mono, 14px, weight 400, line-height 1.5, letter-spacing 0

## Spacing & Layout

- Base unit: 4px; primary rhythm on 8px
- Scale: 2 / 4 / 6 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128 px
- Container max-width: 1024px (cozy, never sprawling)
- Section padding: 64px vertical minimum; 96px on large screens
- Card internal padding: 24px (generous breathing room)
- Grid gap: 16px default, 24px between cards

## Elevation & Depth

Surfaces feel like soft paper cutouts resting on a pastel background — gentle drop shadows with a green tint create depth without drama. No hard edges, no dramatic contrasts. The shadow color always carries a hint of the mint primary to keep everything harmonious.

- Surface style: solid rounded bubbles on pastel ground
- Blur: none (shadows only, no glass/blur effects)
- Shadow ladder: xs (1px) → sm (6px) → md (12px) → lg (24px) → xl (36px)
- All shadows use `rgba(135,170,135,...)` for green-tinted softness
- Focus ring: sky-blue glow `0 0 0 3px rgba(167,216,232,0.45)`

## Shapes

- Button radius: 24px (full lozenge pill)
- Card radius: 20px (chunky rounded rectangle)
- Input radius: 16px
- Small elements (tags, badges): 12px
- Avatar / icon containers: 9999px (full circle)
- Nothing below 12px radius — sharp corners are forbidden

## Motion

Motion is playful and bouncy — elements pop in with overshoot springs, hover states lift gently, and transitions feel like a friendly wave rather than a mechanical slide. Everything respects reduced-motion preferences.

- Level: playful
- Default easing: `cubic-bezier(0.34, 1.56, 0.64, 1)` (spring overshoot)
- Durations: fast 120ms (micro), normal 250ms (transitions), slow 400ms (page)
- Hover patterns: lift (translateY -2px), scale (1.02), tint (background lighten)
- Enter animations: scale from 0.9 + fade, with spring easing
- Reduced motion: crossfade only, no transform

## Techniques

### Bubble Speech Balloon
Dialog containers styled as character speech bubbles with a triangular tail and avatar.
```css
.speech-bubble {
  background: #F8EFCF;
  border-radius: 20px;
  padding: 20px 24px;
  position: relative;
  box-shadow: 0 4px 12px rgba(135,170,135,0.18);
}
.speech-bubble::after {
  content: '';
  position: absolute;
  bottom: -10px;
  left: 32px;
  width: 20px;
  height: 20px;
  background: #F8EFCF;
  border-radius: 0 0 12px 0;
  transform: rotate(45deg);
}
```

### Pastel Airbrush Gradient Background
The signature sand-to-mint sky gradient that defines the island atmosphere.
```css
.island-bg {
  background: linear-gradient(
    180deg,
    #A7D8E8 0%,
    #A8DEB6 40%,
    #C8E8D0 70%,
    #F8EFCF 100%
  );
  min-height: 100vh;
}
```

### Leaf Medallion Stamp
The iconic leaf logo rendered as a decorative CSS element.
```css
.leaf-stamp {
  width: 48px;
  height: 48px;
  background: #A8DEB6;
  border-radius: 4px 24px 4px 24px;
  box-shadow: 0 2px 8px rgba(135,170,135,0.2);
  display: flex;
  align-items: center;
  justify-content: center;
}
```

## Iconography

Icons are filled and rounded to match the bubble UI — no sharp strokes or thin lines. Phosphor icons in their "fill" variant provide the right chunky-cute weight. Icon containers are always circular with a pastel tint background.

- Treatment: filled (rounded, chunky)
- Set: Phosphor (fill variant)
- Stroke: 2px where outline is used

## Do's & Don'ts

### ✓ Do
- Use 24px+ border-radius on every interactive element
- Keep all colors in the soft pastel range (low saturation, high lightness)
- Apply green-tinted shadows (`rgba(135,170,135,...)`) for cohesive depth
- Use Quicksand at medium/semibold weight for friendly readability
- Maintain generous padding — let elements breathe like island life

### ✗ Don't
- Use sharp 90° corners — everything must be chunky-rounded
- Use saturated or neon green — must be soft pastel mint only
- Apply dark mode — the world is daylight forever
- Use tech/corporate sans-serif fonts — must read kawaii and soft
- Use photographic textures — keep surfaces flat pastel
- Use aggressive marketing tone — the whole game is "no pressure"

## Applications

This system is ideal for cozy lifestyle apps, casual gaming interfaces, children's educational platforms, community forums with a gentle tone, and any product that wants to feel handmade, unhurried, and welcoming. It pairs naturally with illustration-heavy layouts, character-driven onboarding, and reward/collection mechanics.
