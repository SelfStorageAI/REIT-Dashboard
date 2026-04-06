# Self-Storage REIT Financial Dashboard — Claude Skill

A reusable [Claude skill](https://www.anthropic.com/news/claude-skills) that builds a fully interactive, self-contained financial intelligence dashboard for the five major U.S. self-storage REITs.

---

## What It Produces

A single `.html` file — open it in any browser, no login, no internet, no installation required.

![Dashboard Overview](assets/screenshots/01_overview_dark.png)

**Each dashboard includes:**
- Overview page with company cards and a 12-metric head-to-head comparison table
- Dedicated detail page for each company with five sections of KPIs and charts
- Dark / light mode toggle that persists to `localStorage`
- All logos, fonts, and financial data embedded — nothing loads externally
- Animated SVG charts with hover tooltips and draw-on animations

**Companies covered:** EXR · PSA · CUBE · SMA · NSA (FY2021–FY2025)

---

## Quick Start

### Install the Skill

1. Go to **claude.ai → Settings → Skills**
2. Upload `reit-dashboard.skill` from the [Releases](../../releases) page
3. Done — Claude will use it automatically in future conversations

### Use It

Start a new Claude conversation and ask naturally:

```
Build me a REIT dashboard for EXR, PSA, CUBE, SMA, and NSA.
```

Claude reads all pre-researched data from the skill's reference files, builds the full five-company dashboard, and delivers a self-contained HTML file. No extra configuration needed.

---

## Example Prompts

| What you want | What to say |
|---|---|
| Full 5-company dashboard | `Build me a REIT dashboard for EXR, PSA, CUBE, SMA, and NSA.` |
| Subset of companies | `Build a dashboard for just EXR and PSA.` |
| With company logos | `Build the dashboard using the logos I'm attaching.` |
| Add a company | `Add CubeSmart to the dashboard.` |
| Refresh data | `Update the dashboard with the latest FY2026 earnings data.` |
| Change theme default | `Build the dashboard starting in light mode.` |

---

## Dashboard Sections

Every company detail page contains these five sections:

| # | Section | Contents |
|---|---|---|
| 1 | **REIT Primary Metrics** | Core FFO/sh · Total FFO · SS NOI · SS Occupancy · Dividend/sh |
| 2 | **Financial Performance** | Revenue · Operating Margin · FCF · Gross Margin · Net Income |
| 3 | **REIT Core: NOI & FFO Trends** | SS NOI vs Total NOI combo chart · FFO line · Revenue donut |
| 4 | **Operational KPIs** | Occupancy bars · Store count · Margin comparison · Dividend line |
| 5 | **Financial Trends** | Revenue trend + two secondary metric trend lines |

---

## Repository Structure

```
reit-dashboard-skill/
│
├── SKILL.md                        # Master skill instructions (Claude reads this)
│
├── references/
│   ├── company-data.md             # Pre-researched FY2021–FY2025 data for all 5 companies
│   ├── design-system.md            # CSS tokens, component specs, theme system
│   ├── chart-functions.md          # SVG chart drawing functions (copy-paste ready)
│   └── page-structure.md           # HTML scaffold, buildDetail(), kp() helpers
│
├── assets/
│   └── screenshots/                # Dashboard preview images
│
└── README.md                       # This file
```

### How the Skill Files Work

Claude loads skill files progressively:

- **`SKILL.md`** — Always in context. Contains the workflow, section specs, and pointers to reference files.
- **`references/`** — Loaded on demand. Claude reads these before writing any code.
- **`assets/`** — Static files (screenshots, etc.) not loaded by Claude.

---

## Data Sources

All financial data is sourced from SEC filings:
- **10-K** annual reports
- **8-K** Q4 earnings releases

Pre-researched data covers **FY2021–FY2025**. To use updated data, ask Claude to search for the latest earnings release.

### Known Data Anomalies

| Company | Note |
|---|---|
| **EXR** | FY2023 revenue/store step-change reflects the Life Storage merger (July 2023) |
| **PSA** | FY2022 net income includes a ~$2.1B one-time gain from the PS Business Parks divestiture |
| **CUBE** | Brand color is `#cc1f30` (red), not blue |
| **SMA** | IPO'd July 2025 — pre-IPO data is estimated from available filings |
| **NSA** | Internalized PRO structure in 2024, affecting G&A comparability |

---

## Technical Notes

The dashboard is pure HTML + vanilla JavaScript — no dependencies, no build step.

- **Charts:** Custom SVG via JavaScript (no Chart.js, no D3)
- **Theming:** CSS custom properties with `data-theme` attribute switching
- **Logos:** Embedded as base64 strings
- **Navigation:** Single-page app pattern via `showPage()`, lazy-init per company
- **Animation:** SVG `strokeDashoffset` draw-on with `cubic-bezier` easing

---

## License

This skill and its reference data are provided for informational use. Financial data is not investment advice — always verify figures against primary SEC filings.

---

*Built with [Claude](https://claude.ai) · OpenTech Alliance · April 2026*
