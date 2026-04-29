# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**UI/UX Pro Max** (published as `uipro-cli` on npm, skill name `ui-ux-pro-max`) is an AI-powered design intelligence toolkit. It ships:

- A **searchable Python database** of UI styles, color palettes, font pairings, chart types, UX guidelines, and stack-specific guidelines.
- A **CLI installer** (`npx uipro-cli init`) that generates skill/workflow config files for 18+ AI coding assistants.
- A **Claude Code skill** (`.claude/skills/ui-ux-pro-max/`) that activates automatically in projects using Claude.

Current version: **2.5.0**

---

## Repository Structure

```
src/ui-ux-pro-max/                 # SOURCE OF TRUTH — edit here
├── data/                          # CSV databases
│   ├── products.csv               # 161 product types + style recommendations
│   ├── styles.csv                 # 67 UI styles (glassmorphism, brutalism, …)
│   ├── colors.csv                 # 161 color palettes (1:1 with products)
│   ├── typography.csv             # 57 font pairings + Google Fonts imports
│   ├── charts.csv                 # 25 chart types + library recommendations
│   ├── ux-guidelines.csv          # 99 UX best practices + anti-patterns
│   ├── landing.csv                # Landing page patterns + CTA strategies
│   ├── icons.csv                  # Icon sets + import code
│   ├── google-fonts.csv           # Full Google Fonts catalog (~745KB)
│   ├── ui-reasoning.csv           # Reasoning rules for design system gen
│   ├── app-interface.csv          # Web interface guidelines
│   ├── react-performance.csv      # React performance guidelines
│   ├── design.csv / draft.csv     # Extended design data
│   ├── _sync_all.py               # Script to sync colors + ui-reasoning with products
│   └── stacks/                    # Stack-specific guideline CSVs
│       ├── react.csv, nextjs.csv, vue.csv, svelte.csv, astro.csv
│       ├── nuxtjs.csv, nuxt-ui.csv, shadcn.csv, html-tailwind.csv
│       ├── swiftui.csv, react-native.csv, flutter.csv
│       ├── jetpack-compose.csv, angular.csv, laravel.csv, threejs.csv
├── scripts/
│   ├── search.py                  # CLI entry point (argparse)
│   ├── core.py                    # BM25 + regex hybrid search engine
│   └── design_system.py           # Design system generation + persistence
└── templates/
    ├── base/
    │   ├── skill-content.md       # Common SKILL.md body (all platforms)
    │   └── quick-reference.md     # Quick reference section (Claude only)
    └── platforms/                 # Platform-specific JSON configs
        ├── claude.json, cursor.json, windsurf.json, copilot.json
        ├── kiro.json, roocode.json, kilocode.json, codex.json
        ├── qoder.json, gemini.json, trae.json, opencode.json
        ├── continue.json, codebuddy.json, droid.json
        ├── warp.json, augment.json, agent.json

cli/                               # npm package: uipro-cli
├── src/
│   ├── index.ts                   # Commander.js entry point
│   ├── types/index.ts             # AIType, PlatformConfig, AI_FOLDERS
│   ├── commands/
│   │   ├── init.ts                # `uipro init` — install skill files
│   │   ├── update.ts              # `uipro update` — re-run init with latest
│   │   ├── uninstall.ts           # `uipro uninstall` — remove skill dirs
│   │   └── versions.ts            # `uipro versions` — list GitHub releases
│   └── utils/
│       ├── template.ts            # PlatformConfig loader + SKILL.md generator
│       ├── detect.ts              # Auto-detect installed AI assistants
│       ├── extract.ts             # ZIP extract + folder copy (legacy)
│       ├── github.ts              # GitHub Releases API client
│       └── logger.ts              # Chalk-based logger
└── assets/                        # Bundled copy of src/ (~564KB, shipped in npm)
    ├── data/                      # Mirrors src/ui-ux-pro-max/data/
    ├── scripts/                   # Mirrors src/ui-ux-pro-max/scripts/
    └── templates/                 # Mirrors src/ui-ux-pro-max/templates/

.claude/skills/ui-ux-pro-max/      # Claude Code skill (symlinks → src/)
.claude-plugin/                    # Claude Marketplace metadata
    ├── plugin.json
    └── marketplace.json
.github/workflows/
    ├── claude.yml                 # Claude Code Action (responds to @claude mentions)
    └── claude-code-review.yml     # Automated PR code review
skill.json                         # Skill metadata (name, version, platforms)
```

---

## Search Command Reference

**Domain search:**
```bash
python3 src/ui-ux-pro-max/scripts/search.py "<query>" --domain <domain> [-n <max_results>]
```

| Domain | CSV | What it returns |
|---|---|---|
| `style` | styles.csv | UI style details, AI prompts, CSS keywords |
| `color` | colors.csv | Color palette tokens by product type |
| `chart` | charts.csv | Chart type recommendations + library suggestions |
| `landing` | landing.csv | Page section order + CTA strategies |
| `product` | products.csv | Style + pattern recommendations by product type |
| `ux` | ux-guidelines.csv | Best practices, anti-patterns, do/don't code examples |
| `typography` | typography.csv | Font pairings + Google Fonts import/Tailwind config |
| `icons` | icons.csv | Icon set recommendations + import code |
| `google-fonts` | google-fonts.csv | Full font catalog search |
| `react` | react-performance.csv | React performance guidelines |
| `web` | app-interface.csv | Web interface patterns |

**Stack search:**
```bash
python3 src/ui-ux-pro-max/scripts/search.py "<query>" --stack <stack>
```
Available stacks: `react`, `nextjs`, `vue`, `svelte`, `astro`, `nuxtjs`, `nuxt-ui`, `shadcn`, `html-tailwind`, `swiftui`, `react-native`, `flutter`, `jetpack-compose`, `angular`, `laravel`, `threejs`

**Design system generation:**
```bash
# One-off recommendation
python3 src/ui-ux-pro-max/scripts/search.py "SaaS dashboard" --design-system -p "MyApp"

# Persist to design-system/MASTER.md (Master + Overrides pattern)
python3 src/ui-ux-pro-max/scripts/search.py "SaaS dashboard" --design-system --persist -p "MyApp"

# Also create a page-specific override file
python3 src/ui-ux-pro-max/scripts/search.py "SaaS dashboard" --design-system --persist -p "MyApp" --page dashboard
```

**JSON output:**
```bash
python3 src/ui-ux-pro-max/scripts/search.py "glassmorphism" --domain style --json
```

---

## Search Engine Internals (`core.py`)

The engine uses **BM25** (k1=1.5, b=0.75) combined with regex exact-match boosting:

1. Loads the target CSV specified by `CSV_CONFIG[domain]`.
2. Builds a BM25 index over the configured `search_cols`.
3. Scores documents; exact substring matches get a score boost.
4. Returns the top-N rows, truncating field values at 300 characters for token efficiency.
5. Domain auto-detection: when `--domain` is omitted, the engine tries each domain and picks the highest-scoring one.

Stack search uses the same BM25 engine but reads from `data/stacks/<stack>.csv` with standard columns: `Category`, `Guideline`, `Description`, `Do`, `Don't`, `Code Good`, `Code Bad`, `Severity`, `Docs URL`.

---

## Design System Generator (`design_system.py`)

`generate_design_system(query, project_name, format, persist, page, output_dir)`:

1. Runs multi-domain searches (product × 1, style × 3, color × 2, landing × 2, typography × 2).
2. Loads `ui-reasoning.csv` rules and applies conditional style priority overrides.
3. Assembles a Markdown (or ASCII) design system document.
4. With `--persist`, writes `design-system/<project-slug>/MASTER.md` as the global source of truth, and optionally `design-system/<project-slug>/pages/<page>.md` for page-specific overrides.

---

## CLI (`uipro-cli`)

Built with **Bun** + **TypeScript**, bundled with `bun build`. Runtime dependencies: `commander`, `chalk`, `ora`, `prompts`.

### Commands

| Command | Description |
|---|---|
| `uipro init [--ai <type>]` | Install skill files for an AI assistant (default: template mode) |
| `uipro init --legacy` | Legacy ZIP-based install from GitHub releases |
| `uipro init --global` | Install to home directory (not project-local) |
| `uipro update [--ai <type>]` | Re-run init with the latest version |
| `uipro uninstall [--ai <type>]` | Remove skill directories |
| `uipro versions` | List available GitHub release versions |

### Install flow (template mode, default)

1. Auto-detects installed AI assistants by checking for config dirs (`.cursor/`, `.windsurf/`, etc.).
2. Reads `assets/templates/platforms/<platform>.json` for the target platform's `PlatformConfig`.
3. Generates `SKILL.md` (or equivalent) by combining `base/skill-content.md` + optional `base/quick-reference.md`.
4. Writes the file into the platform's expected skill directory (e.g. `.claude/skills/ui-ux-pro-max/SKILL.md`).

### Supported AI platforms

`claude`, `cursor`, `windsurf`, `copilot`, `kiro`, `roocode`, `kilocode`, `codex`, `qoder`, `gemini`, `trae`, `opencode`, `continue`, `codebuddy`, `droid`, `warp`, `augment`, `antigravity`, `all`

---

## Data Sync Rules

**Source of Truth:** `src/ui-ux-pro-max/` — always edit here.

| What changed | Action required |
|---|---|
| `data/*.csv` or `data/stacks/*.csv` | Automatically available via symlinks in `.claude/`, `.factory/`, `.shared/` |
| `scripts/*.py` | Automatically available via symlinks |
| `templates/` | Automatically available via symlinks |
| Before `npm publish` | Run CLI asset sync (see below) |
| `colors.csv` or `ui-reasoning.csv` after editing `products.csv` | Run `python3 src/ui-ux-pro-max/data/_sync_all.py` |

**CLI asset sync (before publishing):**
```bash
cp -r src/ui-ux-pro-max/data/* cli/assets/data/
cp -r src/ui-ux-pro-max/scripts/* cli/assets/scripts/
cp -r src/ui-ux-pro-max/templates/* cli/assets/templates/
```

**Adding a new stack:**
1. Create `src/ui-ux-pro-max/data/stacks/<name>.csv` with columns: `Category`, `Guideline`, `Description`, `Do`, `Don't`, `Code Good`, `Code Bad`, `Severity`, `Docs URL`.
2. Add entry to `STACK_CONFIG` in `core.py`.
3. Add the stack name to `AVAILABLE_STACKS` (auto-derived from `STACK_CONFIG`).
4. Sync to `cli/assets/`.

**Adding a new platform:**
1. Create `src/ui-ux-pro-max/templates/platforms/<platform>.json` with a `PlatformConfig` object.
2. Add the `AIType` to `cli/src/types/index.ts` (`AI_TYPES`, `AI_FOLDERS`).
3. Map it in `AI_TO_PLATFORM` in `cli/src/utils/template.ts`.
4. Sync templates to `cli/assets/`.

---

## CLI Development

```bash
cd cli
bun install          # Install dependencies
bun run dev          # Run CLI from source (no build needed)
bun run build        # Build to dist/ (required before publish)
```

Build output: `cli/dist/index.js` (single file, Node target).

---

## Prerequisites

- Python 3.x — no external dependencies required for the search engine.
- Bun 1.x — for CLI development and building.

---

## GitHub Automation

- **`claude.yml`** — Claude Code Action responds to `@claude` mentions in issues, PR comments, and reviews. Requires `CLAUDE_CODE_OAUTH_TOKEN` secret.
- **`claude-code-review.yml`** — Automated code review on pull requests.

---

## Git Workflow

Never push directly to `main`. Always:

1. Create a branch: `git checkout -b feat/...` or `fix/...`
2. Commit changes with a descriptive message.
3. Push: `git push -u origin <branch>`
4. Open a PR via `gh pr create` or the GitHub UI.

Branch naming conventions: `feat/<description>`, `fix/<description>`, `claude/<description>` (for AI-assisted changes).
