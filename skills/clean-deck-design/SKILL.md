---
name: clean-deck-design
description: >-
  Design, refine, and visually review clean, editorial-grade presentations and
  matching companion PDFs (handouts, executive briefs, source appendices)
  without AI slide clichés. Platform-agnostic (works with Google Slides,
  PowerPoint, Keynote, Marp, Slidev, Typst, or HTML-to-PDF) using Swiss modular
  grids, six content-driven layout archetypes, customizable or cover-photo-derived
  color and typography systems with projector-readability verification,
  editorial monoline illustrations, and a mandatory visual QA loop.
---

# Clean Deck Design

Build crisp, high-contrast, editorial-grade presentations and matching companion
documents (handout PDFs, one-pagers, source lists) that look deliberately
engineered rather than auto-generated.

This skill is **platform-agnostic** and **zero-runtime**. It focuses on visual
architecture, typographic discipline, readability verification, and visual QA —
delegating actual file editing to whatever tools are installed in the user’s
environment.

## Optional Companion Skills & Tools

`clean-deck-design` has no hard dependencies. Compose with whichever tools match
the user’s target format:

- **Google Slides:** Use an installed Google Slides skill/CLI (e.g., `gslides`)
  for slide mutations and thumbnail/PDF exports; pair with `gdrive` if archiving
  assets in a Drive `Media/` folder.
- **PowerPoint / Keynote / Markdown decks:** Apply the exact same design tokens
  and grid coordinates via `python-pptx`, Marp, Slidev, Reveal.js, or Keynote.
- **Companion PDFs:** Generate matching A4/Letter documents via HTML-to-PDF,
  Typst, LaTeX, or native PDF rendering.
- **Editorial Illustrations:** Use any available image-generation tool with the
  monoline brief in [references/illustrations.md](./references/illustrations.md).

## Anti-AI-Slop Rules (Non-Negotiable)

Before touching a single slide or page, enforce these five structural rules:

1. **Ban floating grey-box grids:** Never wrap every bullet group in identical
   `#F4F4F4` rounded cards with thin borders. Create structure through **spatial
   contrast, alignment, negative space, and crisp 1 pt hairline rules**.
2. **Kill the repetitive template header:** Do not stamp the same full-width
   horizontal rule and loud colored eyebrow bar on every slide. Keep section
   folios quiet (`8.5–10 pt` muted monospace) and let the headline own the top.
3. **Vary layout by argument structure:** Never repeat the same layout three
   slides in a row. Pick one of the six content-driven archetypes from
   [references/layout-archetypes.md](./references/layout-archetypes.md) based on
   what the slide is actually arguing (contrast, sequence, escalation, data, or
   thesis).
4. **One focal accent, strict restraint:** Limit every slide to neutral surfaces
   (light canvas, dark ink, optional subtle mist) plus **one** accent hue used
   sparingly to signal the single takeaway, key metric, or active node.
5. **Respect brand & IP separation:** For personal or independent talks, never
   copy a third-party company’s proprietary palette, corporate logos, or
   trademarked design language. Use free OFL/open-source fonts and original
   palettes.

## Quick Start

1. **Clarify purpose & deliverables:** Ask what the deck is for (conference talk,
   executive pitch, architecture review, workshop), the target tool/format, and
   whether companion PDFs (clean public handout, 1-pager, source appendix) are
   needed.
2. **Lock the design system (with suitability check):** Let the user choose a
   built-in preset, customize colors/fonts from inputs, or supply a cover photo
   to derive a palette — then run the **Presentation Suitability Gate** in
   [references/design-tokens.md](./references/design-tokens.md).
3. **Map slides to archetypes:** Outline the deck first and assign each slide an
   archetype from [references/layout-archetypes.md](./references/layout-archetypes.md)
   so visual rhythm alternates deliberately (light ↔ dark, dense ↔ breather).
4. **Build, illustrate sparingly, and visually QA:** Apply the 8 pt modular
   grid, add optional monoline illustrations only where they clarify or add
   human warmth, then render and inspect every modified slide.
5. **Produce companion PDFs (if requested):** Reuse the exact same tokens and
   grid rules for handouts, briefs, or source appendices per
   [references/companion-pdfs.md](./references/companion-pdfs.md).

## Workflow

### 1. Purpose, Audience & Deliverable Intake

Confirm four inputs before designing:

- **Context & viewing distance:** Conference stage / large projector (needs
  higher contrast, `≥ 13 pt` body, minimal density) vs. screen-share / boardroom
  handout (can hold denser reference tables).
- **Target format:** Google Slides, PowerPoint, Keynote, Markdown deck, or PDF.
- **Companion documents needed:** Public handout PDF (internal links stripped),
  executive 1-pager, technical brief, or standalone sources appendix.
- **Visual starting point:** Default preset (*Swiss Maritime*), another built-in
  preset, custom brand/user inputs, or a cover photograph.

### 2. Select or Derive the Design System (Mandatory Suitability Gate)

Read [references/design-tokens.md](./references/design-tokens.md) before locking
colors or fonts. Offer the user three paths:

- **Path A — Built-in clean-room presets:** *Swiss Maritime* (signature default),
  *Alpine Slate*, *Editorial Warm*, or *Nordic Forest*.
- **Path B — Custom from user inputs:** Build a tailored palette and free OFL
  Google Font pairing from the user’s preferred mood, industry, or brand colors.
- **Path C — Derive from a cover photo:** Inspect the user’s cover image, sample
  its dominant dark anchor and natural highlight hue, and construct a matching
  deck palette.

**Mandatory Presentation Suitability Gate (especially for Paths B & C):**
Never blindly apply raw photo or user-supplied colors to slides. Before building
any slide, verify all four criteria:

1. **Contrast (WCAG & projector distance):** Primary text vs. canvas must hit
   **≥ 7:1** (target) and never below **4.5:1**; large display headlines and
   accent figures must hit **≥ 3:1** on their actual background (light *and*
   dark accents usually need two different luminance variants!).
2. **Projector wash-out check:** Pale yellows, neon greens, light greys, and
   mid-tone pastels vanish on bright conference projectors. Darken light-canvas
   accents and lighten dark-canvas accents until crisp.
3. **Neutral surface balance:** At least 80% of slide area must stay clean neutral
   (pure white/warm off-white or deep ink) — photo-derived hues belong in the
   ink anchor and single signal accent, never as garish full-slide fills.
4. **Legibility over photography:** Never put body text directly over busy
   photo textures. Use a clean 50/50 split (solid ink half + vivid photo half) or
   a subtle dark scrim (`40–60%` opacity) behind footer labels.

If any raw photo or custom color fails a check, **do not silently fail or ship
low-contrast slides** — report which color failed, preserve the hue’s mood, and
present adjusted presentation-safe hex tokens for quick user confirmation.

Write the agreed palette, typography, and grid rules into **two companion
files** next to the deck so every future edit, companion PDF, and design tool
stays synchronized:

1. **`Visual_Styleguide.md`** — Human-readable palette table, font roles, and
   spatial rules.
2. **`<theme-name>.tokens.json`** — Machine-readable **W3C DTCG** design tokens
   (following the schema in [references/design-tokens.md](./references/design-tokens.md)
   or copied from the matching preset in `references/tokens/`), ready to import
   directly into **Claude Design Systems**, Figma Tokens Studio, or Style
   Dictionary.

### 3. Plan Narrative Rhythm & Assign Layout Archetypes

Read [references/layout-archetypes.md](./references/layout-archetypes.md). Before
editing slides, assign every slide one of the six archetypes:

1. **Asymmetric 1/3 – 2/3 Split** — One crisp thesis + structured evidence rows.
2. **Full-Bleed 50/50 Vertical Split** — Binary contrasts (*solves / can’t*,
   *before / after*, *monolith / composable*).
3. **Flush 1 pt Hairline Grid** — Multi-metric dashboards, frameworks, or 3–4
   parallel pillars without box clutter.
4. **Geometric Timeline Spine** — Chronology, roadmaps, or legal/technical
   evolution.
5. **Zero-Gutter Progressive Tonal Escalation** — 3-step maturity, isolation, or
   pricing tiers (`White → Subtle Mist → Deep Ink`).
6. **High-Contrast Data + Dark Anchor Callout** — Charts/matrices on light
   canvas paired with a solid dark takeaway column on the right.

Alternate visual weight deliberately: pair dense analytical slides with dark
full-bleed **breather / thesis slides** so the audience never hits wall-of-text
fatigue.

### 4. Add Optional Editorial Monoline Illustrations

Read [references/illustrations.md](./references/illustrations.md) when a cover,
bio, section divider, or breather slide would benefit from a witty or clarifying
visual.

- Use restrained **2-color monoline editorial line art** (crisp white + signal
  accent strokes on the exact dark ink canvas, or ink + accent on white) — never
  glossy 3D stock clipart or mismatched cartoon styles.
- Generate on the deck’s exact solid background color, then key that solid color
  cleanly to transparent alpha (with smooth anti-aliased edge feathering) so the
  illustration floats seamlessly on the slide.
- Archive both the original raster and transparent PNG in a dedicated `Media/`
  folder alongside the presentation.

### 5. Mandatory Visual QA Loop

Never declare a deck or PDF finished based only on text or API responses.

1. Export or render every created or modified slide/page to PNG (at ≥ 150 DPI).
2. Inspect the rendered images visually for:
   - Text collisions, clipped boxes, or orphan single-word line wraps
   - Misaligned left margins, flags/icons, chart bars, or baseline drift
   - Contrast legibility of labels, footnotes, legends, and scrims
   - Unintended leftover template chrome or inconsistent fonts
3. Fix any visual defect and re-render to verify before handing back.
4. If image rendering is unavailable in the current environment, explicitly tell
   the user visual QA could not run and list the specific slides/elements they
   should eyeball.

### 6. Generate Matching Companion PDFs & Clean Handouts

Read [references/companion-pdfs.md](./references/companion-pdfs.md) whenever the
user wants related documents that share the deck’s visual identity:

- **Public Handout PDF:** Duplicate the master deck, strip private/internal URLs
  (e.g., private spreadsheets, intranet links, draft folders), verify **zero**
  internal URLs remain in the exported PDF bytes, confirm speaker notes are
  excluded, and verify all remaining public links work.
- **Executive 1-Pager / Brief / Sources Appendix PDF:** Reuse the exact palette
  tokens, font pairings, quiet monospace metadata headers, and 1 pt horizontal
  hairline tables on A4 or US Letter (`56 pt` margins, zero heavy boxes).

## Error Handling & Fallbacks

- **Unsuitable cover-photo colors:** Explain the specific contrast or saturation
  failure, show the adjusted hex values preserving the photo’s mood, and confirm
  before building.
- **Fonts unavailable on venue/offline laptops:** Remind the user to either
  install the Google Fonts locally, embed fonts in PPTX, or keep a PDF backup;
  provide the clean system-font fallback pair from `references/design-tokens.md`.
- **Slide tool API quirks (e.g., horizontal lines turning diagonal or link
  removal leaving stale hyperlinks):** Always verify edits on the rendered PNG
  or raw exported file rather than trusting a `200 OK` response.

## Common Mistakes

- **Wrapping everything in light-grey cards:** Makes decks look immediately
  AI-generated and wastes ~20% of usable canvas width on padding and gutters.
  Use alignment and 1 pt hairline dividers instead.
- **Using one accent hex on both white and dark backgrounds:** An amber or teal
  that pops on `#0D1C33` often fails contrast on `#FFFFFF` (and vice versa).
  Always define separate **on-light** and **on-dark** accent tokens.
- **Sharing the speaker deck directly as a public handout:** Frequently leaks
  private Google Sheet links, internal client names, or unpolished backup slides.
  Always generate a dedicated handout copy and run the link/content audit.
- **Skipping visual verification after "small" text edits:** Even a two-word
  edit can wrap a headline or push a footnote off the bottom margin. Always
  render and look.
