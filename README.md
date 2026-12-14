# clean-deck-design

An open, platform-agnostic **Agent Skill** for designing, refining, and visually
reviewing crisp, editorial-grade presentations and matching companion PDFs —
without AI slide clichés.

Built from real conference-talk craft (see a live 40-slide example built with
this system in
[sovereign-cloud-reality-gap](https://github.com/cglaeser/sovereign-cloud-reality-gap))
and designed to work cleanly across **Google Slides, PowerPoint, Keynote, Marp,
Slidev, Typst, and HTML-to-PDF** with **zero scripts or runtime dependencies**.

---

## Why This Skill Exists

Most AI-generated decks fail in the same predictable ways: identical light-grey
card grids (`#F4F4F4`), loud repetitive header bars on every slide, one accent
color reused across light and dark backgrounds until it washes out on a
projector, and zero visual verification after editing.

`clean-deck-design` teaches your coding/AI agent a disciplined Swiss-modernist
design workflow:

- **Anti-AI-Slop Rules:** Replaces floating grey boxes with negative space,
  8 pt modular alignment, quiet monospace folios, and 1 pt hairline dividers.
- **Flexible, Verified Color & Typography Systems (with W3C DTCG `.tokens.json`):**
  - 4 clean-room built-in presets (*Swiss Maritime*, *Alpine Slate*, *Editorial
    Warm*, *Nordic Forest*) using 100% free OFL Google Fonts — each bundled as a
    ready-to-import **W3C DTCG `.tokens.json`** file for **Claude Design
    Systems**, Figma, or Style Dictionary.
  - Full custom palette & font creation from user inputs **or derived directly
    from a cover photograph** — guarded by a mandatory **Presentation
    Suitability Gate** (WCAG contrast, projector wash-out, dark/light accent
    splitting, and color-blind checks) and exported to both `Visual_Styleguide.md`
    and `<theme-name>.tokens.json`.
- **6 Content-Driven Layout Archetypes:** Asymmetric 1/3–2/3 splits, full-bleed
  50/50 contrasts, flush hairline grids, geometric timeline spines, zero-gutter
  progressive tonal escalations, and high-contrast data + dark anchor callouts.
- **Editorial Monoline Illustrations:** A repeatable brief and solid-background
  transparent PNG keying workflow for restrained *Economist*/*Monocle*-style
  2-color line art that blends seamlessly onto slides.
- **Matching Companion PDFs & Clean Handouts:** Extends the exact same visual
  tokens and grid rules to A4/Letter handouts, executive 1-pagers, source
  appendices, and briefs — including a mandatory privacy & internal-link audit
  for public handouts.
- **Mandatory Visual QA Loop:** Always render and visually inspect every
  modified slide or PDF page before declaring done.

---

## Repository Structure

```text
clean-deck-design/
├── LICENSE                                  # MIT License
├── README.md
└── skills/
    └── clean-deck-design/
        ├── SKILL.md                         # Core workflow, rules & QA loop
        └── references/
            ├── design-tokens.md             # 4 clean-room palettes, fonts, photo gate & DTCG schema
            ├── layout-archetypes.md         # 6 content-driven 16:9 layout blueprints
            ├── illustrations.md             # Editorial monoline art & transparent keying guide
            ├── companion-pdfs.md            # Matching A4/Letter PDFs & public handout audit
            └── tokens/
                ├── swiss-maritime.tokens.json
                ├── alpine-slate.tokens.json
                ├── editorial-warm.tokens.json
                └── nordic-forest.tokens.json
```

---

## Installation

### Quick Install (Agent Skills CLI)

```bash
npx skills add cglaeser/clean-deck-design
```

### Manual Global Install

Clone this repo and copy `skills/clean-deck-design` into your agent’s global
skills directory:

| Agent | Global Skills Path | Project-Local Path |
| :--- | :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/clean-deck-design/` | `.agents/skills/clean-deck-design/` |
| **GitHub Copilot** *(VS Code, Visual Studio, JetBrains, CLI, Coding Agent)* | `~/.copilot/skills/clean-deck-design/` *(also reads `~/.agents/skills/` & `~/.claude/skills/`)* | `.github/skills/clean-deck-design/` |
| **Claude Code** | `~/.claude/skills/clean-deck-design/` | `.claude/skills/clean-deck-design/` |
| **Codex** | `~/.agents/skills/clean-deck-design/` | `.agents/skills/clean-deck-design/` |
| **Gemini CLI** | `~/.gemini/skills/clean-deck-design/` | `.gemini/skills/clean-deck-design/` |
| **OpenCode** | `~/.config/opencode/skills/clean-deck-design/` | `.opencode/skills/clean-deck-design/` |

Example (Antigravity global install):

```bash
git clone https://github.com/cglaeser/clean-deck-design.git
mkdir -p ~/.gemini/config/skills
cp -R clean-deck-design/skills/clean-deck-design ~/.gemini/config/skills/clean-deck-design
```

### Claude.ai & Claude Desktop (One-Click Zip Upload)

1. Download **`clean-deck-design.zip`** from the
   [latest GitHub Release](https://github.com/cglaeser/clean-deck-design/releases/latest/download/clean-deck-design.zip).
2. In Claude.ai or Claude Desktop, open **Settings → Capabilities** and make
   sure **Code execution and file creation** is turned on.
3. Go to **Customize → Skills** (or **Settings → Features → Custom Skills**),
   click **Upload skill**, and select `clean-deck-design.zip`.

### ChatGPT, Microsoft 365 Copilot & Gemini (Gems)

- **ChatGPT (Custom GPT or Project):** Paste the contents of
  [`skills/clean-deck-design/SKILL.md`](./skills/clean-deck-design/SKILL.md)
  into **Instructions**, and upload the four files in
  [`skills/clean-deck-design/references/`](./skills/clean-deck-design/references/)
  as **Knowledge / Project files**.
- **Microsoft 365 Copilot (Copilot Studio / Declarative Agent):** Paste
  `SKILL.md` into the agent’s **Instructions** and attach the four files in
  `references/` as **Knowledge**.
- **Gemini (Gems):** Paste `SKILL.md` into the Gem’s instructions and attach the
  four files from `references/` as reference files.

---

## Example Prompts

- *"Redesign this slide deck using `clean-deck-design` so it looks editorial and
  crisp instead of generic grey cards."*
- *"Derive a presentation-safe color and typography system from this cover photo
  (verify contrast for a conference projector first) and create a
  `Visual_Styleguide.md`."*
- *"Create a cleaned-up public handout PDF and a matching A4 executive 1-pager
  from my deck, making sure all internal links are stripped."*
- *"Generate a subtle 2-color editorial monoline illustration for my bio slide
  that matches my deck’s `#0D1C33` background and key it to a transparent PNG."*

---

## License

Released under the **[MIT License](./LICENSE)** — 100% original clean-room
guidelines with zero proprietary corporate brand assets or licensed fonts. Feel
free to use, adapt, and share for personal or commercial decks.
