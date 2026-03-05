# Date Filter Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add interactive date filtering (calendar grid + heatmap, drag-to-select) so all dashboard charts reflect only the selected dates.

**Architecture:** Add a collapsible panel between header and KPI cards. Two side-by-side date selector views (calendar grid + GitHub heatmap) share a single `selectedDates: Set<string>` state. All existing chart/KPI/table rendering is refactored into named functions that accept filtered data, and a `rebuildAll()` orchestrator re-renders everything on selection change.

**Tech Stack:** Vanilla JS (pointer events for drag), CSS grid, Chart.js 4.x (existing). Zero new dependencies.

**File:** All changes are in `generate.sh` — Part 1 (HTML/CSS, single-quoted heredoc) and Part 3 (JS, single-quoted heredoc). Part 2 (data injection) is unchanged.

---

### Task 1: Refactor chart rendering into rebuildable functions

**Why:** Currently each chart is an IIFE that runs once. We need named functions that accept filtered data, so we can re-invoke them when the date filter changes.

**Files:**
- Modify: `generate.sh:192-512` (Part 3 JS)

**Step 1: Replace IIFEs with named functions and add global chart tracking**

Replace lines 192-512 with the following structure. Keep all existing chart config/options identical — only wrap in functions that accept data parameters and store chart instances for later `.destroy()`.

```js
// ── Global state ────────────────────────────────────────────────
const daily = fillDates(DAILY_DATA.daily);
const allDailyRaw = DAILY_DATA.daily; // unfiltered, with-data-only days
const allSessions = SESSION_DATA.sessions;
const selectedDates = new Set(); // empty = "all selected"
let isTokenPercent = false;

// Chart instances for destroy-on-rebuild
const charts = {};

// ── Filtering ───────────────────────────────────────────────────
function getFilteredDaily() {
  if (!selectedDates.size) return daily;
  return daily.filter(d => selectedDates.has(d.date));
}

function getFilteredDailyRaw() {
  if (!selectedDates.size) return allDailyRaw;
  return allDailyRaw.filter(d => selectedDates.has(d.date));
}

function getFilteredSessions() {
  if (!selectedDates.size) return allSessions;
  return allSessions.filter(s => s.lastActivity && selectedDates.has(s.lastActivity));
}

// ── Render: Meta info ───────────────────────────────────────────
function renderMeta() {
  const fd = getFilteredDaily();
  const dateRange = fd.length
    ? `${fd[0].date} ~ ${fd[fd.length - 1].date}（${fd.length} 天）`
    : '';
  const raw = getFilteredDailyRaw();
  document.getElementById('meta').textContent =
    `生成于 ${GENERATED_AT}　|　数据范围：${dateRange}　|　${raw.length} 个活跃天`;
}

// ── Render: KPI Cards ───────────────────────────────────────────
function renderKPIs() {
  const raw = getFilteredDailyRaw();
  const totalCost = raw.reduce((s, d) => s + d.totalCost, 0);
  const totalTok  = raw.reduce((s, d) => s + d.totalTokens, 0);
  const days      = raw.length;
  const avgCost   = days ? totalCost / days : 0;

  const mc = {};
  raw.forEach(d => d.modelBreakdowns.forEach(m => {
    const n = normalizeModelName(m.modelName);
    mc[n] = (mc[n] || 0) + m.cost;
  }));
  const topModel = Object.entries(mc).sort((a, b) => b[1] - a[1]);
  const topName  = topModel.length ? topModel[0][0] : '-';
  const topPct   = topModel.length && totalCost ? (topModel[0][1] / totalCost * 100).toFixed(1) : 0;

  // Count unique months from filtered data
  const months = new Set(raw.map(d => d.date.slice(0, 7)));

  const cards = [
    { label: '总花费',     value: fmtCost(totalCost),  sub: `${months.size} 个月` },
    { label: '总 Token',   value: fmtTokens(totalTok), sub: `${totalTok.toLocaleString()} tokens` },
    { label: '日均花费',   value: fmtCost(avgCost),    sub: `${days} 个活跃天` },
    { label: '最常用模型', value: topName,              sub: `占总费用 ${topPct}%` },
  ];
  const grid = document.getElementById('kpi-grid');
  grid.innerHTML = cards.map(c => `
    <div class="kpi-card">
      <div class="kpi-label">${c.label}</div>
      <div class="kpi-value">${c.value}</div>
      <div class="kpi-sub">${c.sub}</div>
    </div>`).join('');
}

// ── Render: Daily Cost Trend ────────────────────────────────────
function renderDailyCost() {
  if (charts.dailyCost) charts.dailyCost.destroy();
  const fd = getFilteredDaily();
  const labels = fd.map(d => shortDate(d.date));
  const costs  = fd.map(d => d.totalCost);
  const ma7    = movingAvg(costs, 7);

  charts.dailyCost = new Chart(document.getElementById('dailyCostChart'), {
    type: 'bar',
    data: {
      labels,
      datasets: [
        {
          type: 'bar', label: '每日花费 ($)',
          data: costs,
          backgroundColor: 'rgba(99,102,241,0.7)',
          borderRadius: 3,
          order: 2,
        },
        {
          type: 'line', label: '7 日移动平均',
          data: ma7,
          borderColor: '#f59e0b',
          backgroundColor: 'rgba(245,158,11,0.1)',
          borderWidth: 2,
          pointRadius: 0,
          pointHitRadius: 8,
          tension: 0.4,
          fill: false,
          order: 1,
        }
      ]
    },
    options: {
      responsive: true, maintainAspectRatio: true, aspectRatio: 2.8,
      interaction: { mode: 'index', intersect: false },
      plugins: {
        tooltip: {
          callbacks: {
            title: (items) => fd[items[0].dataIndex].date,
            label: (ctx) => ctx.dataset.label + ': $' + ctx.parsed.y.toFixed(2)
          }
        },
        legend: { labels: { usePointStyle: true, pointStyle: 'rectRounded' } }
      },
      scales: {
        x: { grid: { display: false }, ticks: { maxRotation: 0, autoSkip: true, maxTicksLimit: 20 } },
        y: { beginAtZero: true, ticks: { callback: v => '$' + v } }
      }
    }
  });
}

// ── Render: Daily Token Usage ───────────────────────────────────
function renderDailyTokens() {
  if (charts.dailyTokens) charts.dailyTokens.destroy();
  const fd = getFilteredDaily();
  const labels = fd.map(d => shortDate(d.date));
  const keys = ['inputTokens','outputTokens','cacheCreationTokens','cacheReadTokens'];
  const names = ['Input','Output','Cache Creation','Cache Read'];
  const colors = ['#6366f1','#22c55e','#f59e0b','#8b5cf6'];

  const absData = keys.map(k => fd.map(d => d[k]));
  const pctData = keys.map(k => fd.map(d => {
    const total = keys.reduce((s, kk) => s + d[kk], 0);
    return total ? d[k] / total * 100 : 0;
  }));

  charts.dailyTokens = new Chart(document.getElementById('dailyTokenChart'), {
    type: 'bar',
    data: {
      labels,
      datasets: keys.map((k, i) => ({
        label: names[i],
        data: isTokenPercent ? pctData[i] : absData[i],
        backgroundColor: colors[i],
        borderRadius: 0,
      }))
    },
    options: {
      responsive: true, maintainAspectRatio: true, aspectRatio: 2,
      interaction: { mode: 'index', intersect: false },
      plugins: {
        tooltip: {
          callbacks: {
            title: (items) => fd[items[0].dataIndex].date,
            label: (ctx) => isTokenPercent
              ? ctx.dataset.label + ': ' + ctx.parsed.y.toFixed(1) + '%'
              : ctx.dataset.label + ': ' + fmtTokens(ctx.parsed.y)
          }
        },
        legend: { labels: { usePointStyle: true, pointStyle: 'rectRounded', boxWidth: 10 } }
      },
      scales: {
        x: { stacked: true, grid: { display: false }, ticks: { maxRotation: 0, autoSkip: true, maxTicksLimit: 15 } },
        y: {
          stacked: true, beginAtZero: true,
          max: isTokenPercent ? 100 : undefined,
          ticks: { callback: v => isTokenPercent ? v + '%' : fmtTokens(v) }
        }
      }
    }
  });
}

// ── Render: Model Cost Donut ────────────────────────────────────
const centerTextPlugin = {
  id: 'donutCenter',
  afterDraw(chart) {
    if (chart.config.type !== 'doughnut') return;
    const { ctx } = chart;
    const { left, right, top, bottom } = chart.chartArea;
    const cx = (left + right) / 2;
    const cy = (top + bottom) / 2;
    ctx.save();
    ctx.font = 'bold 22px -apple-system, sans-serif';
    ctx.fillStyle = '#f1f5f9';
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.fillText('$' + chart._donutTotal.toFixed(0), cx, cy - 8);
    ctx.font = '12px -apple-system, sans-serif';
    ctx.fillStyle = '#64748b';
    ctx.fillText('总花费', cx, cy + 14);
    ctx.restore();
  }
};

function renderModelDonut() {
  if (charts.modelDonut) charts.modelDonut.destroy();
  const raw = getFilteredDailyRaw();
  const mc = {};
  raw.forEach(d => d.modelBreakdowns.forEach(m => {
    const n = normalizeModelName(m.modelName);
    mc[n] = (mc[n] || 0) + m.cost;
  }));
  const sorted = Object.entries(mc).filter(e => e[1] > 0).sort((a, b) => b[1] - a[1]);
  const labels = sorted.map(e => e[0]);
  const data   = sorted.map(e => e[1]);
  const total  = data.reduce((a, b) => a + b, 0);
  const bgColors = labels.map(l => modelColor(l));

  charts.modelDonut = new Chart(document.getElementById('modelDonutChart'), {
    type: 'doughnut',
    data: {
      labels,
      datasets: [{ data, backgroundColor: bgColors, borderWidth: 0, hoverOffset: 6 }]
    },
    options: {
      responsive: true, cutout: '62%',
      plugins: {
        legend: {
          position: 'bottom',
          labels: { padding: 14, usePointStyle: true, pointStyle: 'circle', font: { size: 12 } }
        },
        tooltip: {
          callbacks: {
            label: (ctx) => {
              const v = ctx.parsed;
              return ` ${ctx.label}: $${v.toFixed(2)} (${(v / total * 100).toFixed(1)}%)`;
            }
          }
        }
      }
    },
    plugins: [centerTextPlugin]
  });
  charts.modelDonut._donutTotal = total;
}

// ── Render: Monthly Comparison ──────────────────────────────────
function renderMonthly() {
  if (charts.monthly) charts.monthly.destroy();
  // Re-aggregate monthly from filtered daily data
  const raw = getFilteredDailyRaw();
  const agg = {};
  raw.forEach(d => {
    const m = d.date.slice(0, 7);
    if (!agg[m]) agg[m] = { month: m, totalCost: 0, totalTokens: 0 };
    agg[m].totalCost += d.totalCost;
    agg[m].totalTokens += d.totalTokens;
  });
  const monthly = Object.values(agg).sort((a, b) => a.month.localeCompare(b.month));
  const labels = monthly.map(m => m.month);
  const costs  = monthly.map(m => m.totalCost);
  const tokens = monthly.map(m => m.totalTokens);

  charts.monthly = new Chart(document.getElementById('monthlyChart'), {
    type: 'bar',
    data: {
      labels,
      datasets: [
        {
          label: '费用 ($)',
          data: costs,
          backgroundColor: 'rgba(99,102,241,0.75)',
          borderRadius: 4, yAxisID: 'y', barPercentage: 0.5,
        },
        {
          label: 'Token 用量',
          data: tokens,
          backgroundColor: 'rgba(34,197,94,0.65)',
          borderRadius: 4, yAxisID: 'y1', barPercentage: 0.5,
        }
      ]
    },
    options: {
      responsive: true, aspectRatio: 3,
      interaction: { mode: 'index', intersect: false },
      plugins: {
        tooltip: {
          callbacks: {
            label: (ctx) => ctx.dataset.yAxisID === 'y'
              ? '费用: $' + ctx.parsed.y.toFixed(2)
              : 'Tokens: ' + fmtTokens(ctx.parsed.y)
          }
        },
        legend: { labels: { usePointStyle: true, pointStyle: 'rectRounded' } }
      },
      scales: {
        x: { grid: { display: false } },
        y:  { position: 'left',  beginAtZero: true, title: { display: true, text: '费用 ($)', color: '#6366f1' }, ticks: { color: '#6366f1', callback: v => '$' + v } },
        y1: { position: 'right', beginAtZero: true, title: { display: true, text: 'Tokens',   color: '#22c55e' }, ticks: { color: '#22c55e', callback: v => fmtTokens(v) }, grid: { drawOnChartArea: false } }
      }
    }
  });
}

// ── Render: Top 20 Sessions ─────────────────────────────────────
function renderSessions() {
  const filtered = getFilteredSessions().slice().sort((a, b) => b.totalCost - a.totalCost).slice(0, 20);
  const table = document.getElementById('sessionsTable');
  const maxCost = filtered.length ? filtered[0].totalCost : 1;
  const totalAllCost = getFilteredSessions().reduce((s, d) => s + d.totalCost, 0);

  let html = `<thead><tr>
    <th>#</th><th>项目</th><th>费用</th><th>费用占比</th>
    <th>总 Token</th><th>最近活跃</th><th>模型</th>
  </tr></thead><tbody>`;

  filtered.forEach((s, i) => {
    const pct = totalAllCost ? (s.totalCost / totalAllCost * 100).toFixed(1) : '0.0';
    const models = [...new Set((s.modelsUsed || []).map(normalizeModelName))];
    const badges = models.map(m =>
      `<span class="model-badge" style="background:${modelColor(m)}22;color:${modelColor(m)};border:1px solid ${modelColor(m)}44">${m}</span>`
    ).join('');
    const barW = (s.totalCost / maxCost * 100).toFixed(1);
    html += `<tr>
      <td>${i + 1}</td>
      <td class="project" title="${s.sessionId}">${extractProjectName(s.sessionId)}</td>
      <td class="cost">${fmtCost(s.totalCost)}</td>
      <td>
        <div style="display:flex;align-items:center;gap:8px">
          <div style="flex:1;height:6px;background:#252836;border-radius:3px;min-width:60px">
            <div style="width:${barW}%;height:100%;background:#6366f1;border-radius:3px"></div>
          </div>
          <span style="color:#94a3b8;font-size:12px;min-width:40px;text-align:right">${pct}%</span>
        </div>
      </td>
      <td class="tokens">${fmtTokens(s.totalTokens)}</td>
      <td class="date-cell">${s.lastActivity || '-'}</td>
      <td>${badges}</td>
    </tr>`;
  });
  html += '</tbody>';
  table.innerHTML = html;
}

// ── Rebuild All ─────────────────────────────────────────────────
function rebuildAll() {
  renderMeta();
  renderKPIs();
  renderDailyCost();
  renderDailyTokens();
  renderModelDonut();
  renderMonthly();
  renderSessions();
  updateSummaryBar();
}

// Token toggle (re-attach after initial render)
document.getElementById('tokenToggle').addEventListener('click', function() {
  isTokenPercent = !isTokenPercent;
  this.textContent = isTokenPercent ? '切换绝对值' : '切换百分比';
  renderDailyTokens();
});

// Initial render
rebuildAll();
```

**Step 2: Verify refactor doesn't break existing behavior**

Run: `bash generate.sh`
Expected: Dashboard opens in browser with identical appearance to before. All 6 panels render correctly. Token toggle still works.

**Step 3: Commit**

```bash
git add generate.sh
git commit -m "refactor: extract chart rendering into rebuildable named functions

Prepare for date filter feature by making all charts re-renderable
with filtered data. No visual changes."
```

---

### Task 2: Add date selector HTML structure + CSS

**Files:**
- Modify: `generate.sh:27-57` (Part 1 CSS) — append new styles
- Modify: `generate.sh:65-66` (Part 1 HTML) — insert date selector between header and KPI grid

**Step 1: Add CSS for date selector components**

Append these styles before the closing `</style>` tag (before line 58):

```css
/* ── Date Selector ─────────────────────────────────────────── */
.date-selector{margin-bottom:24px}
.ds-summary{background:#1a1d29;border-radius:12px;padding:14px 24px;border:1px solid #2a2d3a;display:flex;align-items:center;gap:12px;flex-wrap:wrap}
.ds-summary .ds-info{font-size:13px;color:#94a3b8;font-weight:500;min-width:120px}
.ds-summary .ds-info strong{color:#f1f5f9}
.ds-presets{display:flex;gap:6px;flex-wrap:wrap;flex:1}
.ds-preset{background:#252836;color:#94a3b8;border:1px solid #3a3d4a;padding:4px 12px;border-radius:6px;font-size:12px;cursor:pointer;transition:all .2s;font-family:inherit}
.ds-preset:hover{background:#3a3d4a;color:#e2e8f0}
.ds-preset.active{background:#6366f1;color:#fff;border-color:#6366f1}
.ds-toggle{background:none;border:1px solid #3a3d4a;color:#64748b;padding:4px 12px;border-radius:6px;font-size:12px;cursor:pointer;font-family:inherit;margin-left:auto;transition:all .2s}
.ds-toggle:hover{color:#e2e8f0;border-color:#4a4d5a}
.ds-panel{overflow:hidden;max-height:0;transition:max-height .3s ease;border-radius:0 0 12px 12px}
.ds-panel.open{max-height:800px}
.ds-panel-inner{display:grid;grid-template-columns:1fr 1fr;gap:20px;padding:20px 24px;background:#1a1d29;border:1px solid #2a2d3a;border-top:none;border-radius:0 0 12px 12px}
.ds-section-title{font-size:12px;color:#64748b;text-transform:uppercase;letter-spacing:.06em;margin-bottom:12px;font-weight:500}

/* Calendar Grid */
.cal-grid{display:flex;flex-wrap:wrap;gap:16px}
.cal-month{min-width:200px}
.cal-month-title{font-size:12px;color:#94a3b8;font-weight:600;margin-bottom:6px;text-align:center}
.cal-weekdays{display:grid;grid-template-columns:repeat(7,1fr);gap:2px;margin-bottom:4px}
.cal-weekdays span{font-size:10px;color:#475569;text-align:center;font-weight:500}
.cal-days{display:grid;grid-template-columns:repeat(7,1fr);gap:2px}
.cal-day{width:100%;aspect-ratio:1;display:flex;align-items:center;justify-content:center;font-size:11px;border-radius:4px;cursor:pointer;transition:all .15s;color:#94a3b8;background:#13151e;user-select:none}
.cal-day:hover{background:#252836}
.cal-day.has-data{color:#cbd5e1;background:#1e2130}
.cal-day.selected{background:#6366f1;color:#fff}
.cal-day.no-data{color:#2a2d3a;cursor:default;background:transparent}
.cal-day.empty{visibility:hidden}

/* Heatmap */
.heatmap-wrap{overflow-x:auto}
.heatmap{display:flex;gap:2px}
.heatmap-col{display:flex;flex-direction:column;gap:2px}
.heatmap-cell{width:14px;height:14px;border-radius:2px;cursor:pointer;transition:all .15s;user-select:none}
.heatmap-cell:hover{outline:1px solid #94a3b8}
.heatmap-cell.selected{outline:2px solid #f1f5f9}
.heatmap-cell.no-data{cursor:default}
.heatmap-labels{display:flex;flex-direction:column;gap:2px;margin-right:4px;justify-content:flex-start}
.heatmap-labels span{height:14px;font-size:9px;color:#475569;display:flex;align-items:center}
.heatmap-legend{display:flex;align-items:center;gap:4px;margin-top:8px;font-size:10px;color:#475569}
.heatmap-legend-cell{width:12px;height:12px;border-radius:2px}
.heatmap-months{display:flex;gap:2px;margin-bottom:4px;margin-left:24px}
.heatmap-months span{font-size:9px;color:#475569}

/* Drag visual feedback */
.cal-day.drag-hover{outline:2px solid #818cf8}
.heatmap-cell.drag-hover{outline:2px solid #818cf8}

@media(max-width:1024px){.ds-panel-inner{grid-template-columns:1fr}}
```

**Step 2: Add HTML structure for date selector**

Insert between `</header>` and `<div class="kpi-grid">` (between lines 65-66):

```html
  <div class="date-selector">
    <div class="ds-summary">
      <span class="ds-info" id="ds-info">已选 <strong>全部</strong> 天</span>
      <div class="ds-presets">
        <button class="ds-preset active" data-preset="all">全部</button>
        <button class="ds-preset" data-preset="7d">最近 7 天</button>
        <button class="ds-preset" data-preset="30d">最近 30 天</button>
        <button class="ds-preset" data-preset="month">本月</button>
        <button class="ds-preset" data-preset="lastmonth">上月</button>
      </div>
      <button class="ds-toggle" id="ds-toggle">展开选择器 ▼</button>
    </div>
    <div class="ds-panel" id="ds-panel">
      <div class="ds-panel-inner">
        <div>
          <div class="ds-section-title">日历视图</div>
          <div class="cal-grid" id="cal-grid"></div>
        </div>
        <div>
          <div class="ds-section-title">活动热力图</div>
          <div class="heatmap-wrap" id="heatmap-wrap"></div>
        </div>
      </div>
    </div>
  </div>
```

**Step 3: Verify HTML + CSS renders**

Run: `bash generate.sh`
Expected: Summary bar appears between header and KPIs with preset buttons. "展开选择器" button visible. Panel doesn't expand yet (JS not wired). No layout breakage.

**Step 4: Commit**

```bash
git add generate.sh
git commit -m "feat: add date selector HTML structure and CSS

Collapsible panel with summary bar, preset buttons, calendar grid
and heatmap containers. No JS logic yet."
```

---

### Task 3: Implement summary bar, presets, and expand/collapse

**Files:**
- Modify: `generate.sh` Part 3 JS — add after `rebuildAll()` definition, before initial render call

**Step 1: Add summary bar update + expand/collapse + preset logic**

Add this JS code:

```js
// ── Date Selector: Summary Bar ──────────────────────────────────
function updateSummaryBar() {
  const info = document.getElementById('ds-info');
  const total = allDailyRaw.length;
  if (!selectedDates.size) {
    info.innerHTML = '已选 <strong>全部 ' + total + '</strong> 天';
  } else {
    info.innerHTML = '已选 <strong>' + selectedDates.size + '/' + total + '</strong> 天';
  }
}

// Expand/collapse
document.getElementById('ds-toggle').addEventListener('click', function() {
  const panel = document.getElementById('ds-panel');
  const open = panel.classList.toggle('open');
  this.textContent = open ? '收起选择器 ▲' : '展开选择器 ▼';
});

// Presets
function applyPreset(preset) {
  selectedDates.clear();
  const dates = allDailyRaw.map(d => d.date).sort();
  if (preset === 'all') {
    // empty set = all selected
  } else if (preset === '7d') {
    dates.slice(-7).forEach(d => selectedDates.add(d));
  } else if (preset === '30d') {
    dates.slice(-30).forEach(d => selectedDates.add(d));
  } else if (preset === 'month') {
    const now = new Date();
    const ym = now.getFullYear() + '-' + String(now.getMonth() + 1).padStart(2, '0');
    dates.filter(d => d.startsWith(ym)).forEach(d => selectedDates.add(d));
  } else if (preset === 'lastmonth') {
    const now = new Date();
    now.setMonth(now.getMonth() - 1);
    const ym = now.getFullYear() + '-' + String(now.getMonth() + 1).padStart(2, '0');
    dates.filter(d => d.startsWith(ym)).forEach(d => selectedDates.add(d));
  }
  // Update active button
  document.querySelectorAll('.ds-preset').forEach(b => b.classList.toggle('active', b.dataset.preset === preset));
  syncSelectionUI();
  rebuildAll();
}

document.querySelectorAll('.ds-preset').forEach(btn => {
  btn.addEventListener('click', () => applyPreset(btn.dataset.preset));
});

// Called when selection changes to sync both calendar and heatmap visuals
function syncSelectionUI() {
  // Calendar: toggle .selected class
  document.querySelectorAll('.cal-day[data-date]').forEach(el => {
    const isAll = !selectedDates.size;
    const isSel = isAll ? el.classList.contains('has-data') : selectedDates.has(el.dataset.date);
    el.classList.toggle('selected', isSel);
  });
  // Heatmap: toggle .selected class
  document.querySelectorAll('.heatmap-cell[data-date]').forEach(el => {
    const isAll = !selectedDates.size;
    const isSel = isAll ? !el.classList.contains('no-data') : selectedDates.has(el.dataset.date);
    el.classList.toggle('selected', isSel);
  });
  // Clear active preset if selection doesn't match any
  // (only clear if manual selection happened, presets set it themselves)
}
```

**Step 2: Verify presets and expand/collapse work**

Run: `bash generate.sh`
Expected: Click "展开选择器" → panel expands (empty containers). Click preset buttons → charts/KPIs update. "全部" resets. Summary bar shows count.

**Step 3: Commit**

```bash
git add generate.sh
git commit -m "feat: implement summary bar, presets, and expand/collapse"
```

---

### Task 4: Implement calendar grid view with drag-to-select

**Files:**
- Modify: `generate.sh` Part 3 JS — add after syncSelectionUI definition

**Step 1: Add calendar grid rendering and interaction**

```js
// ── Date Selector: Calendar Grid ────────────────────────────────
function renderCalendarGrid() {
  const container = document.getElementById('cal-grid');
  const dataDateSet = new Set(allDailyRaw.map(d => d.date));

  // Group all dates (from daily which includes filled gaps) by year-month
  const months = {};
  daily.forEach(d => {
    const ym = d.date.slice(0, 7);
    if (!months[ym]) months[ym] = [];
    months[ym].push(d.date);
  });

  const weekdays = ['一','二','三','四','五','六','日'];
  let html = '';

  Object.keys(months).sort().forEach(ym => {
    const [y, m] = ym.split('-').map(Number);
    // First day of month: 0=Mon in our grid (JS getDay: 0=Sun)
    const firstDay = new Date(y, m - 1, 1);
    let dow = firstDay.getDay(); // 0=Sun
    dow = dow === 0 ? 6 : dow - 1; // convert to 0=Mon

    const daysInMonth = new Date(y, m, 0).getDate();

    html += `<div class="cal-month"><div class="cal-month-title">${y} 年 ${m} 月</div>`;
    html += '<div class="cal-weekdays">' + weekdays.map(w => `<span>${w}</span>`).join('') + '</div>';
    html += '<div class="cal-days">';

    // Empty cells before first day
    for (let i = 0; i < dow; i++) html += '<div class="cal-day empty"></div>';

    for (let d = 1; d <= daysInMonth; d++) {
      const ds = `${y}-${String(m).padStart(2,'0')}-${String(d).padStart(2,'0')}`;
      const hasData = dataDateSet.has(ds);
      const sel = !selectedDates.size ? hasData : selectedDates.has(ds);
      const cls = hasData
        ? ('cal-day has-data' + (sel ? ' selected' : ''))
        : 'cal-day no-data';
      html += `<div class="${cls}" data-date="${ds}">${d}</div>`;
    }

    html += '</div></div>';
  });

  container.innerHTML = html;
  attachCalendarDrag(container);
}

function attachCalendarDrag(container) {
  let dragging = false;

  container.addEventListener('pointerdown', e => {
    const cell = e.target.closest('.cal-day.has-data');
    if (!cell) return;
    e.preventDefault();
    dragging = true;
    container.setPointerCapture(e.pointerId);
    toggleDate(cell.dataset.date);
    syncSelectionUI();
    rebuildAll();
  });

  container.addEventListener('pointermove', e => {
    if (!dragging) return;
    const el = document.elementFromPoint(e.clientX, e.clientY);
    if (!el) return;
    const cell = el.closest('.cal-day.has-data');
    if (!cell || selectedDates.has(cell.dataset.date)) return;
    selectedDates.add(cell.dataset.date);
    clearActivePreset();
    syncSelectionUI();
  });

  container.addEventListener('pointerup', e => {
    if (!dragging) return;
    dragging = false;
    container.releasePointerCapture(e.pointerId);
    rebuildAll();
  });
}

function toggleDate(date) {
  if (selectedDates.size === 0) {
    // Switching from "all" to specific: select only this one
    selectedDates.add(date);
  } else if (selectedDates.has(date)) {
    selectedDates.delete(date);
    if (selectedDates.size === 0) {
      // Back to "all"
    }
  } else {
    selectedDates.add(date);
  }
  clearActivePreset();
}

function clearActivePreset() {
  document.querySelectorAll('.ds-preset').forEach(b => b.classList.remove('active'));
  if (!selectedDates.size) {
    document.querySelector('.ds-preset[data-preset="all"]').classList.add('active');
  }
}
```

**Step 2: Wire calendar render into initial render**

Add `renderCalendarGrid();` right before `rebuildAll();` at the bottom of Part 3.

**Step 3: Verify calendar grid works**

Run: `bash generate.sh`
Expected: Expand panel → calendar months visible. Days with data are bright, no-data days gray. Click a day → it highlights, charts update to show just that day. Drag across multiple days → batch select. Preset "全部" clears back to all.

**Step 4: Commit**

```bash
git add generate.sh
git commit -m "feat: implement calendar grid view with click and drag-to-select"
```

---

### Task 5: Implement heatmap view with drag-to-select

**Files:**
- Modify: `generate.sh` Part 3 JS — add after calendar grid code

**Step 1: Add heatmap rendering and interaction**

```js
// ── Date Selector: Heatmap ──────────────────────────────────────
function renderHeatmap() {
  const container = document.getElementById('heatmap-wrap');
  const dataDateSet = new Set(allDailyRaw.map(d => d.date));
  const costMap = {};
  allDailyRaw.forEach(d => costMap[d.date] = d.totalCost);
  const maxCost = Math.max(...allDailyRaw.map(d => d.totalCost), 0.01);

  // Color scale: 5 levels from dim to bright
  function heatColor(cost) {
    if (!cost) return '#161821';
    const ratio = cost / maxCost;
    if (ratio < 0.1)  return '#1e3a5f';
    if (ratio < 0.3)  return '#2563eb';
    if (ratio < 0.6)  return '#4f86f7';
    if (ratio < 0.85) return '#818cf8';
    return '#a78bfa';
  }

  // Build week columns from first date to last date
  const firstDate = new Date(daily[0].date + 'T00:00:00');
  const lastDate  = new Date(daily[daily.length - 1].date + 'T00:00:00');

  // Align to Monday
  const startDow = firstDate.getDay();
  const mondayOffset = startDow === 0 ? -6 : 1 - startDow;
  const startMon = new Date(firstDate);
  startMon.setDate(startMon.getDate() + mondayOffset);

  const dayLabels = ['一','','三','','五','','日'];

  let labelsHtml = '<div class="heatmap-labels">' +
    dayLabels.map(l => `<span>${l}</span>`).join('') + '</div>';

  let weeksHtml = '';
  let monthHeaders = [];
  const cur = new Date(startMon);
  let prevMonth = -1;
  let weekIdx = 0;

  while (cur <= lastDate || cur.getDay() !== 1) {
    // Track month labels
    if (cur.getMonth() !== prevMonth && cur.getDay() <= 1) {
      const mNames = ['1月','2月','3月','4月','5月','6月','7月','8月','9月','10月','11月','12月'];
      monthHeaders.push({ week: weekIdx, label: mNames[cur.getMonth()] });
      prevMonth = cur.getMonth();
    }

    weeksHtml += '<div class="heatmap-col">';
    for (let dow = 0; dow < 7; dow++) {
      const ds = cur.toISOString().slice(0, 10);
      const hasData = dataDateSet.has(ds);
      const cost = costMap[ds] || 0;
      const bg = hasData ? heatColor(cost) : '#0d0f14';
      const sel = !selectedDates.size ? hasData : selectedDates.has(ds);
      const cls = 'heatmap-cell' + (hasData ? '' : ' no-data') + (sel ? ' selected' : '');
      const title = hasData ? `${ds}: $${cost.toFixed(2)}` : ds;
      weeksHtml += `<div class="${cls}" data-date="${ds}" style="background:${bg}" title="${title}"></div>`;
      cur.setDate(cur.getDate() + 1);
      if (cur > lastDate && dow >= (lastDate.getDay() === 0 ? 6 : lastDate.getDay() - 1)) {
        // Fill remaining cells in last week
        for (let r = dow + 1; r < 7; r++) {
          weeksHtml += '<div class="heatmap-cell no-data" style="background:#0d0f14"></div>';
        }
        break;
      }
    }
    weeksHtml += '</div>';
    weekIdx++;
    if (cur > lastDate) break;
  }

  // Month header row
  let monthHtml = '<div class="heatmap-months">';
  for (let i = 0; i < weekIdx; i++) {
    const mh = monthHeaders.find(h => h.week === i);
    const w = 16; // 14px cell + 2px gap
    monthHtml += mh ? `<span style="width:${w}px">${mh.label}</span>` : `<span style="width:${w}px"></span>`;
  }
  monthHtml += '</div>';

  // Legend
  const legendColors = ['#161821','#1e3a5f','#2563eb','#4f86f7','#818cf8','#a78bfa'];
  let legendHtml = '<div class="heatmap-legend">少 ';
  legendColors.forEach(c => legendHtml += `<div class="heatmap-legend-cell" style="background:${c}"></div>`);
  legendHtml += ' 多</div>';

  container.innerHTML = monthHtml + '<div style="display:flex">' + labelsHtml +
    '<div class="heatmap" id="heatmap-grid">' + weeksHtml + '</div></div>' + legendHtml;

  attachHeatmapDrag(document.getElementById('heatmap-grid'));
}

function attachHeatmapDrag(container) {
  let dragging = false;

  container.addEventListener('pointerdown', e => {
    const cell = e.target.closest('.heatmap-cell:not(.no-data)');
    if (!cell) return;
    e.preventDefault();
    dragging = true;
    container.setPointerCapture(e.pointerId);
    toggleDate(cell.dataset.date);
    syncSelectionUI();
    rebuildAll();
  });

  container.addEventListener('pointermove', e => {
    if (!dragging) return;
    const el = document.elementFromPoint(e.clientX, e.clientY);
    if (!el) return;
    const cell = el.closest('.heatmap-cell:not(.no-data)');
    if (!cell || !cell.dataset.date || selectedDates.has(cell.dataset.date)) return;
    selectedDates.add(cell.dataset.date);
    clearActivePreset();
    syncSelectionUI();
  });

  container.addEventListener('pointerup', e => {
    if (!dragging) return;
    dragging = false;
    container.releasePointerCapture(e.pointerId);
    rebuildAll();
  });
}
```

**Step 2: Wire heatmap render into initial render**

Add `renderHeatmap();` right before `rebuildAll();`.

**Step 3: Verify heatmap works**

Run: `bash generate.sh`
Expected: Heatmap renders alongside calendar grid. Color intensity matches cost. Click/drag selects dates. Selection syncs with calendar grid and charts.

**Step 4: Commit**

```bash
git add generate.sh
git commit -m "feat: implement heatmap view with color scale and drag-to-select"
```

---

### Task 6: Sync selection between views + polish

**Files:**
- Modify: `generate.sh` Part 3 JS

**Step 1: Ensure selection syncs bidirectionally**

The `syncSelectionUI()` function already toggles `.selected` on both views. Verify that:
- Selecting in calendar highlights corresponding heatmap cell
- Selecting in heatmap highlights corresponding calendar day
- Presets update both views
- The "全部" state shows all with-data dates as selected in both views

**Step 2: Update `syncSelectionUI` to also re-render both views on preset change**

Modify `applyPreset()` to call both `renderCalendarGrid()` and `renderHeatmap()` (since the selected state is baked into render):

```js
function applyPreset(preset) {
  selectedDates.clear();
  // ... (existing preset logic) ...
  renderCalendarGrid();
  renderHeatmap();
  rebuildAll();
}
```

**Step 3: Final verify — full integration**

Run: `bash generate.sh`

Verify all of these:
1. Page loads → all presets work (7d, 30d, 本月, 上月, 全部)
2. Expand panel → calendar grid + heatmap both visible
3. Click single day in calendar → that day highlights in both views, charts show 1 day
4. Drag across days in heatmap → multiple days selected, charts update
5. Click "全部" → resets to full data
6. Summary bar shows correct "已选 X/Y 天"
7. Token toggle still works
8. Responsive: works at narrower viewport

**Step 4: Commit**

```bash
git add generate.sh
git commit -m "feat: complete date filter with synced calendar grid + heatmap views

Interactive date selector with:
- Collapsible panel with summary bar
- Quick presets (7d, 30d, this month, last month, all)
- Calendar grid view with click/drag-to-select
- GitHub-style heatmap with color scale
- Bidirectional sync between views
- All charts/KPIs/table rebuild on filter change"
```
