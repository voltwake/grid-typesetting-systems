---
version: 1

meta:
  id: spacex-starship-falcon-white
  name: "SpaceX Starship / Falcon"
  description: "Stainless-steel industrial aerospace aesthetic — runway white, tight Helvetica-lineage type, and a single Raptor-flame orange accent"
  isDark: false
  tags: [technical, bold, futuristic, professional, narrative]
  status: published
  tier: pro
  generatedBy: claude

origin:
  era: "2002–present; current visual identity ~2020–2024"
  region: "Hawthorne, California / Boca Chica, Texas / Cape Canaveral, Florida"
  regionZh: "美国加州霍桑 / 德州博卡奇卡 / 佛州卡纳维拉尔角"
  keyFigures: ["Elon Musk", "Tom Mueller", "Hans Koenigsmann", "Andy Krebs"]
  movements: ["New Space commercial launch", "Reusable orbital rocketry", "NASA Commercial Crew Program"]

introduction: |
  SpaceX turned orbital rocketry into a televised spectacle — stainless-steel Starships catching sunlight on the pad at Boca Chica, Falcon 9 boosters threading back through the atmosphere to land on drone ships. The visual language is industrial restraint: brushed-metal white surfaces, tight geometric sans-serif type borrowed from highway signage, and a single searing orange accent drawn from Raptor engine plumes.

  This system captures that photographic doctrine — the frost-beaded hull at dawn, the three-meter FAA stencil numerals, the countdown clock ticking toward T-0. Every element earns its place through engineering necessity, not decoration.
introductionZh: |
  SpaceX 将轨道火箭发射变成了一场全球直播的视觉盛事——不锈钢星舰在博卡奇卡发射台上反射晨光，猎鹰9号助推器穿越大气层精准着陆于无人驳船。其视觉语言是工业级的克制：拉丝金属白色表面、源自公路标识的紧凑几何无衬线字体，以及唯一允许饱和的猛禽发动机火焰橙色。

  这套设计系统捕捉了那种摄影教条——黎明时凝结着霜珠的箭体蒙皮、三米高的FAA注册编号模板字、倒计时归零前的每一秒。每个元素都因工程必要性而存在，而非装饰。

colors:
  primary:
    "50": "#FFF3EC"
    "100": "#FFE2D0"
    "200": "#FFC49E"
    "300": "#FFA06B"
    "400": "#FF8543"
    "500": "#FF6B1A"
    "600": "#E55A0F"
    "700": "#BF4508"
    "800": "#993606"
    "900": "#732804"
    "950": "#4D1A02"
  secondary:
    "50": "#EEF2F8"
    "100": "#D6DFED"
    "200": "#ADBFDB"
    "300": "#849FC9"
    "400": "#5B7FB7"
    "500": "#1F3A6B"
    "600": "#1A3160"
    "700": "#152850"
    "800": "#101F3E"
    "900": "#0B162D"
    "950": "#060C1A"
  accent:
    "50": "#FCEEF0"
    "100": "#F8D4DA"
    "200": "#F0A5B2"
    "300": "#E87689"
    "400": "#DF4E63"
    "500": "#D7263D"
    "600": "#BF1F34"
    "700": "#9E192B"
    "800": "#7D1322"
    "900": "#5C0E19"
    "950": "#3B0910"
  neutral:
    "50": "#F4F5F7"
    "100": "#E8EAEE"
    "200": "#D1D5DB"
    "300": "#B8BEC7"
    "400": "#A8AEB8"
    "500": "#6B7280"
    "600": "#555B67"
    "700": "#3F444E"
    "800": "#2A2D34"
    "900": "#14161A"
    "950": "#0A0B0E"
  semantic:
    success: { bg: "#ECFDF5", text: "#065F46", light: "#D1FAE5", border: "#6EE7B7" }
    warning: { bg: "#FFFBEB", text: "#92400E", light: "#FEF3C7", border: "#FCD34D" }
    error:   { bg: "#FEF2F2", text: "#991B1B", light: "#FEE2E2", border: "#FCA5A5" }
    info:    { bg: "#EEF2F8", text: "#1F3A6B", light: "#D6DFED", border: "#849FC9" }
  background:
    page: "#F4F5F7"
    surface: "#FFFFFF"
    subtle: "#E8EAEE"
  text:
    primary: "#0A0B0E"
    secondary: "#555B67"
    muted: "#A8AEB8"
    inverse: "#F4F5F7"

typography:
  families:
    heading: "'D-DIN', 'DIN Alternate', sans-serif"
    body: "'Inter', -apple-system, sans-serif"
    mono: "'JetBrains Mono', 'Fira Code', monospace"
    googleFontsImport: "https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;700&display=swap"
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
  weights: { light: 300, normal: 400, medium: 500, semibold: 600, bold: 700, extrabold: 800 }
  lineHeights: { tight: 1.1, snug: 1.25, normal: 1.5, relaxed: 1.625, loose: 1.8 }
  letterSpacing: { tighter: "-0.04em", tight: "-0.02em", normal: "0", wide: "0.05em" }

spacing:
  base: "8px"
  scale: ["2px","4px","8px","12px","16px","24px","32px","48px","64px","96px","128px","160px"]
  container: { sm: "640px", md: "768px", lg: "1024px", xl: "1280px", full: "100%" }
  gridGap: { sm: "8px", md: "16px", lg: "24px", xl: "48px" }
  sectionPadding: { sm: "32px", md: "64px", lg: "96px", xl: "128px" }

borders:
  radius: { none: "0", sm: "2px", md: "4px", lg: "6px", xl: "8px", full: "9999px" }
  color: { default: "#A8AEB8", subtle: "#E8EAEE", strong: "#0A0B0E", focus: "#FF6B1A" }
  width: { thin: "1px", default: "1px", thick: "2px" }
  style: "solid"

shadows:
  none: "none"
  xs: "0 1px 0 rgba(168,174,184,0.4)"
  sm: "0 1px 0 #A8AEB8"
  md: "0 1px 0 #A8AEB8"
  lg: "0 2px 4px rgba(10,11,14,0.08)"
  xl: "0 4px 8px rgba(10,11,14,0.10)"
  "2xl": "0 8px 16px rgba(10,11,14,0.12)"
  inner: "inset 0 1px 2px rgba(10,11,14,0.04)"
  focus: "0 0 0 3px rgba(255,107,26,0.25)"

motion:
  level: "restrained"
  durations: { instant: "0ms", fast: "100ms", normal: "200ms", slow: "350ms", slower: "500ms" }
  easings:
    default: "cubic-bezier(0.4, 0, 0.2, 1)"
    in: "cubic-bezier(0.4, 0, 1, 1)"
    out: "cubic-bezier(0, 0, 0.2, 1)"
    spring: "cubic-bezier(0.34, 1.56, 0.64, 1)"
  hoverPatterns: ["opacity", "lift", "tint"]
  reducedMotion: true

composition:
  layout: "grid"
  contentWidth: "container"
  framing: "bordered"
  gridIntensity: "strong"
  rhythm: "8px"

surfaceStyle: "flat"
blur: "none"

iconography:
  treatment: "linear"
  set: "lucide"
  size: { sm: "16px", md: "20px", lg: "24px" }
  stroke: "1.5px"

components:
  button:
    primary:
      background: "#FF6B1A"
      color: "#FFFFFF"
      border: "none"
      shadow: "none"
      hoverBackground: "#E55A0F"
      hoverShadow: "0 1px 0 #A8AEB8"
      hoverColor: "#FFFFFF"
    secondary:
      background: "#FFFFFF"
      color: "#0A0B0E"
      border: "1px solid #A8AEB8"
      shadow: "none"
      hoverBackground: "#F4F5F7"
      hoverShadow: "none"
      hoverColor: "#0A0B0E"
    ghost:
      background: "transparent"
      color: "#0A0B0E"
      border: "none"
      shadow: "none"
      hoverBackground: "#E8EAEE"
      hoverShadow: "none"
      hoverColor: "#0A0B0E"
    danger:
      background: "#D7263D"
      color: "#FFFFFF"
      border: "none"
      shadow: "none"
      hoverBackground: "#BF1F34"
      hoverShadow: "none"
      hoverColor: "#FFFFFF"
    sizes:
      sm: { height: "32px", padding: "0 12px", fontSize: "0.75rem" }
      md: { height: "40px", padding: "0 16px", fontSize: "0.875rem" }
      lg: { height: "48px", padding: "0 24px", fontSize: "1rem" }
    borderRadius: "2px"
    fontWeight: 600
    letterSpacing: "0.05em"
    textTransform: "uppercase"
  input:
    background: "#FFFFFF"
    color: "#0A0B0E"
    border: "1px solid #A8AEB8"
    borderRadius: "2px"
    padding: "10px 12px"
    focusBorder: "#FF6B1A"
    placeholderColor: "#A8AEB8"
  card:
    base:
      background: "#FFFFFF"
      border: "1px solid #E8EAEE"
      borderRadius: "4px"
      padding: "24px"
      shadow: "none"
    hover:
      shadow: "0 1px 0 #A8AEB8"
      transform: "none"
---

# SpaceX Starship / Falcon

> Stainless-steel industrial aerospace — runway white, tight geometric sans, and a single Raptor-flame orange accent that earns its saturation.

## Origin

SpaceX was founded in Hawthorne, California in 2002 with the explicit goal of reducing space transportation costs and enabling Mars colonization. The company's visual identity crystallized between 2015 and 2020 — the era of Falcon 9 booster landings, Crew Dragon missions, and the emergence of Starship at Boca Chica. Unlike traditional aerospace contractors with their corporate blue brochures, SpaceX's brand is defined by its engineering photography: stainless-steel hulls catching Texas sunrise, long-exposure launch trails, and ground-camera footage timestamped to the millisecond.

The design language borrows from two lineages — NASA's 1976 Graphics Standards Manual (the Danne & Blackburn worm era) for its typographic discipline, and German industrial signage (DIN 1451) for its geometric numerals. The result is a visual system that reads as both mission-critical documentation and cultural spectacle. Every element — from the three-meter FAA registration stencils on Starship's hull to the countdown clock on the webcast — serves an engineering function first and a brand function second.

## Overview

Composition cues:
- **Layout**: 12-column rigid grid with strong hairline rule separators between telemetry blocks
- **Content width**: Container (1024–1280px) with generous negative-space side margins evoking the narrow vertical silhouette of a landing booster
- **Framing**: Bordered — flat white panels with single hairline borders, no drop shadows
- **Grid intensity**: Strong — visible structure, engineering-drawing precision

## Colors

The palette is almost monochromatic by design. The page is stainless-steel white (#F4F5F7) — never cream, never beige — the exact tone of a brushed-aluminum rocket fairing. Text is deep space black (#0A0B0E), the color of FAA registration stencils. Only one hue earns full saturation: Raptor flame orange (#FF6B1A), reserved for countdown clocks, abort handles, and primary actions. Falcon kerosene blue (#1F3A6B) appears in mission-patch chevrons and secondary navigation. Warning red (#D7263D) is range-safety red — used once per page maximum. Everything else is aluminum cool grey (#A8AEB8) for rule lines and metadata.

**Role usage**:
- Page background → `colors.background.page` (#F4F5F7 stainless white)
- Card / panel surface → `colors.background.surface` (#FFFFFF)
- Primary text / stencil numerals → `colors.text.primary` (#0A0B0E)
- Primary action / countdown accent → `colors.primary.500` (#FF6B1A)
- Mission-patch chevron / secondary nav → `colors.secondary.500` (#1F3A6B)
- Range-safety / destructive action → `colors.accent.500` (#D7263D)
- Rule lines / metadata → `colors.neutral.400` (#A8AEB8)
- Muted text / timestamps → `colors.text.muted` (#A8AEB8)

## Typography

The type voice is industrial-geometric and mission-critical. D-DIN (descended from DIN 1451 highway signage) sets all headlines and countdown numerals — tight tracking, all-caps for mission designators like CRS-30 or IFT-4. Inter handles body text and telemetry data with its optical-size axis tuned for screen legibility. JetBrains Mono renders engine readouts, FAA registration stencils, and any fixed-width data. No decorative type, no serifs, no script faces.

**Text styles**:
- `display-xl` — D-DIN, 96px, weight 700, line-height 1.0, letter-spacing -0.04em, uppercase
- `display-lg` — D-DIN, 64px, weight 700, line-height 1.1, letter-spacing -0.02em, uppercase
- `heading-1` — D-DIN, 48px, weight 700, line-height 1.1, letter-spacing -0.02em
- `heading-2` — D-DIN, 32px, weight 600, line-height 1.25, letter-spacing 0
- `body-lg` — Inter, 18px, weight 400, line-height 1.625, letter-spacing 0
- `body-md` — Inter, 16px, weight 400, line-height 1.5, letter-spacing 0
- `caption` — Inter, 12px, weight 500, line-height 1.5, letter-spacing 0.05em, uppercase
- `mono-md` — JetBrains Mono, 14px, weight 500, line-height 1.5, letter-spacing 0

## Spacing & Layout

- Base unit: 8px — all spacing derives from this grid
- Scale: 2 / 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128 / 160px
- Container max-width: 1280px with 48px horizontal padding
- Section padding: 64–96px vertical between major content blocks
- Grid: 12 columns, 24px gap, hairline 1px #E8EAEE separators between blocks
- Vertical rhythm: all elements snap to 8px baseline grid

## Elevation & Depth

Materiality is flat and matte — like brushed stainless steel under hangar fluorescents. There are no gradients, no glass effects, no depth illusions. Elevation is communicated through hairline borders and spatial separation, not shadows. The single shadow token (`md: 0 1px 0 #A8AEB8`) is a bottom-edge hairline that reads as a machined panel edge, not a floating card.

- Surface style: flat white panels, no blur, no translucency
- Shadow ladder: nearly flat — xs/sm/md are all single-pixel bottom rules; lg/xl reserved for modals only
- Separation: 1px solid #E8EAEE hairline borders between adjacent panels
- No backdrop-filter, no frosted glass, no layered depth

## Shapes

- Button radius: 2px (industrial square edge)
- Card radius: 4px
- Input radius: 2px
- Badge / tag radius: 2px
- Avatar / mission patch: 9999px (full circle)
- No pill shapes, no large radii — everything reads as machined metal

## Motion

Motion is restrained and purposeful — like a launch sequence countdown. Transitions are fast and mechanical, never bouncy or playful. Elements appear with crisp opacity fades or minimal vertical shifts. Nothing wobbles, springs, or overshoots. The system respects `prefers-reduced-motion` by default.

- Level: restrained
- Default duration: 200ms for interactions, 350ms for layout shifts
- Easing: cubic-bezier(0.4, 0, 0.2, 1) — smooth deceleration, no bounce
- Hover patterns: opacity fade (0.7→1.0), subtle lift (translateY -1px), tint shift
- No spring physics, no elastic overshoot, no staggered cascades
- Page transitions: instant cut (like switching camera feeds on a webcast)

## Techniques

### Countdown Clock Display
Monumental 7-segment-style numerals for hero countdowns and mission timers, using JetBrains Mono at display scale with tabular figures.
```css
.countdown {
  font-family: 'JetBrains Mono', monospace;
  font-size: 6rem;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  letter-spacing: -0.02em;
  color: #0A0B0E;
  line-height: 1;
}
.countdown .separator {
  color: #A8AEB8;
  animation: blink 1s step-end infinite;
}
@keyframes blink {
  50% { opacity: 0; }
}
```

### Telemetry Hairline Grid
Engineering-drawing-style data blocks separated by 1px hairline rules with caption labels in uppercase tracking.
```css
.telemetry-block {
  border-top: 1px solid #E8EAEE;
  padding: 16px 0;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 24px;
}
.telemetry-block .label {
  font-family: 'Inter', sans-serif;
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  color: #A8AEB8;
  margin-bottom: 4px;
}
.telemetry-block .value {
  font-family: 'JetBrains Mono', monospace;
  font-size: 1.5rem;
  font-weight: 700;
  color: #0A0B0E;
}
```

### Raptor Flame Accent Bar
A single-use radial gradient accent for hero sections — the only gradient permitted in the system, referencing Raptor engine plume photography.
```css
.hero-accent {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 200px;
  height: 4px;
  background: radial-gradient(ellipse at center, #FF6B1A 0%, transparent 70%);
  opacity: 0.8;
}
```

## Iconography

Icons are linear and technical — thin strokes that read as engineering diagrams rather than friendly UI illustrations. They should feel like they belong on a mission control console or a launch vehicle schematic.

- Treatment: linear (outline only, no fills)
- Set: Lucide (clean geometric strokes, MIT licensed)
- Stroke width: 1.5px — precise and legible without feeling heavy

## Do's & Don'ts

### ✓ Do
- Use Raptor flame orange (#FF6B1A) exclusively for primary actions and countdown elements
- Set mission designators in all-caps D-DIN with wide letter-spacing (CRS-30, IFT-4)
- Maintain rigid 8px grid alignment on all elements
- Use 1px hairline rules to separate content blocks (engineering-drawing style)
- Reserve full-circle radius for mission patches and avatars only

### ✗ Don't
- Use cream or beige page backgrounds — stainless white only
- Apply decorative gradients or flame glow effects (one radial accent max)
- Use rounded friendly UI shapes (no pill buttons, no large radii)
- Include cartoon rocket illustrations
- Copy NASA worm logo directly (heritage reference only)
- Use crypto-bro chrome 3D renders
- Use stock business photography
- Default to centered Apple-keynote hero layouts

## Applications

This system is built for mission-critical interfaces: launch dashboards, aerospace engineering portfolios, space-industry product pages, and technical documentation sites. It excels anywhere data density meets narrative drama — countdown pages, telemetry displays, mission timelines, and hardware specification sheets. The industrial restraint makes it equally effective for developer tools, engineering SaaS products, and technical brand sites that need authority without corporate blandness.
