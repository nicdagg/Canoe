# Canoe project handoff (for Claude Code)

This file is for a Claude Code session picking up work on this repo. It sums up
what has been built in earlier Claude sessions (Oct to Dec 2026), why, and how to
keep going. Claude Code reads a `CLAUDE.md` at the repo root automatically.

Owner: Nic Daggett (GitHub `nicdagg`). Nic works on a Windows PC and an iPhone, is
fairly new to GitHub, and likes plain-language explanations over jargon.

## What this project is

1. **Canoe Hull Designer**, a single-page web app: shape a canoe hull with sliders,
   see lines/sections/3D, get hydrostatics and stability, score it for different
   kinds of water, search for a better shape, then plan the **foam plug and mold**
   and the **composite laminate** to build it.
   - Live (installable PWA, works offline): https://nicdagg.github.io/Canoe/
   - Served from `main` branch, repo root (`index.html`) via GitHub Pages.
2. **Python analysis kit** in `python-kit/`: the same physics in Python (numpy +
   matplotlib) for custom water profiles, asymmetric bow/stern searches, batch
   comparisons and written reports with plots.

## Nic's goals (why things are the way they are)

- **Hull modeling and optimization** for given criteria, water bodies or waves.
- **Small pack boats for Nic's two young kids (about 3 and 5)** as a kayak
  alternative. Designer length range is 6-20 ft. There is a `kids-pack-boat` water
  profile and preset (84 x 24 x 8 in, 12 lb hull, 45 lb payload). The other water
  profiles assume adult paddlers, so their scores are meaningless for kid boats.
  Treat anything safety-related for these boats conservatively.
- **Build it in the garage**: CNC-milled foam plug (Nic has no CNC router yet and
  plans to buy a ~4x4 ft hobby router) -> splash a fiberglass female mold -> vacuum
  bag + resin infusion. Molds must be vacuum-tight with a 3-4 in sealant-tape
  flange and room for ports. Tumblehome hulls need a split mold (keel line).
- **Molded-in gunwale**: L-shaped marine foam core in a carbon or Kevlar sleeve,
  bonded to the inside of the hull, outer lip lying on the mold flange, vac bag just
  outside. That is why the plug's flange is milled on the sheer line.
- **Composite layup + stiffeners** to estimate strength and weight before building.
- **Share with friends** on iPhone (Add to Home Screen) and Windows (Edge/Chrome
  install). Chose free GitHub Pages over an app store.

## Repo layout

| Path | What |
|---|---|
| `src/designer.html` | **The source of the designer.** One ~436 KB HTML file, all JS/CSS inline. Edit this. |
| `index.html` | Built from `src/designer.html` by `tools/build.py` (adds PWA tags, local file-save fallback, service worker). **Never edit by hand.** |
| `tools/build.py` | `python tools/build.py src/designer.html index.html`. Uses exact string replacements with `assert count == 1`, so if you change the parts of the source it patches, update build.py too. |
| `tools/sync_conditions.py` | Copies water profiles from `python-kit/conditions.json` into the page (the `CONDS` object). Run when conditions.json changes. |
| `tools/mkicon.py` | Makes the icons in `icons/`. |
| `manifest.webmanifest`, `sw.js`, `icons/` | PWA bits. `sw.js` is network-first with a named cache (`canoe-v2`); bump the name if caching ever looks stale. |
| `python-kit/` | Python analysis kit, own README with full details. `designs/*.json` are sample hulls, `conditions.json` holds the 8 water profiles. |
| `tests/` | See "Tests". `harness.js` pulls functions straight out of `src/designer.html` so tests check what the site runs. |

## Designer architecture (src/designer.html)

Everything lives in one `<script>`. Main pieces (search for these names):

- **Hull geometry**: sliders for length, beam, depth, mid offset, tumblehome, and per
  end (bow/stern) rocker, stem rise, sheer exponent, stem angle/radius, section
  exponent, plan exponent, end fineness, tumble length. Settings JSON matches the
  Python kit's `designs/*.json` format (`hull` + `hydro`). Views: Side/Top/Sections
  tabs, Lines plan (SVG + offsets CSV), 3D view (`build3D`).
- **`ENGINE()`**: JS port of the Python kit: hydrostatics, GZ stability, ITTC
  friction + finite-depth Michell wave drag (faded at low speed), squat (Tuck),
  windage, head-sea strip theory, tracking index, reach-to-water, scoring and a
  differential-evolution optimizer. Also `kelvin` (wake pattern) and `motionAt`
  (motion in waves at any heading) which exist only in the page. Runs in Web
  Workers for the optimizer. **Must stay in step with the Python kit** (agree
  within ~0.4%; `tests/compare_kit.py` checks).
- **Analyze panel** (`open-an`): tabs Scores / Wave pattern / Motion in waves;
  "Find a better shape" with Use this shape / Go back.
- **Mold panel** (`open-mold`, `moldPlan`, `buildMoldPanel`): keel-up plug on a
  table, trim allowance + draft angle to the flange, flange on the sheer (or flat
  above it), foam layers split into tiles sized to the CNC bed, staggered seams,
  dowel holes, coat allowance, split-mold options (auto / one piece / keel line /
  widest station / both) with joint flanges and dam boards. 3D view (`mvBuild`,
  `mvDraw`). "Save plug files" makes one zip (`zipOf`) with plug-whole.stl,
  tiles/*.stl (welded watertight), outlines.dxf, dams.dxf, mold-drawing.svg,
  tiles.csv, settings.json, README.txt, MILLING-GUIDE.txt. Zip because claude.ai
  downloads refuse .stl/.dxf. **No G-code yet**: Nic hasn't picked a router.
- **Laminate panel** (`open-lam`, functions `lam*`): layer-by-layer base stack +
  zones (bottom, keel strip, stems, user-added), foam-core gunwale with sleeve,
  ribs/stringers, fittings allowance. Material library (E/S glass, carbon, Kevlar,
  Innegra, basalt, hybrids; epoxy/vinyl ester; infusion/vac bag/hand fiber
  fractions; H45-H100, M80, PET, Soric cores) with typical datasheet values, not
  tested ones. Checks: CLT plate flex vs a 1% target (oil-canning), ply strain
  safety factor, whole-hull girder, plus a test scorecard (rock punch-through and
  dent, gunwale sideways pull, bottom dishing, scrape note). Core placement tool:
  draw Outline / Strip / Rib / Erase on the flattened hull shaded by curvature or
  "Trouble spots", mirrored about the keel; quick buttons Fix it for me / Add a
  football floor / Add ribs evenly. Mass estimate (default canoe ~27 lb), "Use as
  hull weight", layup CSV.
- **Saved designs**: on the website, browser `localStorage` only (per device). In the
  claude.ai artifact it used the artifact's own store. localStorage keys start with
  `canoe-hull-designer-` (mold, laminate, lamcore, water, etc.).
- **Ask Claude** (`open-ai`, website only): user's own Anthropic API key kept in
  their browser, model picker, a `try_shape` tool so Claude can test slider changes
  and offer a shape with Use / Go back. **Never tested with a real key.**

Load model used by both engines: hull CG at 45% depth; payload 85% crew / 15% gear
at 4 in; seated crew CG = depth - 3.5 + 8 in, kneeling 11 in.

## Workflows

Change the designer (from the repo root; on Windows use `python` if `python3`
isn't found):

```
python tools/sync_conditions.py            # only if python-kit/conditions.json changed
python tools/build.py src/designer.html index.html
node tests/run.js                          # engine, laminate and mold maths
python tests/compare_kit.py                # page and Python kit agree
node tests/smoke.js                        # clicks every panel in a real browser (~80 s, needs Playwright + Chromium)
node tests/ask.js                          # Ask Claude panel against a fake API (no key, no cost)
node tests/save_mold_zip.js <abs path to index.html> mold.zip     # downloads a mold zip
python tests/check_mold_files.py mold.zip   # tiles are closed solids, DXFs open (pip install trimesh ezdxf numpy)
```

Physics changes go in **both** `python-kit/canoe_analysis/*.py` and `ENGINE()` in
the page. Geometry changes go in both `geometry.py` and the page's hull code.

Python kit (from `python-kit/`, needs `pip install numpy matplotlib`):

```
python -m canoe_analysis analyze designs/kids-pack-boat.json -c kids-pack-boat
python -m canoe_analysis optimize designs/tripper.json -c big-lake-chop
python -m canoe_analysis matrix designs/*.json
```

Set `OMP_NUM_THREADS=1` before optimizing. Results go to `results/` (not committed).

Publishing: merge to `main` and GitHub Pages redeploys in a minute or two. Earlier
sessions worked on `claude/...` branches and opened PRs for Nic to merge (PR #1
core placement, PR #2 scoring/laminate/mold/tests/Ask Claude, both merged).

## Things outside this repo

- **claude.ai artifact "Canoe Hull Designer"**
  (https://claude.ai/artifact/Eip88NvrHtQkZBnRihfS32): the original home of the
  designer. It is **behind** the repo (Oct 24 version). The repo is now the source
  of truth. A CLI session can't update it.
- **Brainstorm doc "Garage female mold methods"**
  (https://claude.ai/artifact/PR7L3Qo5c4C33ZRjZkwQd8): mold method comparison.
  Recommendation was a 4x4 hobby CNC router, milled foam plug + splash fiberglass
  mold; direct-milled female foam for one-off kid boats.
- **Nic's older Python project on the PC** (`config/default.json`,
  `hull/geometry.py`): the designer's settings export was originally made to match
  it. Never uploaded; the `python-kit/` here replaced it for analysis.
- The claude.ai project's shared files hold old copies plus sample analysis
  results (reports and plots under `canoe-hull-analysis/results/`). Nothing there
  is needed to work on the repo.

## Open items / ideas not done yet

- G-code / CNC toolpaths for the plug tiles once Nic picks a router (zip already has
  STL tiles + MILLING-GUIDE.txt).
- Test Ask Claude with a real API key.
- Republish the claude.ai artifact from `src/designer.html` if Nic still wants it.
- Saved designs don't sync between devices (localStorage only); laminate settings
  aren't stored with saved designs.
- Laminate numbers are estimates from typical datasheet properties. For the kids'
  boats, keep recommending margin and real-world testing (float test, flex test)
  before use.
- Physics limits to keep in mind: thin-ship wave drag is good for ranking, rough in
  absolute pounds; wave response is linear and ignores roll; stability is static.
