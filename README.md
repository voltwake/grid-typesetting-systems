# Grid Typesetting Systems

A Claude skill for laying out **editorial / magazine / report pages on a real Swiss grid** — the
[International Typographic Style](https://en.wikipedia.org/wiki/International_Typographic_Style) of
Josef Müller-Brockmann — instead of a grid that's just decoration slapped on top.

It is built in two layers:

- **🦴 Skeleton (this skill)** — the *structure*: a 12-column grid + 8px baseline, flush-left, every element snapped to a column line, with a toggleable grid overlay, runtime optical alignment, and a verifier that proves 0px adherence.
- **🎨 Skin (a style spec)** — the *look*: palette + fonts. The skill defines **no colors or fonts** of its own; you apply a skin on top. **4 ready-made skins ship in [`styles/`](styles).**

> 中文一句话：真正的「瑞士网格」骨架 + 可换的风格皮肤。骨架管结构（12 栏 + 8px 基线、左对齐、元素全咬列线、网格叠层开关、光学对齐、逐像素校验）；配色与字体由 `styles/` 里的皮肤提供，换皮不换骨。

Most "grid" attempts get the *look* but not the *system*: the overlay drifts off the content, the
headline's box is on the grid but its **ink** isn't, and nobody ever measures it. This skill encodes
the discipline **and** the front-end engineering to make the grid genuinely load-bearing, visible,
and verifiable.

## What's in the box

| File | What it does |
|------|--------------|
| `SKILL.md` | The skill — **structure only**: the discipline, the engineering rules, the workflow, the creed. No palette/fonts. |
| `grid_tokens.py` | Deterministic scaffold generator. Emits the `:root` tokens, `.grid`/`.band` (subgrid) scaffold, `.guides` overlay CSS, the toggle JS, and the runtime optical-alignment JS — all wired to one source of truth. `--scaffold` emits a full minimal HTML page. No network/credentials. |
| `verify_grid.js` | Puppeteer harness that proves the grid: column adherence, overlay match, baseline rhythm, optical-ink alignment — at multiple widths. A clean run prints `GRID VERIFY: PASS`. |
| `styles/` | **4 ready-made skins** (design specs: palette + fonts + signature techniques) you apply on top of the grid. |

The headline ideas:

- **One source of truth** — every grid parameter lives in `:root` CSS variables; content and the grid overlay read the *same* variables, so they can't drift.
- **Subgrid bands** — every element is placed by column *line*, not eyeballed spans.
- **8px baseline lock** — leading and spacing are whole multiples of the baseline, so facing columns line up.
- **Optical alignment** — runtime JS shifts display type so its *ink* (not its bounding box) lands on the line. Box-on-grid ≠ ink-on-grid.
- **Toggle the grid on** (`G` key) and **measure it** (`verify_grid.js`) — a grid you can't toggle and measure is a mood board, not a system.

## Skeleton × Skin

The skill is the **skeleton**; a skin is **palette + fonts** layered on top. Swap the skin → swap the
whole vibe, and the structure never moves. The bundled skins in [`styles/`](styles):

| Skin | Style | Vibe |
|------|-------|------|
| [`styles/czech-devetsil.md`](styles/czech-devetsil.md) | Czech Devětsil avant-garde | scarlet × ink × mustard, hard-edge constructivism |
| [`styles/paul-rand-ibm.md`](styles/paul-rand-ibm.md) | Paul Rand / IBM | IBM blue + primary blocks, Bodoni + IBM Plex |
| [`styles/animal-crossing.md`](styles/animal-crossing.md) | Animal Crossing — New Horizons | pastel mint × cream, marshmallow-rounded |
| [`styles/spacex-starship.md`](styles/spacex-starship.md) | SpaceX Starship / Falcon | stainless white + one Raptor-orange, DIN / Inter |

To apply a skin, map its `colors.*` and `typography.families` onto the grid scaffold's CSS variables.
**Want more?** Pull any of the hundreds of styles at [designbycurio](https://designbycurio.com) and
apply it the same way.

## Install

```bash
git clone https://github.com/voltwake/grid-typesetting-systems.git \
  ~/.claude/skills/grid-typesetting-systems
```

Then in a Claude Code / Claude session: *"use the grid-typesetting-systems skill"*, describe the page,
and name a skin from `styles/` (or one of your own).

## Quick start

```bash
# 1) generate a full grid scaffold to start from
python3 grid_tokens.py --scaffold --cols 12 --baseline 8 > page.html

# 2) apply a skin: map styles/<name>.md colors + fonts onto page.html's :root vars
#    (structure stays; only palette/fonts change)

# 3) prove the grid (needs puppeteer-core):
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
PUP="$(npm root -g)/puppeteer-core" \
node verify_grid.js page.html --widths=1440,1180,900
```

The `--accent` flag is just a placeholder color the skin overrides — the skill itself is colour-neutral.

## Source & credits

The grid **skeleton** (`SKILL.md` + the two scripts) is **not original work** — it is repackaged for
easy install from:

> **[alexmcdonnell-airtable/hyperagent-public-skills](https://github.com/alexmcdonnell-airtable/hyperagent-public-skills)**
> — *"Free skills from the Hyperagent team."*
> Original file: [`skill-muller-brockmann-grid-systems.json`](https://github.com/alexmcdonnell-airtable/hyperagent-public-skills/blob/main/skill-muller-brockmann-grid-systems.json)

All credit for the design thinking and the engineering goes to the Hyperagent team. This repo extracts
that skill into a ready-to-clone folder, **strips the baked-in palette/type so any skin can ride on the
structure**, and bundles 4 skins (design specs from [designbycurio](https://designbycurio.com)) in `styles/`.

**Licensing:** the upstream skill repo declares **no license** — treat its contents as the Hyperagent
team's work, made public by them as "free skills"; keep this attribution and check with the original
authors for anything beyond personal/evaluation use. The bundled style specs are © their respective
sources via designbycurio.

---

*The grid system is an aid, not a guarantee.* — Josef Müller-Brockmann, *Grid Systems in Graphic Design* (1981)
