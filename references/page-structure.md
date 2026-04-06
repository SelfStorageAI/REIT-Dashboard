# Page Structure Reference

## HTML Shell

```html
<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Self-Storage REIT Intelligence</title>
<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Mono:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  /* CSS tokens from design-system.md */
  /* Component styles */
</style>
</head>
<body>
<div id="tip"></div>  <!-- tooltip -->
<nav>...</nav>
<div id="page-home" class="page active">...</div>
<div id="page-exr" class="page"></div>
<div id="page-psa" class="page"></div>
<!-- one div per company -->
<script>
  /* all JavaScript */
</script>
</body>
</html>
```

---

## Nav Bar Structure

```html
<nav>
  <!-- Brand (always links back to home) -->
  <div class="nav-brand" onclick="showPage('home')">
    <div class="nav-icon">SS</div>
    <div>
      <div class="nav-brand-title">Self-Storage REIT Intelligence</div>
      <div class="nav-brand-sub">5-Company Competitive Dashboard · FY2021–FY2025</div>
    </div>
  </div>

  <!-- Company tabs (one per company) -->
  <div class="nav-tabs">
    <div class="nav-tab active" id="tab-home" onclick="showPage('home')">Overview</div>
    <div class="nav-tab" id="tab-exr" onclick="showPage('exr')">
      <span class="tab-dot" style="background:var(--exr)"></span>Extra Space
    </div>
    <!-- repeat for each company -->
  </div>

  <!-- Right side controls -->
  <div class="nav-right">
    <!-- Theme toggle (from design-system.md) -->
    <div class="pill">SEC 10-K / 8-K &nbsp;<b>FY2025</b></div>
    <div class="dot-live"></div>
  </div>
</nav>
```

---

## Navigation JavaScript

```javascript
function showPage(id) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.nav-tab').forEach(t => t.classList.remove('active'));
  document.getElementById('page-'+id).classList.add('active');
  document.getElementById('tab-'+id).classList.add('active');
  // Lazy-init detail pages on first visit
  const init = {exr:initEXR, psa:initPSA, cube:initCUBE, sma:initSMA, nsa:initNSA};
  if(init[id] && !window['_'+id]) { window['_'+id]=true; init[id](); }
}
```

---

## Tooltip JavaScript

```javascript
const tip = document.getElementById('tip');
function showTip(e, h) { tip.innerHTML=h; tip.style.display='block'; moveTip(e); }
function moveTip(e) { tip.style.left=(e.clientX+14)+'px'; tip.style.top=(e.clientY-10)+'px'; }
function hideTip() { tip.style.display='none'; }
document.addEventListener('mousemove', moveTip);
```

---

## buildDetail() — Detail Page HTML Builder

Call this inside each `init[TICKER]()` function, before drawing charts:

```javascript
function buildDetail(pid, cfg) {
  const el = document.getElementById('page-'+pid);
  el.innerHTML = `<div class="det-wrap">
  <!-- Header row with logo + title -->
  <div class="det-hdr">
    <div class="det-hl">
      <div class="det-logo-wrap">
        <img class="det-logo" src="${cfg.logo}" alt="${cfg.name}" style="${cfg.ls||''}">
      </div>
      <div>
        <div class="det-title">${cfg.name} · Financial Dashboard</div>
        <div class="det-sub">${cfg.ticker} · FY2021–FY2025 · Source: SEC 10-K / 8-K</div>
      </div>
    </div>
    <div style="display:flex;gap:8px">
      <div class="pill">Data: <b>SEC Filings</b></div>
      <div class="pill">YE: <b>Dec 31, 2025</b></div>
    </div>
  </div>

  <!-- Section 1: REIT Primary Metrics (5 KPIs) -->
  <div>
    <div class="sec-lbl"><span class="dot" style="--c:${cfg.col}"></span>REIT Primary Metrics</div>
    <div class="row c5">${cfg.rk}</div>
  </div>

  <!-- Section 2: Financial Performance (5 KPIs) -->
  <div>
    <div class="sec-lbl"><span class="dot" style="--c:var(--blue)"></span>Financial Performance</div>
    <div class="row c5">${cfg.fk}</div>
  </div>

  <!-- Section 3: NOI + FFO + Donut (3 cards) -->
  <div>
    <div class="sec-lbl"><span class="dot" style="--c:${cfg.col}"></span>REIT Core: NOI & FFO Trends</div>
    <div class="row" style="grid-template-columns:1.35fr 1fr 1fr;">
      <div class="card" style="--cc:${cfg.col}">
        <h3>Same-Store NOI vs Total Portfolio NOI</h3>
        <div class="csub">FY2021–FY2025 · YoY % bars overlay</div>
        <div class="lr">
          <div class="li2"><div class="ll" style="background:${cfg.col}"></div>SS NOI</div>
          <div class="li2"><div class="ll" style="background:var(--blue);border-top:2px dashed var(--blue);height:0;margin-top:1px"></div><span style="margin-left:4px">Total Portfolio NOI</span></div>
        </div>
        <svg id="${pid}-noi" width="100%" viewBox="0 0 480 185" preserveAspectRatio="xMidYMid meet"></svg>
      </div>
      <div class="card" style="--cc:${cfg.col}">
        <h3>Core FFO Per Share</h3>
        <div class="csub">FY2021–FY2025 · Primary REIT Valuation Input</div>
        <svg id="${pid}-ffo" width="100%" viewBox="0 0 270 168" preserveAspectRatio="xMidYMid meet"></svg>
      </div>
      <div class="card" style="--cc:${cfg.col}">
        <h3>Revenue Composition</h3>
        <div class="csub">FY2025 · Total ${cfg.rtot}</div>
        <div class="db">
          <svg id="${pid}-dnt" width="124" height="124" viewBox="0 0 124 124" style="flex-shrink:0"></svg>
          <div id="${pid}-dlg" class="dl"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- Section 4: Operational KPIs (4 cards) -->
  <div>
    <div class="sec-lbl"><span class="dot" style="--c:var(--amber)"></span>Operational KPIs</div>
    <div class="row" style="grid-template-columns:1fr 1fr 1.35fr 1fr;">
      <div class="card" style="--cc:var(--amber)">
        <h3>Same-Store Occupancy</h3><div class="csub">Year-End %, FY2021–FY2025</div>
        <div id="${pid}-occ" style="margin-top:4px"></div>
      </div>
      <div class="card" style="--cc:${cfg.col}">
        <h3>Property Count</h3><div class="csub">Owned / Operated, FY2021–FY2025</div>
        <div id="${pid}-str" class="sbar"></div>
      </div>
      <div class="card" style="--cc:var(--blue)">
        <h3>Margin Comparison</h3><div class="csub">FY2025 vs FY2024 · Key Profitability Metrics</div>
        <div id="${pid}-mar"></div>
      </div>
      <div class="card" style="--cc:var(--purple)">
        <h3>Dividend / Share</h3><div class="csub">Annual, FY2021–FY2025</div>
        <svg id="${pid}-div" width="100%" viewBox="0 0 210 138" preserveAspectRatio="xMidYMid meet"></svg>
      </div>
    </div>
  </div>

  <!-- Section 5: Financial Trends (3 line charts) -->
  <div>
    <div class="sec-lbl"><span class="dot" style="--c:var(--green)"></span>Financial Trends</div>
    <div class="row" style="grid-template-columns:repeat(3,1fr);">
      <div class="card" style="--cc:${cfg.col}">
        <h3>Total Revenue</h3><div class="csub">FY2021–FY2025 · Annual</div>
        <svg id="${pid}-rev" width="100%" viewBox="0 0 340 148" preserveAspectRatio="xMidYMid meet"></svg>
      </div>
      <div class="card" style="--cc:var(--amber)">
        <h3>${cfg.t2}</h3><div class="csub">FY2021–FY2025 · Annual</div>
        <svg id="${pid}-t2" width="100%" viewBox="0 0 340 148" preserveAspectRatio="xMidYMid meet"></svg>
      </div>
      <div class="card" style="--cc:var(--purple)">
        <h3>${cfg.t3}</h3><div class="csub">FY2021–FY2025 · Annual</div>
        <svg id="${pid}-t3" width="100%" viewBox="0 0 340 148" preserveAspectRatio="xMidYMid meet"></svg>
      </div>
    </div>
  </div>

  <!-- Footer -->
  <div class="footer">
    <span>Sources: ${cfg.src} · For informational purposes only — not investment advice.</span>
    <span style="white-space:nowrap;margin-left:16px">Compiled Apr 2026</span>
  </div>
  </div>`;
}
```

### buildDetail() Config Object

```javascript
buildDetail('exr', {
  name: 'Extra Space Storage',   // Full company name
  ticker: 'NYSE: EXR',
  col: '#7bc142',                // Company accent color
  rtot: '$3.38B',               // Revenue total for donut center label
  t2: 'Free Cash Flow',         // Title for middle trend chart
  t3: 'Net Income',             // Title for right trend chart
  logo: `data:image/png;base64,${EXR_B64}`,  // Embedded base64 logo
  ls: 'max-height:44px;border-radius:6px;',  // Logo inline style (optional)
  src: 'Extra Space Storage Inc. (EXR) SEC 10-K / Q4 2025 Earnings Release (Feb 19 2026)',
  rk: [...].join(''),   // REIT KPI cards HTML (use kp() helper)
  fk: [...].join(''),   // Financial KPI cards HTML (use kp() helper)
});
```

---

## kp() — KPI Card Helper

```javascript
function kp(l, v, b, d, n, kc) {
  return `<div class="kpi" style="--kc:${kc}">
    <div class="kl">${l}</div>
    <div class="kv">${v}</div>
    <div class="km">
      <span class="badge ${d}">${b}</span>
      ${n ? `<span class="kn">${n}</span>` : ''}
    </div>
  </div>`;
}
// kp(label, value, badge_text, badge_class, note, accent_color)
// badge_class: 'up' | 'dn' | 'neu'
```

**Examples:**
```javascript
kp('Core FFO / Share', '$8.21', '▲ 1.1% YoY', 'up', '5-yr: $6.91→$8.21', '#7bc142')
kp('SS Occupancy YE',  '92.6%', '▼ 70bps YoY', 'dn', 'Avg 2025: 93.7%', 'var(--purple)')
kp('Net Debt/EBITDA',  '4.8x',  'Leverage target', 'neu', '', 'var(--green)')
```

---

## init[TICKER]() Pattern — Full Example

```javascript
function initEXR() {
  const Y = ['FY21','FY22','FY23','FY24','FY25'];
  const col = '#7bc142';

  // 1. Build the page HTML
  buildDetail('exr', {
    name: 'Extra Space Storage', ticker: 'NYSE: EXR', col, rtot: '$3.38B',
    t2: 'Free Cash Flow', t3: 'Net Income',
    logo: `data:image/png;base64,${EXR_B64}`,
    ls: 'max-height:44px;border-radius:6px;',
    src: 'Extra Space Storage Inc. (EXR) SEC 10-K / Q4 2025 Earnings Release (Feb 19 2026)',
    rk: [
      kp('Core FFO / Share', '$8.21', '▲ 1.1% YoY', 'up', '5-yr: $6.91→$8.21', col),
      kp('Total FFO', '$1.753B', '▲ 4.5% YoY', 'up', '$7.90/diluted sh', 'var(--blue)'),
      kp('Same-Store NOI', '$1.885B', '▲ 0.1% YoY', 'up', '1,804-store pool', 'var(--amber)'),
      kp('SS Occupancy YE', '92.6%', '▼ 70bps YoY', 'dn', 'Avg 2025: 93.7%', 'var(--purple)'),
      kp('Dividend / Share', '$6.48', '$1.62/qtr', 'up', '5-yr CAGR +6.4%', 'var(--green)'),
    ].join(''),
    fk: [
      kp('Total Revenue', '$3.38B', '▲ 3.7% YoY', 'up', '', col),
      kp('Operating Margin', '41.8%', '▲ 120bps', 'up', '', 'var(--blue)'),
      kp('Free Cash Flow', '$1.29B', '38.1% margin', 'up', '', 'var(--amber)'),
      kp('Gross Margin', '72.8%', 'Sector leader', 'up', '', 'var(--green)'),
      kp('Net Income', '$974M', '▲ 14.1% YoY', 'up', '$4.59 EPS', 'var(--red)'),
    ].join(''),
  });

  // 2. Draw charts (all IDs follow pattern: pid-charttype)
  const REV = [1577,1924,2560,3257,3378]; // $M
  const FCF  = [648,820,967,1213,1287];
  const NI   = [828,861,803,855,974];
  const FFO  = [6.91,8.44,8.10,8.12,8.21];
  const DIV  = [4.75,5.75,6.00,6.48,6.48];
  const SS   = [899,1104,1253,1234,1885];  // same-store NOI $M
  const TOT  = [1168,1490,1610,1850,2090]; // total portfolio NOI $M
  const PCT  = [19.7,20.3,null,-1.5,0.1]; // SS NOI YoY % (null = skip)
  const OCC  = [95.3,94.2,92.5,93.3,92.6];
  const STR  = [1900,2100,3714,4011,4281]; // store count
  const MAR  = [
    {lbl:'Gross',     f25:72.8, f24:71.5},
    {lbl:'Operating', f25:41.8, f24:40.6},
    {lbl:'Net',       f25:28.8, f24:26.2},
    {lbl:'FCF',       f25:38.1, f24:37.2},
    {lbl:'NOI',       f25:61.9, f24:56.8},
  ];
  const fB = v => `$${(v/1000).toFixed(2)}B`;
  const fM = v => `$${Math.round(v)}M`;

  drawNOI('exr-noi', SS, TOT, PCT, Y, col);
  drawLine('exr-ffo', FFO, Y, col, 270, 168, v=>`$${v.toFixed(2)}`, 'FFO/sh');
  drawDonut('exr-dnt','exr-dlg', [
    {n:'Self-Storage Ops',   v:2895190000, c:col},
    {n:'Tenant Reinsurance', v:352876000,  c:'#4d8df5'},
    {n:'Mgmt Fees',          v:129476000,  c:'var(--amber)'},
  ], 3377542000, '$3.38B');
  drawOcc('exr-occ', Y, OCC);
  drawStores('exr-str', Y, STR, col);
  drawMargins('exr-mar', MAR, col);
  drawLine('exr-div', DIV, Y, 'var(--purple)', 210, 138, v=>`$${v.toFixed(2)}`, 'Div/sh');
  drawLine('exr-rev', REV, Y, col, 340, 148, fB, 'Revenue');
  drawLine('exr-t2',  FCF, Y, 'var(--amber)', 340, 148, fM, 'FCF');
  drawLine('exr-t3',  NI,  Y, 'var(--purple)', 340, 148, fM, 'Net Income');
}
```

---

## Company Card HTML Pattern (Landing Page)

```html
<div class="co-card" style="--cc:var(--exr)" onclick="showPage('exr')">
  <div class="co-logo-wrap">
    <img class="co-logo" src="data:image/png;base64,EXR_B64" alt="Extra Space Storage">
  </div>
  <div class="co-ticker">NYSE: EXR</div>
  <div class="co-name">Extra Space Storage</div>
  <div class="co-desc">Largest by store count. Merged with Life Storage 2023. 4,281 stores in 43 states.</div>
  <div class="co-stats">
    <div class="st"><div class="st-l">Revenue</div><div class="st-v">$3.38B</div><div class="st-s">▲ 3.7% YoY</div></div>
    <div class="st"><div class="st-l">Core FFO/sh</div><div class="st-v">$8.21</div><div class="st-s">▲ 1.1% YoY</div></div>
    <div class="st"><div class="st-l">Occupancy</div><div class="st-v">92.6%</div><div class="st-s">YE 2025</div></div>
    <div class="st"><div class="st-l">Stores</div><div class="st-v">4,281</div><div class="st-s">43 states</div></div>
  </div>
  <div class="co-btn">
    <span>View Dashboard</span>
    <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2">
      <path d="M3 8h10M9 4l4 4-4 4"/>
    </svg>
  </div>
</div>
```
