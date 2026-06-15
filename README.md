# Grid Typesetting Systems

A Claude skill for building **editorial / magazine / report pages on a real Swiss grid** — the
[International Typographic Style](https://en.wikipedia.org/wiki/International_Typographic_Style) of
Josef Müller-Brockmann — instead of a grid that's just decoration slapped on top.

> 中文一句话：用真正的「瑞士网格」给网页排版——12 栏 + 8px 基线锁死、左对齐、限定黑白红配色，
> 每个元素都咬在列线上，还自带网格叠层开关、光学对齐和一套能量出「0px 对齐」的校验脚本。

Most "grid" attempts get the *look* but not the *system*: the overlay drifts off the content, the
headline's box is on the grid but its **ink** isn't, and nobody ever measures it. This skill encodes
both the discipline **and** the front-end engineering to make the grid genuinely load-bearing, visible,
and verifiable.

## What's in the box

| File | What it does |
|------|--------------|
| `SKILL.md` | The skill itself — the discipline, the engineering rules, the workflow, the creed. |
| `grid_tokens.py` | Deterministic scaffold generator. Emits the `:root` tokens, `.grid`/`.band` (subgrid) scaffold, `.guides` overlay CSS, the toggle JS, and the runtime optical-alignment JS — all wired to one source of truth. `--scaffold` emits a full minimal HTML page. No network/credentials. |
| `verify_grid.js` | Puppeteer harness that proves the grid: column adherence, overlay match, baseline rhythm, and optical-ink alignment — at multiple widths. A clean run prints `GRID VERIFY: PASS`. |

The headline ideas:

- **One source of truth** — every grid parameter lives in `:root` CSS variables; content and the grid overlay read the *same* variables, so they can't drift.
- **Subgrid bands** — every element is placed by column *line*, not eyeballed spans.
- **8px baseline lock** — leading and spacing are whole multiples of the baseline, so facing columns line up.
- **Optical alignment** — runtime JS shifts display type so its *ink* (not its bounding box) lands on the line. Box-on-grid ≠ ink-on-grid.
- **Toggle the grid on** (`G` key) and **measure it** (`verify_grid.js`) — a grid you can't toggle and measure is a mood board, not a system.

## Install

Drop the folder into your Claude skills directory:

```bash
git clone https://github.com/voltwake/grid-typesetting-systems.git \
  ~/.claude/skills/grid-typesetting-systems
```

Then in a Claude Code / Claude session just ask it to *"use the grid-typesetting-systems skill"* and
describe the page you want.

## Quick start

```bash
# generate a full grid scaffold page to start from
python3 grid_tokens.py --scaffold --cols 12 --baseline 8 --accent "#e4002b" > page.html

# build your spreads inside it, then prove the grid (needs puppeteer-core):
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
PUP="$(npm root -g)/puppeteer-core" \
node verify_grid.js page.html --widths=1440,1180,900
```

## Platform notes

The original skill was written for the **HyperAgent** platform, so a few steps in `SKILL.md` reference
HyperAgent-specific tools — `SearchImages` (find real photos), `PublishFilePublicly` /
`PublishWebpage` (host images at `pub.hyperagent.com`). On other platforms, swap those for your own
image search / hosting; everything about the grid itself (the scaffold, the overlay, the baseline lock,
the optical alignment, the verifier) is platform-agnostic and works anywhere you can run Chrome + Node.

## Source & credits

This skill is **not original work** — it is repackaged for easy install from:

> **[alexmcdonnell-airtable/hyperagent-public-skills](https://github.com/alexmcdonnell-airtable/hyperagent-public-skills)**
> — *"Free skills from the Hyperagent team."*
> Original file: [`skill-muller-brockmann-grid-systems.json`](https://github.com/alexmcdonnell-airtable/hyperagent-public-skills/blob/main/skill-muller-brockmann-grid-systems.json)

All credit for the design thinking and the engineering goes to the Hyperagent team. This repo only
extracts that skill's `SKILL.md` + bundled scripts (`grid_tokens.py`, `verify_grid.js`) into a
ready-to-clone skill folder and renames it to a friendlier `grid-typesetting-systems`.

**Licensing:** the upstream repo declares **no license**. Treat the contents as the Hyperagent team's
work, made publicly available by them as "free skills." If you reuse it, keep this attribution and
check with the original authors for anything beyond personal/evaluation use.

---

*The grid system is an aid, not a guarantee.* — Josef Müller-Brockmann, *Grid Systems in Graphic Design* (1981)
