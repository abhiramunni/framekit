# FrameKit — Hang pictures straight, first time

FrameKit is a free gallery-wall studio that runs entirely in your browser.
It draws your wall to scale, tells you exactly where each nail goes, checks
whether a photo will print sharp, prices a frame and mat, and walks you
through hanging — before you drill a single hole.

No account, no uploads, no backend. Open `index.html` (or the GitHub Pages
site) and start planning.

## Features

### 1. Wall planner (the gallery studio)

- A sticky, scaled **wall canvas**: your real wall shrunk to fit the screen,
  with a floor line, a sofa silhouette and a dashed eye-level centre line.
  Frames, gaps and margins are all in true proportion.
- Wall width/height, centre height (default **145 cm**, the 57-inch gallery
  rule) and a **4–10 cm gap slider** (default 6 cm).
- Three arrangement styles:
  - **Row** — one line, centres aligned.
  - **Grid** — neat rows (`ceil(sqrt(n))` columns), each row centred.
  - **Salon** — two staggered rows, the bottom row offset by half a gap,
    with a correct bounding box.
- Preset frame sizes: 21×30, 30×40, 40×50, 50×70, 60×90 and 30×30 square.
  Tap any frame on the wall to select it, then **rotate** (portrait ↔
  landscape), **remove**, or **clear** the wall.
- Live stats: frame count, arrangement width × height, wall coverage %,
  left margin, and a fit verdict — *fits nicely*, *too wide* (arrangement
  over 90% of wall width) or *does not fit*.
- A **nail list**: for every frame, the nail position measured across from
  the left wall edge and up from the floor, assuming the hanger rests 4 cm
  below the frame's top edge. The arrangement is centred horizontally with
  its middle at the centre height.

### 2. Print checker

- Enter photo pixels (default 4032×3024, a typical phone photo) and a print
  size (10×15, 13×18, 21×30, 30×40 or 50×70 cm).
- Effective DPI = `min(pxW / (wCm/2.54), pxH / (hCm/2.54))`, with plain
  verdict bands: ≥300 gallery sharp, ≥200 sharp, ≥150 good from a step
  back, ≥100 a bit soft, below that too small.
- Maximum print size at 300 DPI and 150 DPI, plus a cropping note comparing
  photo and print aspect ratios.

### 3. Frame & mat cost

- Art size, mat width, frame width and quantity, with editable rupee rates
  (frame ₹450/m, glass ₹900/m², mat board ₹600/m², backing ₹300/m²).
- Shows outer frame size, glass size, moulding length and a per-item
  breakdown, per frame and for the quantity.

### 4. Hang it right

- Frame height, desired centre, hanger inset and sofa-back height give the
  exact nail height, top and bottom edge heights, and the gap above the
  sofa with a verdict (ideal 20–25 cm).
- A persistent six-step hanging checklist with progress.

### 5. Saved walls & plan summary

- Save the current wall (frames, style, gap, wall dimensions) under a name,
  load or delete it later. One clearly labelled sample is seeded and can be
  removed with **Remove samples**; **Erase all my data** is two-tap.
- **Copy plan summary** puts sizes, margins and every nail position on the
  clipboard, with a visible text fallback when the clipboard is unavailable.

### 6. Guides

Six plain-language accordions: the 57-inch rule, spacing, mat sizes, glass
vs acrylic, renting/no-drill hooks, and cleaning.

Plus: a full-screen cinematic intro (frames assemble, tap to skip, quick on
return visits, respects `prefers-reduced-motion`), a 3-tip onboarding coach,
warm editorial design (ivory paper, espresso ink, bronze/amber/terracotta,
Fraunces + Inter), Ken Burns hero photography and inline SVG icons only.

## Hand-checked examples

These defaults are verified by the QA suite (`node qa-test.js`, 102
assertions):

- **Row layout:** frames 50×70, 40×50, 30×40, 30×40, 21×30 with 6 cm gaps on
  a 300×270 cm wall → arrangement **195 × 70 cm**
  (50+40+30+30+21+4×6 = 195), coverage
  (3500+2000+1200+1200+630) / 81000 = **10.5%**, left margin
  (300−195)/2 = **52.5 cm**. First nail: across **77.5 cm**, up **176 cm**.
- **Grid / Salon:** the same five frames → **132 × 116 cm** bounding box.
- **Print:** 4032×3024 px at 30×40 cm → min(4032/11.81, 3024/15.75) =
  **192 DPI** ("good from a step back"); max print **34.1 × 25.6 cm** at
  300 DPI and **68.3 × 51.2 cm** at 150 DPI; about **43.8%** cropped to fill
  the portrait shape.
- **Frame cost:** 30×40 art, 5 cm mat, 2 cm frame → outer **44 × 54 cm**,
  glass **40 × 50 cm**, moulding **1.96 m**. At the default rates: frame
  ₹882 + glass ₹180 + mat ₹120 + backing ₹60 = **₹1,242 per frame**.
- **Hang:** 70 cm frame, centre 145 cm, inset 4 cm, sofa back 85 cm → nail
  at **176 cm**, top edge 180 cm, bottom edge 110 cm, sofa gap **25 cm**
  (ideal).

## Data & privacy

Everything is stored only in your browser's `localStorage` under the single
key **`framekit_v1`** (wall plan, calculator inputs, checklist, saved walls,
intro/coach state). Nothing is uploaded or tracked. Clearing site data — or
the in-app two-tap **Erase all my data** — removes it.

## Disclaimer

Measure twice, drill once. FrameKit is a planning aid: confirm outer frame
dimensions and final prices with your framer (rates here are indicative
starting points, materials only), measure your actual hanger inset, and
choose fixings for your wall material and frame weight. Prices in ₹ are
editable precisely because they vary by shop and city.

## Development

- Single self-contained `index.html` (plus two `.webp` photos and a
  `favicon.svg`). No build step — open the file or serve the folder.
- QA: `node qa-test.js` runs a headless jsdom suite (102 assertions)
  covering layout maths, DPI bands, costs, nail positions, saved walls,
  coach, checklist, guides and erase, and fails on any uncaught error.
- See `CONTRIBUTING.md` and `CHANGELOG.md`.

## License

MIT — see `LICENSE`.
