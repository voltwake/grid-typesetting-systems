---
name: grid-typesetting-systems
description: "Build editorial/magazine/report webpages on a GENUINE Müller-Brockmann MODULAR GRID (International Typographic Style) — the load-bearing STRUCTURE only, not a visual theme. Encodes the grid discipline (columns + modules + 8px baseline, flush-left ragged-right, scale-based hierarchy, big-numeral data) AND the front-end engineering that makes the grid real, visible and verified: one CSS-variable source of truth, an interactive grid-toggle overlay living in the SAME content box as the content, subgrid \"bands\" so every element snaps to a column line, an 8px baseline lock, and runtime OPTICAL ALIGNMENT that puts display type's ink (not its box) on the line. COLORS AND FONTS ARE NOT DEFINED HERE — they come from a separately-applied style \"skin\". Ships a scaffold generator and a Puppeteer verification harness that proves 0px adherence."
---

# Müller-Brockmann Grid Systems — the structure (skin sold separately)

> **Install:** clone this repo into `~/.claude/skills/grid-typesetting-systems/` (see README). `grid_tokens.py` and `verify_grid.js` run as-is.
> **This skill defines STRUCTURE only** — colors & fonts come from a separately-applied "skin"; 4 ready-made skins ship in `styles/` (see «皮肤层 / Skin layer» at the end).

Josef Müller-Brockmann (1914–1996), Zurich; *Grid Systems in Graphic Design* (1981) is the corpus. The grid is treated as an ethic, not decoration: **"The grid system is an aid, not a guarantee. It permits a number of possible uses and each designer can look for a solution appropriate to his personal style. But one must learn how to use the grid; it is an art that requires practice."**

This skill encodes that discipline AND — the part most attempts get wrong — the front-end engineering to make the grid genuinely load-bearing on the web, plus a harness that PROVES it. **It defines STRUCTURE only: the column grid, the baseline, alignment, and the engineering to verify them. It does NOT define palette or typefaces — those are a "skin" applied on top (see «皮肤层» at the end).**

> Two real review notes this skill exists to prevent:
> 1. *"the grid is just slapped on top and misaligned"* → the overlay wasn't in the same content box as the content (see §2.2).
> 2. *"the H in the headline is off the grid"* → the headline's BOX was on the grid but its INK wasn't; large glyphs carry a side-bearing (see §2.6). **Box-on-grid ≠ ink-on-grid.**

---

## PART 1 — THE DISCIPLINE (decide before drawing)
- **Objective order.** The grid brings "constructive thought," legibility, and "objective and functional" design. Restraint is the point; the system, not the ego, organizes the page.
- **Modular grid.** Divide the type area into a field of **modules** — columns AND rows — separated by consistent **gutters**, inside defined **margins**. Text and images occupy whole modules. For the web, a **12-column grid + 8px baseline** is a robust default; a **6×6 or 4×8 modular field grid** when you want visible rows too.
- **Baseline grid.** Vertical rhythm is sacred: **leading = a whole multiple of the baseline unit**, and every element snaps to it. This is what makes facing columns and images line up across the page.
- **Layout & hierarchy (typeface-agnostic).** **Flush-left, ragged-right.** Few sizes, **large jumps in scale** for hierarchy; objective, not expressive. **Big numerals / data set large** is a signature move. *(The typeface itself is chosen by the skin, not here.)*
- **White space + asymmetry.** Generous margins; asymmetric compositions held in tension by the grid.
- **Palette & type → not here.** Color and font choices belong to the applied skin (see «皮肤层»). Keep this layer purely structural so any skin can ride on the same skeleton.

---

## PART 2 — MAKE THE GRID REAL ON THE WEB (the load-bearing engineering)
`grid_tokens.py` emits this whole scaffold correctly; the rules below are why it's built the way it is.

### 2.1 One source of truth
Put every grid parameter in `:root` CSS variables — `--cols, --gutter, --margin, --bl (baseline), --lh (leading=3×bl), --maxw`. **Content and the overlay both read these same variables.** Never hand-author the overlay separately or it will drift.

### 2.2 The overlay MUST live in the SAME content box as the content  ← #1 bug
Failure mode: content sits in a centered `max-width` container while the overlay is a **full-width sibling** of the section. On any viewport wider than `--maxw`, the centered content and the full-width overlay no longer share column positions → "slapped on top / misaligned."
**Fix:** put `.guides` *inside* the same `.wrap`, and draw the column guides with `left/right = var(--margin)` and the **same** `repeat(var(--cols),1fr)` + `column-gap:var(--gutter)`. Then the overlay columns **are** the content columns at every width. Add left/right margin lines at `var(--margin)`.

### 2.3 Place every element by column LINE via subgrid bands
Don't eyeball spans. Each horizontal **band** spans all columns and re-exposes them:
```css
.band{grid-column:1 / -1; display:grid; grid-template-columns:subgrid; column-gap:var(--gutter); align-items:start;}
@supports not (grid-template-columns:subgrid){ .band{grid-template-columns:repeat(var(--cols),1fr);} }
```
Children place with `grid-column: <startline> / <endline>` (e.g. `1 / 6`, `6 / 13`). Every headline, paragraph, photo, caption now snaps to identical lines.

### 2.4 Lock vertical rhythm to the baseline
- Leading = `--lh` (e.g. 24px = 3×8). **Every line-height a multiple of the baseline, in px (not unitless) for display type** — unitless line-heights on large type push the box off the grid.
- Every margin/padding a multiple of the baseline. Spread top/bottom padding a multiple too, so content starts on a line.
- **Media heights = multiples of the leading** (e.g. 240/360/432/480px) so a photo's top AND bottom both land on lines.
- Hairline rules sit inside a baseline-height band, not free-floating.

### 2.5 The toggle (sizzle within the sizzle)
A control (button **+ `G` key**) toggles `body.grid-on`; overlay fades 0→1. Overlay draws: translucent **numbered column fields**, the **baseline** (major line every `--lh`, faint minor every `--bl`), and **margin lines**. Showing the real grid the page is built on IS the demo.

### 2.6 OPTICAL ALIGNMENT — display ink, not its box  ← the subtle bug
A 180px headline whose layout box is exactly on line 1 still looks misaligned against body text, because the letterform's **ink** is inset by its **left side-bearing**. Cure at runtime:
```js
// after document.fonts.ready and on resize:
var cvs=document.createElement('canvas'),ctx=cvs.getContext('2d');
document.querySelectorAll('.masthead,.numeral,.shead h2,.h2b').forEach(function(el){
  el.style.marginLeft='0px';
  var cs=getComputedStyle(el),ch=(el.textContent||'').trim()[0]; if(!ch) return;
  if(cs.textTransform==='uppercase') ch=ch.toUpperCase();
  ctx.font=cs.fontStyle+' '+cs.fontWeight+' '+cs.fontSize+' '+cs.fontFamily; ctx.textAlign='left';
  var abl=ctx.measureText(ch).actualBoundingBoxLeft;     // +ve = ink overhangs left of box
  if(isFinite(abl)) el.style.marginLeft=abl.toFixed(2)+'px'; // shift box so INK lands on the line
});
```
Apply to the masthead, big numerals, and section headlines. It scales with fluid type (re-runs on resize) and uses the **actually-loaded** font, so it's correct in the user's browser.
**CRITICAL caveat:** side-bearing is **font-specific**. Headless/sandbox Chrome often lacks the webfont, so canvas falls back to a different face and measures the wrong nudge. To verify optics offline you must **embed the real webfont** (the one your skin specifies) via `@font-face` (local TTF). In production the runtime JS measures the loaded font and is correct.

---

## PART 3 — VERIFY (don't trust, measure)  → `verify_grid.js`
Render with headless Chrome (Puppeteer) and assert, at **several widths including > and < `--maxw`** (e.g. 1440 / 1180 / 900):
1. **Column adherence** — every placed `.band > *` left snaps to a column START and right to a column END (~0px). **Exclude the optically-aligned display elements** from this box check (their box is intentionally side-bearing-offset). Build BOTH the column-start set and the column-end set.
2. **Overlay match** — each `.guides .col` rect equals the computed column rect (~0px).
3. **Baseline** — text tops modulo the baseline ≈ 0 (tolerance ≈ half a baseline).
4. **Optical ink** — each display element's ink-left equals **its own** column line (nearest column-start to its box), not always line 1.

Sandbox Chrome flags that work: `--headless=new --no-sandbox --disable-gpu --disable-dbus --use-gl=angle --use-angle=swiftshader`. A clean run: `col=0px overlay=0px baseline≤4px ink=0px` → `GRID VERIFY: PASS`.

---

## PART 4 — STRUCTURAL CRAFT (so it looks excellent, not just aligned)
- **Hierarchy** through **scale + weight + white space** — let the *skin's* palette carry color, not the structure. Treat key data as **large numerals**. Use kicker labels and per-spread folios as structural markers.
- **Media heights = multiples of the leading** so a photo's top and bottom both land on lines.
- **Real imagery.** Host each image at a stable, publicly-reachable URL and embed that absolute URL — if previewed in a sandboxed iframe, relative/auth-scoped paths can't load (broken-image trap). Prefer absolute public URLs, or inline data URIs / local files for offline render.
- **Rasterizing caveat.** Whatever display font your skin specifies, if you ever rasterize (cairosvg / headless screenshots / image-gen reference), **embed that exact font** (local TTF / `@font-face`) before trusting it — a missing font silently falls back and the optics break (wrong font in → wrong result out).
- **Spread model:** full-width sections, each its own per-spread `.grid` + `.guides`, consistent margins/folios.

---

## PART 5 — WORKFLOW
1. Pick the subject; gather imagery.
2. Generate the scaffold: `python3 grid_tokens.py --scaffold` (`--cols/--baseline/--gutter/--margin/--maxw`; it warns if gutter/margin aren't baseline multiples).
3. Build spreads as **subgrid bands**; place everything by **column line**; lock spacing/line-heights/media heights to the **baseline**.
4. The overlay + toggle + optical-alignment JS are already in the scaffold; point the optical selector list at your display elements.
5. **Apply a skin** — pull palette + fonts from one of the bundled style specs (see «皮肤层») and set them; the grid skeleton does not change.
6. **Verify:** `CHROME=… PUP=… node verify_grid.js <file-or-url> --widths=1440,1180,900`. Eyeball a top-left zoom crop. Fix, repeat.

## SCRIPTS
- **`grid_tokens.py`** — deterministic **structure** scaffold generator. Emits the `:root` tokens, `.grid`/`.band` (subgrid) scaffold, `.guides` overlay CSS, toggle JS, and optical-alignment JS — all wired to one source of truth. `--scaffold` emits a full minimal HTML page. The `--accent` flag is only a placeholder color a skin overrides. No network/credentials.
- **`verify_grid.js`** — Puppeteer harness implementing the four checks above (both-edges column math, optical-exclusion, per-element ink targeting) at multiple widths. Env: `CHROME` (chrome binary), `PUP` (puppeteer-core module path).

---

## 皮肤层 — 配色与字体（本 skill 之外）

本 skill 只管**结构**；**配色与字体来自「皮肤」**——一份独立的风格规范（design spec：色板 + 字体 + 形状 + 标志性手法）。先把网格骨架搭好，再套一个皮肤即可换装，**结构一字不动**。

**仓库 `styles/` 目录已附 4 个现成皮肤**（取自 [designbycurio](https://designbycurio.com) 风格库）：

| 文件 | 风格 | 气质 |
|---|---|---|
| `styles/czech-devetsil.md` | 捷克 Devětsil 前卫构成 | 猩红 × 墨黑 × 芥末黄，硬边构成主义（**封面用**） |
| `styles/paul-rand-ibm.md` | Paul Rand / IBM 企业现代主义 | IBM 蓝 + 三原色块，Bodoni + IBM Plex |
| `styles/animal-crossing.md` | 动森 New Horizons | 薄荷绿 × 奶油，圆角治愈系 |
| `styles/spacex-starship.md` | SpaceX Starship | 不锈钢白 + 猛禽橙一道，DIN / Inter |

**用法**：把某个 `styles/*.md` 的色板（`colors.*`）和字体（`typography.families`）映射成网格骨架里的 CSS 变量，套上去即可。同一套骨架，换不同皮肤 → 风格迥异、却都严格对齐。

**想要更多风格（可选）**：到 **Curio（designbycurio）** 风格库挑选——有数百种风格，拉取任意一个的 design spec，按同样方式套到这套网格骨架上。

## CREED
A grid you can't toggle on and measure is a mood board, not a system. Build it from one source of truth, prove it at 0px, align the **ink** — and let the **skin** bring the color.
