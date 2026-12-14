# Editorial Monoline Illustrations & Transparent Asset Workflow

Restrained editorial illustrations (*The Economist* / *Monocle* / architectural
sketchbook style) add warmth, personality, and humor to technical decks without
breaking Swiss visual discipline — unlike glossy 3D renders or generic vector
clipart.

---

## 1. When to Use (and When to Skip)

**Great fits (1–3 per deck max):**
- **About Me / Bio slide:** A subtle personal caricature illustrating your role
  or perspective (e.g., balancing chairs, tools, or domains).
- **Dark breather / humor slide:** One iconic minimal metaphor reinforcing a
  punchline or transition.
- **Conceptual bridge slide:** A crisp visual metaphor when a diagram would feel
  over-engineered.

**Skip illustrations on:**
- Dense data charts, tables, or code slides (they compete with the data).
- Every slide in the deck — editorial illustrations work *because* they are rare.

---

## 2. Prompt Template (2-Color Editorial Monoline)

Always match the illustration’s stroke colors and canvas **exactly** to the
target slide’s palette tokens so it integrates natively:

```text
Minimalist editorial monoline illustration in the style of The Economist and
Monocle magazine.

Subject: [concise visual metaphor or personal caricature — e.g., an architect
in a hoodie with glasses and a beard balancing between four minimalist chairs
labeled DEV, OPS, BIZ, and a highlighted COMPLIANCE chair sliding in].

Style rules:
- Crisp, uniform clean vector-like monoline ink linework with slight witty
  editorial charm.
- Strictly TWO ink colors only: crisp off-white (#F8FAFC) for main linework
  and warm sunset amber (#F0A854) for the single focal element / highlight.
- Solid flat uniform background in exact hex #0D1C33 (zero gradients, zero
  vignettes, zero shadows, zero paper texture, zero drop-shadows).
- Generous empty margin around the illustration so nothing touches the edges.
- No photorealism, no 3D shading, no pastel fills, no extra colors, no busy
  background clutter.
```

*(For light `#FFFFFF` slides, invert the palette: crisp Dark Ink `#0D1C33`
main linework + on-light Signal Accent `#C25E00` focal highlight on flat
`#FFFFFF`.)*

---

## 3. Clean Transparent Background Keying

Even when generated on the exact hex background, JPEG compression and slight
tint drift often create a visible rectangular seam when placed on a slide.
Always key the solid background out to a **smooth transparent PNG** before
inserting:

1. **Sample corner background RGB** (e.g., pixel `(10, 10)`) rather than
   hardcoding the prompt hex, in case the generator shifted `#0D1C33` slightly.
2. **Compute per-pixel Euclidean color distance** $d$ from the sampled
   background RGB:
   - `d ≤ 18` → alpha = `0` (fully transparent)
   - `18 < d < 90` → smooth linear alpha ramp `(d - 18) / 72` **with color
     decontamination** (unmix the background tint from semi-transparent edge
     pixels so no dark/light halo appears!)
   - `d ≥ 90` → alpha = `255` (opaque crisp stroke)
3. **Auto-crop** to the non-transparent bounding box with `12–16 px` padding so
   placement coordinates on the slide are predictable and tight.
4. **Visually inspect** the placed illustration on a rendered slide PNG to
   confirm zero halo, zero rectangular box seam, and zero text overlap.

---

## 4. Asset Organization (`Media/` Discipline)

Keep a dedicated `Media/` directory next to the presentation (in Drive or the
project repository) with consistent, self-documenting filenames:

- `Slide02_<topic>_original.jpg` — Unmodified generated source image
- `Slide02_<topic>_transparent.png` — Keyed & cropped slide-ready asset
- `Slide01_<logo>_navy.png` — Adapted conference/partner marks
- `Slide26_<flag>_badge.png` — Small crisp badges (always include a subtle 1–2 px
  `#CBD5E1` border on flags or white-edged icons so white regions stay sharp on
  white slides)
