---
name: reit-financial-dashboard
description: >
  Build a fully interactive, multi-company self-storage REIT financial intelligence dashboard as a self-contained HTML file with dark/light mode toggle, animated SVG charts, company landing page, and individual detail pages per company. Use this skill whenever a user asks to build, create, generate, or update a REIT dashboard, competitive REIT analysis, self-storage financial comparison, or any multi-company financial dashboard for REITs like EXR, PSA, CUBE, SMA, NSA or similar. Also trigger when the user says "update the dashboard", "add a company to the dashboard", or "rebuild the dashboard" — even if they don't say "skill". This skill produces a production-ready, single HTML file with all logos, data, and charts embedded so nothing external is needed to view it.
---

# Self-Storage REIT Financial Dashboard Skill

Generates a fully interactive, self-contained HTML financial intelligence dashboard for one or more self-storage REITs. The output is a single `.html` file with all logos, fonts, charts, and data embedded — no external dependencies at runtime.

---

## WHEN TO USE THIS SKILL

- User wants a dashboard for EXR, PSA, CUBE, SMA, NSA, or any combo of these
- User uploads company logos and asks to "use them in the dashboard"
- User says "add [company] to the dashboard" or "rebuild with logos"
- User asks for dark/light mode, competitive comparison table, or REIT-specific metrics
- User wants to track Core FFO, Same-Store NOI, occupancy, dividend, or store count trends

---

## WORKFLOW

### Step 1 — Gather Requirements

Before writing any code, collect:

1. **Which companies?** (default: EXR, PSA, CUBE, SMA, NSA)
2. **Logos uploaded?** Check `/mnt/user-data/uploads/` for any PNG/JPG logos
3. **Date range?** Default FY2021–FY2025
4. **Theme preference?** Default: starts in dark mode with toggle
5. **Any custom accent colors?** Default: use each company's brand color

If logos are uploaded, convert each to base64 immediately:
```bash
base64 -w 0 /mnt/user-data/uploads/LOGO.png > /home/claude/LOGO_b64.txt
```

### Step 2 — Research Financial Data

For each company, search SEC filings and earnings releases for:
- Total annual revenue (FY2021–FY2025)
- Core FFO per diluted share (annual)
- Same-Store NOI (annual $M, YoY % change)
- Total portfolio NOI (annual $M estimate)
- Same-store occupancy (year-end %)
- Net income (annual $M)
- Dividend per share (annual)
- Property / store count (year-end)
- Free cash flow (annual $M, where reported)
- NOI margin, gross margin, operating margin

**Primary sources to search:**
- SEC EDGAR 8-K earnings releases (Q4 full-year results)
- Company investor relations pages
- Search: `[Company] [ticker] Q4 [year] full year results earnings release`

See `references/company-data.md` for pre-researched FY2025 data for all five companies.

### Step 3 — Build the Dashboard

Use Python to assemble the HTML string and inject base64 logos, then write to `/mnt/user-data/outputs/`.

**Architecture:**
- Single HTML file, fully self-contained
- CSS custom properties (tokens) for theming — see `references/design-system.md`
- All charts drawn with vanilla SVG via JavaScript (no Chart.js or D3 needed)
- Page navigation via JS `showPage()` — no routing library needed
- Logo images embedded as `data:image/png;base64,...`

**Key files to read before coding:**
- `references/design-system.md` — color tokens, typography, card/KPI component specs
- `references/chart-functions.md` — copy-paste SVG chart functions (drawLine, drawNOI, drawDonut, drawOcc, drawStores, drawMargins)
- `references/page-structure.md` — HTML structure for landing page + detail pages

### Step 4 — Deliver

```bash
# Write to outputs
cp /home/claude/dashboard.html /mnt/user-data/outputs/reit-dashboard.html
```

Then use `present_files` to share the file.

---

## STANDARD DASHBOARD SECTIONS

Every company detail page contains these five sections in order:

| # | Section | Content |
|---|---|---|
| 1 | **REIT Primary Metrics** | Core FFO/sh, Total FFO, SS NOI, SS Occupancy, Dividend/sh |
| 2 | **Financial Performance** | Revenue, Operating Margin, FCF, Gross Margin, Net Income |
| 3 | **REIT Core: NOI & FFO Trends** | SS NOI vs Total NOI combo chart + FFO line + Revenue donut |
| 4 | **Operational KPIs** | Occupancy bars, Store count bars, Margin comparison, Dividend line |
| 5 | **Financial Trends** | Revenue line, secondary metric line, tertiary metric line |

The **landing / overview page** always contains:
- Five company cards (one per company) with logo, key stats, "View Dashboard" button
- Head-to-head comparison table (all companies × key metrics)

---

## THEME TOGGLE SPEC

The toggle sits in the nav bar, right side. It:
- Uses `data-theme="dark"` / `data-theme="light"` on `<html>`
- Persists to `localStorage` key `reit-theme`
- Shows 🌙 / ☀️ icons with a sliding pill track
- Updates all CSS custom properties via the token system instantly
- Saves/restores preference on page load

See `references/design-system.md` → Theme Tokens section for exact values.

---

## ADDING A NEW COMPANY

To add a company to an existing dashboard:

1. Research financial data (Step 2 above)
2. Collect/convert logo to base64
3. Add a nav tab entry
4. Add a `<div id="page-[ticker]">` placeholder
5. Add a company card on the home page
6. Add a row to the comparison table
7. Write an `init[TICKER]()` function using the detail builder pattern
8. Add the company to the `showPage()` init map

See `references/page-structure.md` for the `buildDetail()` and `kp()` helper patterns.

---

## NOTES ON DATA ACCURACY

- All financial data should come from SEC 10-K annual reports or Q4 earnings release 8-K filings
- SmartStop (SMA) IPO'd in July 2025; pre-IPO data is estimated from available filings
- NSA internalized its PRO structure in 2024 — this affects comparability of older data
- PSA's 2022 net income includes a ~$2.1B one-time gain from PS Business Parks sale — flag this when displaying
- EXR's FY2023 step-change in revenue/stores reflects the Life Storage merger (July 2023)
- CubeSmart accent color is `#cc1f30` (red), not blue — its brand uses CubeSmart red

---

## FILE NAMING CONVENTION

| Use Case | Filename |
|---|---|
| Initial 5-company build | `reit-dashboard.html` |
| After adding companies | `reit-dashboard-v2.html` (increment version) |
| Custom company subset | `reit-[companies]-dashboard.html` |

---

## REFERENCE FILES

Read these before generating code:

| File | When to read |
|---|---|
| `references/design-system.md` | Always — contains CSS tokens, component specs, theme system |
| `references/chart-functions.md` | Always — contains all SVG chart drawing functions |
| `references/page-structure.md` | Always — contains HTML scaffold, buildDetail(), kp() helpers |
| `references/company-data.md` | When building or refreshing any company's data |
