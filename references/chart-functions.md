# Chart Functions Reference

All charts are drawn with vanilla SVG via JavaScript. Copy these functions directly into the dashboard `<script>` block.

## Setup — SVG Utils

```javascript
const NS = 'http://www.w3.org/2000/svg';
function sEl(t, a) {
  const e = document.createElementNS(NS, t);
  for(const [k,v] of Object.entries(a)) e.setAttribute(k, v);
  return e;
}
function sTxt(s, x, y, txt, o = {}) {
  const t = sEl('text', {x, y, 'text-anchor': o.a || 'middle',
    fill: o.f || txtCol(), 'font-size': o.s || '7.5',
    ...(o.w ? {'font-weight': o.w} : {})});
  t.textContent = txt;
  s.appendChild(t);
}
```

## Theme-Aware Color Getters

```javascript
function gc(name) { return getComputedStyle(document.documentElement).getPropertyValue(name).trim(); }
function gridCol() { return gc('--chart-grid') || '#21242e'; }
function txtCol()  { return gc('--dim')         || '#5a6080'; }
function cardCol() { return gc('--card')         || '#15171f'; }
function surfCol() { return gc('--surf')         || '#111219'; }
```

---

## drawLine — Animated Line Chart with Area Fill

```javascript
/**
 * @param {string} id    - SVG element id
 * @param {number[]} data - Y values
 * @param {string[]} yrs  - X labels (e.g. ['FY21','FY22'...])
 * @param {string} color  - Accent color (hex or CSS var)
 * @param {number} VW     - SVG viewBox width
 * @param {number} VH     - SVG viewBox height
 * @param {function} fmt  - Value formatter, e.g. v => `$${(v/1000).toFixed(2)}B`
 * @param {string} lbl    - Tooltip label prefix
 */
function drawLine(id, data, yrs, color, VW, VH, fmt, lbl) {
  const s = document.getElementById(id); if(!s) return;
  const P = {t:14, r:10, b:24, l:40};
  const W = VW-P.l-P.r, H = VH-P.t-P.b;
  const mn = Math.min(...data)*.88, mx = Math.max(...data)*1.1;
  const xs = yrs.map((_,i) => P.l + (i/(yrs.length-1))*W);
  const ys = data.map(v => P.t + (1-(v-mn)/(mx-mn))*H);

  // Grid lines + axis labels
  for(let i=0; i<4; i++) {
    const yg = P.t+(i/3)*H, v = mx-(i/3)*(mx-mn);
    s.appendChild(sEl('line', {x1:P.l, y1:yg, x2:P.l+W, y2:yg, stroke:gridCol(), 'stroke-dasharray':'3,4', 'stroke-width':'1'}));
    sTxt(s, P.l-4, yg+3, fmt(v), {a:'end', f:txtCol(), s:'6.5'});
  }

  // Gradient area fill
  const gi = 'g'+id.replace(/\W/g,'');
  const df = sEl('defs',{}); const gr = sEl('linearGradient',{id:gi,x1:'0',y1:'0',x2:'0',y2:'1'});
  [sEl('stop',{offset:'0%','stop-color':color,'stop-opacity':'0.18'}),
   sEl('stop',{offset:'100%','stop-color':color,'stop-opacity':'0'})].forEach(x=>gr.append(x));
  df.append(gr); s.append(df);
  let a = `M${xs[0]},${ys[0]}`;
  xs.forEach((_,i) => { if(i>0) a += ` L${xs[i]},${ys[i]}`; });
  a += ` L${xs[xs.length-1]},${P.t+H} L${xs[0]},${P.t+H} Z`;
  s.append(sEl('path', {d:a, fill:`url(#${gi})`}));

  // Line path with draw-on animation
  let d = `M${xs[0]},${ys[0]}`;
  xs.forEach((_,i) => { if(i>0) d += ` L${xs[i]},${ys[i]}`; });
  const lp = sEl('path', {d, fill:'none', stroke:color, 'stroke-width':'2.2', 'stroke-linejoin':'round', 'stroke-linecap':'round'});
  s.append(lp);
  const ln = lp.getTotalLength ? lp.getTotalLength() : 800;
  lp.style.strokeDasharray = ln; lp.style.strokeDashoffset = ln;
  lp.style.transition = 'stroke-dashoffset 1.3s cubic-bezier(.16,1,.3,1)';
  setTimeout(() => lp.style.strokeDashoffset = 0, 120);

  // Data point dots + labels
  xs.forEach((x,i) => {
    const c = sEl('circle', {cx:x, cy:ys[i], r:'3.5',
      fill: i===yrs.length-1 ? color : cardCol(), stroke:color, 'stroke-width':'2'});
    c.style.cursor = 'pointer';
    c.addEventListener('mouseenter', e => showTip(e, `<strong>${yrs[i]}</strong>${lbl}: ${fmt(data[i])}`));
    c.addEventListener('mouseleave', hideTip);
    s.append(c);
    sTxt(s, x, P.t+H+13, yrs[i], {f:txtCol(), s:'6.5'});
    if(i===yrs.length-1 || i===0) sTxt(s, x, ys[i]-7, fmt(data[i]), {f:color, s:'7', w:'600'});
  });
}
```

**Usage examples:**
```javascript
const fB = v => `$${(v/1000).toFixed(2)}B`;
const fM = v => `$${Math.round(v)}M`;

drawLine('exr-ffo', [6.91,8.44,8.10,8.12,8.21], Y, '#7bc142', 270, 168, v=>`$${v.toFixed(2)}`, 'FFO/sh');
drawLine('exr-rev', [1577,1924,2560,3257,3378], Y, '#7bc142', 340, 148, fB, 'Revenue');
drawLine('exr-div', [4.75,5.75,6.00,6.48,6.48], Y, 'var(--purple)', 210, 138, v=>`$${v.toFixed(2)}`, 'Div/sh');
```

---

## drawNOI — Dual-Line NOI Chart with YoY % Bar Overlay

```javascript
/**
 * Draws: same-store NOI (solid line + fill), total portfolio NOI (dashed blue line),
 * and YoY % change bars (amber positive / red negative)
 *
 * @param {string} svgId
 * @param {number[]} ss    - same-store NOI values ($M)
 * @param {number[]} tot   - total portfolio NOI values ($M)
 * @param {(number|null)[]} pcts - SS NOI YoY % (null = skip bar, e.g. merger year)
 * @param {string[]} yrs
 * @param {string} col     - company accent color
 */
function drawNOI(svgId, ss, tot, pcts, yrs, col) {
  const s = document.getElementById(svgId); if(!s) return;
  const P = {t:10, r:46, b:24, l:46};
  const W = 480-P.l-P.r, H = 185-P.t-P.b;
  const mx = Math.max(...ss, ...tot) * 1.12;
  const nY = v => P.t + (1-v/mx)*H;
  const xs = yrs.map((_,i) => P.l + (i/(yrs.length-1))*W);

  // Grid
  for(let i=0; i<=4; i++) {
    const yg = P.t+(i/4)*H, v = mx*(1-i/4);
    s.appendChild(sEl('line', {x1:P.l, y1:yg, x2:P.l+W, y2:yg, stroke:gridCol(), 'stroke-dasharray':'3,4', 'stroke-width':'1'}));
    const lb = v>=1000 ? `$${(v/1000).toFixed(1)}B` : `$${Math.round(v)}M`;
    sTxt(s, P.l-4, yg+3, lb, {a:'end', f:txtCol(), s:'6.5'});
  }

  // YoY % bars
  const pH = H*.28, pM = 25;
  yrs.forEach((yr, i) => {
    const p = pcts[i]; if(p === null) return;
    const bW=22, bH=(Math.abs(p)/pM)*pH;
    const by = p>=0 ? nY(0)-bH : nY(0);
    const r2 = sEl('rect', {x:xs[i]-bW/2, y:Math.min(nY(0),by), width:bW, height:Math.max(bH,1),
      fill: p>=0 ? `color-mix(in srgb,${col} 22%,transparent)` : 'rgba(245,96,96,.18)', rx:'2'});
    r2.style.cursor = 'pointer';
    r2.addEventListener('mouseenter', e => showTip(e, `<strong>${yr}</strong>SS NOI YoY: ${p>0?'+':''}${p}%`));
    r2.addEventListener('mouseleave', hideTip);
    s.append(r2);
    sTxt(s, xs[i], p>=0?(nY(0)-bH-3):(nY(0)+bH+8), `${p>0?'+':''}${p}%`, {f:p>=0?col:'#f56060', s:'6', w:'600'});
  });

  // Zero line
  s.appendChild(sEl('line', {x1:P.l, y1:nY(0), x2:P.l+W, y2:nY(0), stroke:gc('--chart-zero')||'#2a2e3d', 'stroke-width':'1'}));

  // Total NOI — dashed blue line
  let td = `M${xs[0]},${nY(tot[0])}`;
  xs.forEach((_,i) => { if(i>0) td += ` L${xs[i]},${nY(tot[i])}`; });
  s.append(sEl('path', {d:td, fill:'none', stroke:'#4d8df5', 'stroke-width':'1.5', 'stroke-dasharray':'4,3'}));
  xs.forEach((x,i) => {
    const c = sEl('circle', {cx:x, cy:nY(tot[i]), r:'2.5', fill:cardCol(), stroke:'#4d8df5', 'stroke-width':'1.5'});
    c.style.cursor = 'pointer';
    c.addEventListener('mouseenter', e => showTip(e, `<strong>${yrs[i]}</strong>Total NOI: ${tot[i]>=1000?'$'+(tot[i]/1000).toFixed(2)+'B':'$'+tot[i]+'M'}`));
    c.addEventListener('mouseleave', hideTip);
    s.append(c);
  });

  // SS NOI — solid line with fill
  const dfs = sEl('defs',{}); const gi = 'gnoi'+svgId.replace(/\W/g,'');
  const gr = sEl('linearGradient',{id:gi,x1:'0',y1:'0',x2:'0',y2:'1'});
  [sEl('stop',{offset:'0%','stop-color':col,'stop-opacity':'0.18'}),
   sEl('stop',{offset:'100%','stop-color':col,'stop-opacity':'0'})].forEach(x=>gr.append(x));
  dfs.append(gr); s.append(dfs);
  let ar = `M${xs[0]},${nY(ss[0])}`;
  xs.forEach((_,i) => { if(i>0) ar += ` L${xs[i]},${nY(ss[i])}`; });
  ar += ` L${xs[xs.length-1]},${P.t+H} L${xs[0]},${P.t+H} Z`;
  s.append(sEl('path', {d:ar, fill:`url(#${gi})`}));
  let nd = `M${xs[0]},${nY(ss[0])}`;
  xs.forEach((_,i) => { if(i>0) nd += ` L${xs[i]},${nY(ss[i])}`; });
  const nl = sEl('path', {d:nd, fill:'none', stroke:col, 'stroke-width':'2.2', 'stroke-linejoin':'round', 'stroke-linecap':'round'});
  s.append(nl);
  const ln = nl.getTotalLength ? nl.getTotalLength() : 500;
  nl.style.strokeDasharray = ln; nl.style.strokeDashoffset = ln;
  nl.style.transition = 'stroke-dashoffset 1.3s cubic-bezier(.16,1,.3,1)';
  setTimeout(() => nl.style.strokeDashoffset = 0, 120);
  xs.forEach((x,i) => {
    const c = sEl('circle', {cx:x, cy:nY(ss[i]), r:'4', fill:i===yrs.length-1?col:cardCol(), stroke:col, 'stroke-width':'2'});
    c.style.cursor = 'pointer';
    c.addEventListener('mouseenter', e => showTip(e, `<strong>${yrs[i]}</strong>SS NOI: ${ss[i]>=1000?'$'+(ss[i]/1000).toFixed(2)+'B':'$'+ss[i]+'M'}`));
    c.addEventListener('mouseleave', hideTip);
    s.append(c);
    sTxt(s, x, P.t+H+13, yrs[i], {f:txtCol(), s:'6.5'});
  });
}
```

---

## drawDonut — Revenue Donut Chart

```javascript
/**
 * @param {string} si   - SVG element id
 * @param {string} li   - Legend div element id
 * @param {{n:string, v:number, c:string}[]} segs - segments (name, value in $, color)
 * @param {number} tot  - total value (sum of segs)
 * @param {string} totLbl - center label text (e.g. '$3.38B')
 */
function drawDonut(si, li, segs, tot, totLbl) {
  const s = document.getElementById(si); if(!s) return;
  const cx=62, cy=62, r=52, ir=30; let ang=-Math.PI/2;
  segs.forEach(sg => {
    const sw=(sg.v/tot)*2*Math.PI, x1=cx+r*Math.cos(ang), y1=cy+r*Math.sin(ang),
          x2=cx+r*Math.cos(ang+sw), y2=cy+r*Math.sin(ang+sw),
          xi1=cx+ir*Math.cos(ang), yi1=cy+ir*Math.sin(ang),
          xi2=cx+ir*Math.cos(ang+sw), yi2=cy+ir*Math.sin(ang+sw), lg=sw>Math.PI?1:0;
    const p = sEl('path', {d:`M${x1},${y1} A${r},${r},0,${lg},1,${x2},${y2} L${xi2},${yi2} A${ir},${ir},0,${lg},0,${xi1},${yi1} Z`,
      fill:sg.c, stroke:gc('--bg')||'#09090f', 'stroke-width':'2'});
    p.style.cursor='pointer'; p.style.transition='opacity .15s';
    p.addEventListener('mouseenter', e => { p.setAttribute('opacity','.75'); showTip(e,`<strong>${sg.n}</strong>$${(sg.v/1e6).toFixed(0)}M · ${((sg.v/tot)*100).toFixed(1)}%`); });
    p.addEventListener('mouseleave', () => { p.setAttribute('opacity','1'); hideTip(); });
    s.append(p); ang+=sw;
  });
  const t1=sEl('text',{x:cx,y:cy-1,'text-anchor':'middle',fill:gc('--text')||'#e6e8f0','font-size':'10','font-weight':'700','font-family':"'Syne',sans-serif"});
  t1.textContent=totLbl;
  const t2=sEl('text',{x:cx,y:cx+10,'text-anchor':'middle',fill:gc('--sub')||'#9399b2','font-size':'7'});
  t2.textContent='Revenue'; s.append(t1,t2);
  const lg2=document.getElementById(li); if(!lg2) return;
  segs.forEach(sg => {
    const pct=((sg.v/tot)*100).toFixed(1);
    lg2.innerHTML += `<div class="li"><div class="lid" style="background:${sg.c}"></div><div class="lin">${sg.n}</div><div><span class="liv">$${(sg.v/1e6).toFixed(0)}M</span><span class="lip">${pct}%</span></div></div>`;
  });
}
```

---

## drawOcc — Occupancy Horizontal Bar Chart

```javascript
function drawOcc(elId, yrs, data) {
  const el = document.getElementById(elId); if(!el) return;
  const mx = 97;
  yrs.forEach((yr,i) => {
    const p=data[i], w=(p/mx*100).toFixed(1), prev=i>0?data[i-1]:null,
          d=prev?(p-prev).toFixed(1):null, up=d>=0;
    const c = p>=94?'var(--green)':p>=90?'var(--amber)':p>=85?'#f5a623':'var(--red)';
    el.innerHTML += `<div class="occ-row">
      <div class="occ-yr">${yr}</div>
      <div class="occ-t"><div class="occ-f" style="width:${w}%;background:${c};"><span class="occ-p">${p}%</span></div></div>
      ${d!==null?`<div class="occ-d" style="color:${up?'var(--green)':'var(--red)'}">${up?'▲':'▼'}${Math.abs(d)}pp</div>`:'<div class="occ-d"></div>'}
    </div>`;
  });
}
```

---

## drawStores — Vertical Bar Chart for Store/Facility Count

```javascript
function drawStores(elId, yrs, data, col) {
  const el = document.getElementById(elId); if(!el) return;
  const mx = Math.max(...data);
  data.forEach((s,i) => {
    const h = Math.round((s/mx)*78);
    el.innerHTML += `<div class="sc">
      <div class="sv">${s>=1000?(s/1000).toFixed(1)+'K':s}</div>
      <div class="sb" style="height:${h}px;background:${col};opacity:${.42+i*.13}"
        onmouseenter="showTip(event,'<strong>${yrs[i]}</strong>${s.toLocaleString()} facilities')"
        onmouseleave="hideTip()"></div>
      <div class="sy">${yrs[i]}</div>
    </div>`;
  });
}
```

---

## drawMargins — Comparative Bar Chart (FY25 vs FY24)

```javascript
/**
 * @param {string} elId
 * @param {{lbl:string, f25:number, f24:number}[]} margins
 * @param {string} col - company accent color
 */
function drawMargins(elId, margins, col) {
  const el = document.getElementById(elId); if(!el) return;
  const mx = 85;
  margins.forEach(m => {
    const w5=(m.f25/mx*100).toFixed(1), w4=(m.f24/mx*100).toFixed(1);
    el.innerHTML += `<div style="margin-bottom:11px">
      <div style="display:flex;justify-content:space-between;margin-bottom:5px">
        <span style="font-size:9px;color:var(--sub)">${m.lbl}</span>
        <span style="font-size:7.5px;color:var(--dim)">FY24: <b style="color:var(--text)">${m.f24}%</b></span>
      </div>
      <div class="bgr"><div class="blb" style="color:${col}">FY25</div>
        <div class="btr"><div class="bfr" style="width:${w5}%;background:${col}"></div></div>
        <div class="bnr" style="color:${col}">${m.f25}%</div></div>
      <div class="bgr"><div class="blb">FY24</div>
        <div class="btr"><div class="bfr" style="width:${w4}%;background:var(--border2)"></div></div>
        <div class="bnr" style="color:var(--sub)">${m.f24}%</div></div>
    </div>`;
  });
}
```
