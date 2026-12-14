# Layout Archetypes & Spatial Grid (16:9)

## Base Spatial Grid

- **Canvas:** 16:9 (`960 × 540 pt` in Google Slides / PowerPoint; scale
  proportionally for `1920 × 1080 px` or `1280 × 720 px` at `2×` / `1.333×`).
- **Outer safe margins:** `64 pt` left and right (`832 pt` live width), `48–56 pt`
  top/bottom breathing room.
- **Modular base unit:** `8 pt` (all gutters, vertical gaps, rule offsets, and
  element heights snap to multiples of `8 pt`, or `4 pt` for tight tables).
- **12-column Swiss grid:** `832 pt` live width = 12 columns × `56 pt` + 11
  gutters × `14.5 pt` (approx. `16 pt` gutters for 2-, 3-, and 4-column splits).

---

## Six Content-Driven Layout Archetypes

Choose the archetype that fits the **logical structure of the slide’s argument**
— never repeat the same archetype three slides in a row.

### 1. Asymmetric 1/3 – 2/3 Swiss Split
**Use for:** One big framing thesis paired with 3–4 structured evidence items,
mechanisms, or anatomy steps.

- **Canvas:** Light (`#FFFFFF`).
- **Left zone (4 cols · `x = 64..332 pt`):** Quiet monospace folio at top, large
  `30–34 pt` Display headline, deliberate vertical whitespace, optional bold
  bottom takeaway pinned near `y = 440 pt`.
- **Right zone (8 cols · `x = 376..896 pt`):** 3–4 stacked horizontal rows
  separated solely by `1 pt` hairline rules (`#D1D5DB`). Each row starts with a
  monospace index (`01`, `02`, `03`) or short bold lead-in on the left and clean
  body copy on the right. Zero boxes.

### 2. Full-Bleed 50/50 Vertical Split
**Use for:** Sharp binary contrasts (*What it solves / What it can’t*, *Before /
After*, *Monolith / Composable*, *Option A / Option B*).

- **Split line:** Edge-to-edge vertical divide at `x = 480 pt` (no outer margin
  gap on the dark panel — it bleeds cleanly to top, bottom, and edge).
- **One half:** Stark `#FFFFFF` (or Subtle Mist `#EEF1F6`) with dark ink text.
- **Other half:** Solid Dark Ink (`#0D1C33`) with crisp white text and on-dark
  accent (`#F0A854`) highlights.
- **Zero floating boxes** inside either half — use thin subtle dividers (`20%`
  white opacity on dark, `#D1D5DB` on light) and generous padding (`48–64 pt`).

### 3. Flush 1 pt Hairline Grid
**Use for:** Hero metric strips (3–4 big numbers), capability pillars,
architectural principles, or concise 2×2 / 3-column comparisons.

- **Canvas:** Light (`#FFFFFF`).
- **Structure:** Direct typography anchored under a `2 pt` top accent/ink stroke
  per column and separated by `1 pt` vertical or horizontal hairline rules.
- **Hero metric variant:** Monumental `44–56 pt` Display numerals (`≈63%`,
  `15%`, `€264bn`) sitting directly above a short 1–2 line explanation, separated
  by vertical hairlines — no enclosing cards.

### 4. Geometric Timeline Spine
**Use for:** Chronologies, incident timelines, regulatory/legal evolutions, or
multi-phase roadmaps (3–6 milestones).

- **Canvas:** Light (`#FFFFFF`).
- **Spine:** Crisp `1.5 pt` horizontal Dark Ink axis across the live width
  (`x = 64..896 pt`, centered around `y = 260–280 pt`).
- **Nodes:** Sharp `8 × 8 pt` solid square nodes in the on-light Signal Accent
  (never squishy drop-shadow circles).
- **Labels:** Monospace date/year directly above the node; crisp bold event
  title + 1–2 line consequence cleanly aligned below the node. Optional dark
  anchor callout bar at the bottom for the overarching takeaway.

### 5. Zero-Gutter Progressive Tonal Escalation
**Use for:** 3-step progressions where each column represents increasing depth,
isolation, maturity, or commitment (e.g., *Public → Private → Dedicated*,
*Crawl → Walk → Run*).

- **Structure:** Three equal flush columns (`w ≈ 277 pt` each across `832 pt`
  with **zero** gutter between them) stepping monotonically in tonal weight:
  1. **Step 1:** `#FFFFFF` (thin `1 pt` `#D1D5DB` outer border) + dark text
  2. **Step 2:** Subtle Mist (`#EEF1F6`) + dark text
  3. **Step 3:** Dark Ink (`#0D1C33`) + crisp white text + on-dark Signal Accent
- The tonal progression itself visually encodes the argument before a single
  word is read.

### 6. High-Contrast Data + Dark Anchor Callout
**Use for:** Bar charts, scorecards, cost breakdowns, or heatmaps that need an
unmistakable executive takeaway.

- **Left 65% (`x = 64..592 pt`):** Clean chart or matrix on stark `#FFFFFF` with
  direct data labels on every bar/point (skip chart junk, gridlines, and legends
  when direct labels work). Align row icons/flags cleanly on a single vertical
  axis.
- **Right 35% (`x = 620..896 pt`):** Solid Dark Ink (`#0D1C33`) callout panel
  with on-dark Signal Accent (`#F0A854`) kicker/figure and 2–3 crisp sentences
  explaining *what the data actually means* (not repeating numbers already shown).

---

## Essential Special Slides

### Cover Slide (50/50 Horizontal Split — Photo Friendly)
- **Top half (`y = 0..270 pt`):** Solid Dark Ink (`#0D1C33`) containing the
  monospace event/date line (`#F0A854`), large bold Display title (`#F8FAFC`),
  subtitle (`#CBD5E1`), and optional small conference logo in the top-right.
- **Bottom half (`y = 270..540 pt`):** Full-bleed unmuted cover photograph
  (no muddying colour overlay), with a subtle dark bottom scrim (`0% → 55%`
  gradient over the bottom `90 pt`) so speaker attribution and optional warm
  pill badge (`#F0A854` fill + `#0D1C33` bold mono text) stay razor-legible.

### Dark Breather / Thesis / Humor Slide
- Full-bleed Dark Ink (`#0D1C33`), generous negative space (`> 55%` empty), one
  memorable 1–2 line statement in `34–44 pt` Display type (with the punchline
  phrase in on-dark Signal Accent `#F0A854`), optional small monoline editorial
  illustration in the opposite quadrant, and a quiet 1-line bridge at the bottom.

### Data & Comparison Tables
- Subtle Mist (`#EEF1F6`) header row + `1.5 pt` Dark Ink bottom rule under the
  header.
- Horizontal-only `1 pt` `#D1D5DB` row dividers (zero heavy vertical cell grids).
- Left-align text columns; right-align numeric columns (use tabular/monospace
  figures); keep status pills muted and text-labeled (`Yes` / `Partial` / `No`).

### Sources Appendix & Closing / Q&A
- **Closing / Q&A:** Big uncluttered headline (`Questions?`), 2–3 structured
  takeaway/resource links, contact links (email, LinkedIn, GitHub), and optional
  QR code with short plain URL printed right underneath.
- **Sources Appendix:** Never cram 50+ links into 6 pt unreadable walls. Split
  cleanly across as many 2-column slides as needed at **`≥ 10 pt`** with
  monospace citation numbers (`01`, `02`, ...) and clickable hyperlinks.
