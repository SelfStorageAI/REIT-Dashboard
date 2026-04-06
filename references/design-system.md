# Design System Reference

## Theme Tokens (CSS Custom Properties)

Place these on `:root,[data-theme="dark"]` and `[data-theme="light"]`:

```css
:root,[data-theme="dark"]{
  --bg:#09090f;       /* page background */
  --surf:#111219;     /* surface (nav, inputs) */
  --card:#15171f;     /* card background */
  --border:#21242e;   /* default border */
  --border2:#2a2e3d;  /* hover/active border */
  --text:#e6e8f0;     /* primary text */
  --sub:#9399b2;      /* secondary/label text */
  --dim:#5a6080;      /* tertiary/axis text */
  --nav-bg:rgba(15,16,22,.96);
  --shadow:rgba(0,0,0,.55);
  --shadow-card:rgba(0,0,0,.4);
  --chart-grid:#21242e;   /* SVG grid line color */
  --chart-zero:#2a2e3d;   /* zero-line color in NOI chart */
  --toggle-bg:#2a2e3d;
  --toggle-thumb:#9399b2;
  --table-stripe:rgba(255,255,255,.025);
}
[data-theme="light"]{
  --bg:#f4f5f8;
  --surf:#ffffff;
  --card:#ffffff;
  --border:#e2e4ec;
  --border2:#c8ccd8;
  --text:#1a1d2e;
  --sub:#5a6080;
  --dim:#9399b2;
  --nav-bg:rgba(255,255,255,.97);
  --shadow:rgba(0,0,0,.15);
  --shadow-card:rgba(0,0,0,.1);
  --chart-grid:#e2e4ec;
  --chart-zero:#c8ccd8;
  --toggle-bg:#dde0ea;
  --toggle-thumb:#5a6080;
  --table-stripe:rgba(0,0,0,.025);
}
```

## Brand Accent Colors (same in both modes)

```css
:root{
  --green:#34d399;    /* positive badge, occupancy high */
  --red:#f56060;      /* negative badge */
  --amber:#f5a623;    /* secondary charts, warnings */
  --blue:#4d8df5;     /* tertiary charts, Total NOI dashed line */
  --purple:#c47ef5;   /* dividend charts, tertiary metrics */
}
```

## Company Accent Colors

| Company | CSS Var | Hex | Notes |
|---|---|---|---|
| Extra Space (EXR) | `--exr` | `#7bc142` | Brand green |
| Public Storage (PSA) | `--psa` | `#f26522` | Brand orange |
| CubeSmart (CUBE) | `--cube` | `#cc1f30` | Brand red (NOT blue) |
| SmartStop (SMA) | `--sma` | `#1b90c8` | Brand blue |
| NSA | `--nsa` | `#6b9b35` | Muted green |

## Typography

```css
font-family: 'DM Mono', monospace;  /* body, labels */
font-family: 'Syne', sans-serif;    /* headings, KPI values, company names */
```

Google Fonts link:
```html
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Mono:wght@300;400;500&display=swap" rel="stylesheet">
```

## KPI Card Component

```css
.kpi {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 15px 17px;
  position: relative;
  overflow: hidden;
  transition: transform .18s, border-color .18s, background .25s;
}
.kpi:hover { transform: translateY(-2px); border-color: var(--border2); }
.kpi::before {
  content: '';
  position: absolute; top: 0; left: 0; right: 0; height: 2px;
  background: var(--kc, var(--blue)); /* set --kc per card */
  border-radius: 2px 2px 0 0;
}
.kl { font-size: 8.5px; text-transform: uppercase; letter-spacing: 1px; color: var(--sub); }
.kv { font-family: 'Syne', sans-serif; font-weight: 800; font-size: 21px; color: var(--text); margin-top: 4px; }
.km { margin-top: 5px; display: flex; align-items: center; gap: 5px; }
```

Badges:
```css
.badge { display: inline-flex; align-items: center; padding: 2px 6px; border-radius: 20px; font-size: 8px; font-weight: 500; }
.up { background: rgba(52,211,153,.12); color: var(--green); }
.dn { background: rgba(245,96,96,.12); color: var(--red); }
.neu { background: rgba(90,96,128,.15); color: var(--sub); }
```

## Card Component

```css
.card {
  background: var(--card); border: 1px solid var(--border);
  border-radius: 12px; padding: 18px 20px;
  position: relative; overflow: hidden;
  transition: background .25s, border-color .25s;
}
.card::before { /* same accent top-border pattern as .kpi, uses --cc */ }
.card:hover { border-color: var(--border2); }
```

## Section Label

```css
.sec-lbl {
  font-size: 8.5px; text-transform: uppercase; letter-spacing: 2px;
  color: var(--dim); margin-bottom: 10px;
  display: flex; align-items: center; gap: 7px;
}
.sec-lbl::after { content: ''; flex: 1; height: 1px; background: var(--border); }
.sec-lbl .dot { width: 6px; height: 6px; border-radius: 50%; background: var(--c, var(--blue)); }
```
Usage: `<div class="sec-lbl"><span class="dot" style="--c:#7bc142"></span>Section Title</div>`

## Theme Toggle HTML

```html
<div class="theme-toggle" onclick="toggleTheme()" title="Toggle light/dark mode">
  <div class="toggle-icons">
    <span id="icon-moon">🌙</span>
    <div class="toggle-track"><div class="toggle-thumb"></div></div>
    <span id="icon-sun">☀️</span>
  </div>
  <div class="toggle-lbl" id="theme-lbl">DARK</div>
</div>
```

```css
.theme-toggle {
  display: flex; align-items: center; gap: 8px; cursor: pointer;
  padding: 4px 10px; border-radius: 20px;
  border: 1px solid var(--border2); background: var(--surf);
  transition: all .25s;
}
.toggle-track {
  width: 34px; height: 18px; border-radius: 9px; background: var(--toggle-bg);
  border: 1px solid var(--border2); position: relative; transition: all .25s;
}
.toggle-thumb {
  width: 12px; height: 12px; border-radius: 50%; background: var(--toggle-thumb);
  position: absolute; top: 2px; left: 2px;
  transition: transform .25s, background .25s;
}
[data-theme="light"] .toggle-thumb { transform: translateX(16px); background: var(--blue); }
[data-theme="light"] .toggle-track { background: color-mix(in srgb,var(--blue) 18%,transparent); border-color: color-mix(in srgb,var(--blue) 35%,transparent); }
.toggle-lbl { font-size: 9px; color: var(--sub); width: 28px; text-align: center; }
```

## Theme Toggle JavaScript

```javascript
function toggleTheme(){
  const html = document.documentElement;
  const isDark = html.getAttribute('data-theme') === 'dark';
  const next = isDark ? 'light' : 'dark';
  html.setAttribute('data-theme', next);
  document.getElementById('theme-lbl').textContent = next.toUpperCase();
  localStorage.setItem('reit-theme', next);
}
// Load saved theme on startup — put this in a self-invoking function:
(function(){
  const saved = localStorage.getItem('reit-theme') || 'dark';
  document.documentElement.setAttribute('data-theme', saved);
  document.addEventListener('DOMContentLoaded', () => {
    const lbl = document.getElementById('theme-lbl');
    if(lbl) lbl.textContent = saved.toUpperCase();
  });
})();
```

## Occupancy Color Thresholds

```javascript
// In drawOcc():
const col = p >= 94 ? 'var(--green)'
          : p >= 90 ? 'var(--amber)'
          : p >= 85 ? '#f5a623'
          : 'var(--red)';
```

## Grid Layout Classes

```css
.row { display: grid; gap: 12px; }
.c5  { grid-template-columns: repeat(5, 1fr); }
/* Custom layouts inline: style="grid-template-columns: 1.35fr 1fr 1fr;" */
```
