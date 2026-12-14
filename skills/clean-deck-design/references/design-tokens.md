# Design Tokens: Color Systems, Typography & Photo Derivation

All presets and typography pairings below are **100% original and clean-room**
(built on universal Swiss modernist principles and free SIL Open Font License
Google Fonts — zero proprietary corporate brand blues, logos, or licensed fonts).

---

## 1. Built-In Clean-Room Palettes

Every palette defines **10 semantic roles**, including **separate on-light and
on-dark signal accents** so contrast holds on both bright and dark projectors.

### Preset A: Swiss Maritime *(Signature Default)*
Best for: Technical architecture, cloud/infrastructure, strategy, and analytical
conference talks. Grounded, crisp, engineered.

| Role | Name | Hex | Usage |
| :--- | :--- | :--- | :--- |
| Light canvas | Pure White | `#FFFFFF` | Analytical, tabular, and asymmetric slides |
| Dark canvas / split | Maritime Ink | `#0D1C33` | Cover top half, thesis/breather slides, 50/50 dark panels, data callouts |
| Subtle tonal step | Cool Mist | `#EEF1F6` | Tonal tier step, table headers — never floating card grids |
| Primary text (light) | Obsidian | `#111827` | Headlines, table headers, key statements (`17.7:1` on white) |
| Secondary text (light) | Slate | `#4B5563` | Body copy, captions, footnotes (`7.5:1` on white) |
| Primary text (dark) | Crisp White | `#F8FAFC` | Headlines & emphasis on `#0D1C33` (`16.5:1`) |
| Secondary text (dark) | Ice Slate | `#CBD5E1` | Body copy on `#0D1C33` (`11.2:1`) |
| Hairline rules | Silver Rule | `#D1D5DB` | 1 pt horizontal/vertical dividers |
| Signal accent (light) | Harbour Amber | `#C25E00` | Highlighted stat, active node, key bar (`4.6:1` on white) |
| Signal accent (dark) | Sunset Gold | `#F0A854` | Accent headlines, pill badges, horizon rules on dark (`8.5:1` on `#0D1C33`) |

*Chart secondary tone (if 2 data series needed):* Desaturated Steel `#24507E`
(distinct from proprietary corporate blues) + Harbour Amber `#C25E00`.

---

### Preset B: Alpine Slate
Best for: Financial, security, compliance, and minimalist engineering reviews.

| Role | Hex | Notes |
| :--- | :--- | :--- |
| Light canvas | `#FFFFFF` | Stark white |
| Dark canvas / split | `#141920` | Deep charcoal-slate |
| Subtle tonal step | `#F1F3F5` | Neutral cool grey tint |
| Primary / Secondary (light) | `#111318` / `#4A5568` | Crisp neutral hierarchy |
| Primary / Secondary (dark) | `#F8FAFC` / `#CBD5E1` | Clean inverted contrast |
| Hairline rules | `#D5DAE0` | 1 pt grid rules |
| Signal accent (light / dark) | `#B91C1C` / `#F87171` | Swiss vermilion red (on white / on dark) |

---

### Preset C: Editorial Warm
Best for: Keynotes, product storytelling, design, leadership, and human-centered
essays (*Monocle* / print-journal feel).

| Role | Hex | Notes |
| :--- | :--- | :--- |
| Light canvas | `#FAF8F5` | Warm archival paper (reduces screen glare) |
| Dark canvas / split | `#1C1917` | Warm espresso ink |
| Subtle tonal step | `#EFECE6` | Warm linen tint |
| Primary / Secondary (light) | `#1C1917` / `#57534E` | Warm ink hierarchy |
| Primary / Secondary (dark) | `#FAF8F5` / `#D6D3D1` | Soft warm contrast |
| Hairline rules | `#D6D3CD` | Subtle warm rule |
| Signal accent (light / dark) | `#9A3412` / `#FB923C` | Burnt terracotta / warm apricot |

---

### Preset D: Nordic Forest
Best for: Sustainability, climate, biotech, operations, and long-horizon
strategy decks.

| Role | Hex | Notes |
| :--- | :--- | :--- |
| Light canvas | `#FFFFFF` | Clean neutral white |
| Dark canvas / split | `#0F241D` | Deep pine ink |
| Subtle tonal step | `#EDF3F0` | Faint sage mist |
| Primary / Secondary (light) | `#10201A` / `#43564E` | Deep botanical neutrals |
| Primary / Secondary (dark) | `#F4F8F6` / `#C4D4CC` | High-contrast light text |
| Hairline rules | `#CFDAD4` | Crisp sage-grey hairlines |
| Signal accent (light / dark) | `#0F766E` / `#5EEAD4` | Deep spruce teal / bright mint accent |

---

## 2. Typography Pairings (100% Free OFL Google Fonts)

Avoid default `Arial`, `Calibri`, or generic `Inter`-everywhere decks. Use a
deliberate 3-role pairing: **Display** (character) + **Body** (legibility) +
**Monospace** (indices, dates, folios, metrics).

| Pairing | Display Headline | Body & Tables | Mono (Folios/Data) | Offline System Fallback |
| :--- | :--- | :--- | :--- | :--- |
| **Architectural Swiss** *(Default)* | `Space Grotesk` (500/700) | `Plus Jakarta Sans` (400/500/600) | `JetBrains Mono` (400/600) | `Avenir Next` / `Helvetica Neue` / `Menlo` |
| **Editorial Serif + Sans** | `Instrument Serif` or `Fraunces` (600) | `DM Sans` (400/500) | `JetBrains Mono` (400) | `Georgia` / `Helvetica Neue` / `Menlo` |
| **Crisp Neo-Grotesque** | `Syne` or `Outfit` (600/700) | `Source Sans 3` (400/600) | `Fira Code` (400) | `Helvetica Neue` / `Segoe UI` / `Consolas` |

### Type Scale (16:9 Canvas · `960 × 540 pt`)

| Element | Size | Weight | Line Height | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Cover title / Hero stat | `42–72 pt` | Bold | `1.02–1.10` | Tight display tracking |
| Slide headline | `28–34 pt` | Bold | `1.10–1.18` | Max 2 lines; states the takeaway, not a topic label |
| Subhead / Column title | `15–18 pt` | SemiBold | `1.20` | Clear hierarchy over body |
| Body & table cells | `12.5–15 pt` | Regular | `1.30–1.40` | Never below `11 pt` on projected slides |
| Captions / Footnotes | `10–11 pt` | Regular | `1.25` | Muted secondary text |
| Quiet section folio | `8.5–9.5 pt` | Regular/Medium | `1.0` | Uppercase monospace, tracked, muted (`#6B7280`) |

---

## 3. Custom & Cover-Photo Palette Derivation

When a user provides **custom inputs** (brand mood, domain, or seed colors) OR
uploads a **cover photograph**, follow this exact protocol:

### Step A — Extract Candidate Anchors
From a cover photo (or user inputs), identify at most **two** chromatic anchors:
1. **Dark Ink Anchor:** The deepest shadow hue in the photo (e.g., harbour navy
   water, dark forest silhouette, deep slate sky), darkened to luminance `< 4%`
   so it works as a true full-bleed dark slide background.
2. **Signal Accent:** The most natural focal highlight in the photo (e.g., sunset
   amber, rust brick, cyan glacier), split into:
   - **On-dark variant** (bright, warm/vivid, `≥ 4.5:1` against Dark Ink Anchor)
   - **On-light variant** (deepened/richened same hue, `≥ 4.5:1` against `#FFFFFF`)
3. **Neutral Light Canvas & Subtle Mist:** Pair with pure `#FFFFFF` (or `#FAF8F5`
   warm paper if the photo is warm-toned) and a `4–6%` tinted mist derived from
   the Dark Ink hue.

### Step B — Mandatory Presentation Suitability Gate

Before applying any custom or photo-derived palette, verify EVERY check below:

| Check | Pass Threshold | What to Do If It Fails |
| :--- | :--- | :--- |
| **Body text contrast** | `≥ 7:1` preferred (`≥ 4.5:1` minimum WCAG AA) on both light and dark canvases | Darken light-canvas text toward `#111827`; lighten dark-canvas text toward `#F8FAFC` |
| **Accent contrast (on light)** | `≥ 4.5:1` for accent text; `≥ 3:1` for bars/icons/rules against `#FFFFFF` | Deepen lightness (e.g., yellow `#F5C542` fails on white → shift to deep ochre `#9A6700` or amber `#C25E00`) |
| **Accent contrast (on dark)** | `≥ 4.5:1` for accent headlines/labels against Dark Ink | Lift lightness & reduce muddiness (e.g., dark burgundy fails on `#111` → lift to coral/rose) |
| **Projector wash-out** | No neon/fluorescent fills (`S > 90%` at mid-lightness); no pale mist-on-white dividers (`< 1.3:1` difference disappears on projectors) | Cap accent saturation and ensure hairline rules have at least `#D1D5DB` visibility |
| **Color-blind safety** | Never rely on red-vs-green alone for status tables or charts | Pair color with explicit text labels (`Yes` / `Partial` / `No`) or distinct lightness/shapes |
| **Photo suitability** | Does the photo have either a clean low-clutter zone or a crisp split boundary? | If the photo is busy edge-to-edge, use the **50/50 Horizontal Split Cover** (solid Dark Ink top half for typography + vivid unmuted photo bottom half + subtle dark scrim behind bottom metadata) |

**Rule:** Always show the user the verified token table (with any adjustments
made to pass contrast/projector checks) and confirm before rolling it out across
the deck.

---

## 4. Machine-Readable W3C DTCG `.tokens.json` Export

For interoperability with **Claude Design Systems**, Figma Tokens Studio, and
Style Dictionary, every preset ships as a standard W3C Design Tokens Community
Group (`.tokens.json`) file:

- [tokens/swiss-maritime.tokens.json](./tokens/swiss-maritime.tokens.json)
- [tokens/alpine-slate.tokens.json](./tokens/alpine-slate.tokens.json)
- [tokens/editorial-warm.tokens.json](./tokens/editorial-warm.tokens.json)
- [tokens/nordic-forest.tokens.json](./tokens/nordic-forest.tokens.json)

Whenever you derive a **custom** or **cover-photo** palette (after passing the
Presentation Suitability Gate), emit a matching `<theme-name>.tokens.json` next
to `Visual_Styleguide.md` using the exact same W3C DTCG structure:

- Top-level groups: `color` (`surface`, `text`, `border`, `accent`),
  `typography` (`fontFamily`, `fontSize`), `spacing`, `borderWidth`, and
  `borderRadius`.
- Every leaf token includes `$value` (and `$description` noting its role and
  verified contrast), with `$type` declared at the group or token level (`color`,
  `fontFamily`, `dimension`).
