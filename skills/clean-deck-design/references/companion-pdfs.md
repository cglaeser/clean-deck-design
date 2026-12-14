# Companion Documents & Clean Public Handout PDFs

Presentations rarely live alone. Depending on the presentation’s purpose,
attendees or stakeholders often need **companion PDFs** — a clean public handout
deck, an executive 1-pager, an architecture brief, or a standalone sources
appendix. Apply the **exact same design tokens, typography, and Swiss grid
discipline** so the entire talk package feels cohesive.

---

## 1. Shared Companion Document Rules (A4 / US Letter)

- **Page geometry:** A4 (`595 × 842 pt`) or US Letter (`612 × 792 pt`), outer
  margins **`56 pt`** left/right (`483 pt` live width on A4), `48–56 pt`
  top/bottom.
- **Exact token inheritance:** Reuse the deck’s `Visual_Styleguide.md` verbatim:
  same Display / Body / Mono fonts, same Dark Ink (`#0D1C33` or active preset),
  same on-light Signal Accent (`#C25E00`), same `1 pt` `#D1D5DB` hairlines.
- **Quiet running header & footer:**
  - Top: Subtle soft-tinted metadata bar (`#EEF1F6` or `#F6F7F9`, `8.5–9 pt`
    monospace) carrying document title, event/date, and version — no loud dark
    banners on every page unless it is a cover/section page.
  - Bottom: Centered muted `8.5 pt` page folio (`Page 1 of N · Title · Author`).
- **Tables & callouts:**
  - Subtle Mist header fill + `1.5 pt` Dark Ink bottom rule + horizontal-only
    `1 pt` `#D1D5DB` row dividers.
  - Reserve solid Dark Ink (`#0D1C33`) blocks strictly for the top hero banner
    or a single high-impact summary callout box.
- **Zero visual overlap:** Never guess line wraps — compute wrapped heights
  explicitly and always render every page to PNG for visual QA.

---

## 2. Four Common Companion Document Types

| Document Type | Best For | Structure |
| :--- | :--- | :--- |
| **Cleaned-Up Public Handout PDF** | Sharing slides after a conference talk or client briefing | Exported from a dedicated sanitized copy of the deck (see Audit Checklist below) |
| **Executive 1-Pager (A4/Letter)** | Decision-makers who weren’t in the room | Dark Ink hero title strip → 3–4 flush hairline KPI callouts → 2-column key findings & decision matrix → bottom contact/source footer |
| **Standalone Sources & Reading List** | Deep-dive technical or research talks | Grouped by talk section, numbered identically to deck citations (`[1]`–`[N]`), every external URL clickable (`SOURCES.md` + optional matching PDF) |
| **Architecture / Cost Summary Sheet** | Technical buyers & architects | Reference stack diagram/summary + crisp right-aligned comparison table + explicit caveats & assumptions block |

---

## 3. Public Handout Sanitization & Privacy Audit (Mandatory)

Never publish the working speaker deck directly. Always create a dedicated
**Public Handout** copy and verify every item before distributing or pushing to
a public repository:

1. **Strip internal & private links:**
   - Audit every text run, shape, table cell, and image in the deck for private
     URLs (internal Google Sheets/Docs, corporate intranets, SharePoint, Jira,
     local paths, draft links).
   - Remove the hyperlinks cleanly (converting them to neutral un-underlined
     plain text, or replacing with a public equivalent / *"available on request"*
     note).
2. **Verify raw exported PDF bytes:**
   - After exporting the handout PDF, scan the raw PDF file itself for leaked
     private domains (e.g., `docs.google.com/spreadsheets`, internal company
     domains, or client names) to be 100% certain zero stale link annotations
     survived export.
3. **Exclude speaker notes & sensitive draft slides:**
   - Confirm PDF export omits speaker notes.
   - Review any hidden/skipped slides — either keep them intentionally as clean
     bonus reference slides (after verifying they contain zero sensitive or
     unfinished content) or remove them from the handout copy.
4. **Sanitize anonymizations & disclaimers:**
   - Search both slide text and companion documents for any client names that
     were meant to be anonymized, plus verify personal/views-are-my-own
     disclaimers are intact.
5. **Visual spot-check:**
   - Render the modified pages (especially every slide where links were
     stripped, plus the cover and final sources pages) and verify clean
     formatting before publishing.
