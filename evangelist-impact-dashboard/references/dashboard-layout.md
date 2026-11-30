# Dashboard Layout Reference

Full HTML/CSS/JS specs for the Evangelist Impact Dashboard (a single self-contained HTML file).

---

## Document Shell

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[UserName] — Evangelist Impact Dashboard</title>
  <style>/* all styles inline — no external CSS */</style>
</head>
<body>
  <!-- panels in order: header, filter, kpi, 2-col, table, timeline, type-mix/industry, next-steps, docs -->
  <script>
    // DASHBOARD_DATA embedded here
    // All render functions
    // applyFilter(key) — main re-render entry point
  </script>
</body>
</html>
```

---

## CSS Variables

```css
:root {
  --red: #EB1000;
  --red-dark: #C40D00;
  --black: #1A1A1A;
  --white: #FFFFFF;
  --page-bg: #F5F5F5;
  --card-bg: #FFFFFF;
  --border: #E5E7EB;
  --text-primary: #1A1A1A;
  --text-secondary: #6B7280;
  --trending: #22C55E;
  --steady: #F59E0B;
  --stalled: #EF4444;
  --badge-blue: #3B82F6;
  --badge-purple: #8B5CF6;
  --badge-amber: #F59E0B;
  --badge-orange: #F97316;
  --badge-green: #22C55E;
  --badge-gray: #9CA3AF;
}
```

---

## 1. Header

```html
<header style="background:var(--red);color:white;padding:18px 32px;
  display:flex;justify-content:space-between;align-items:center;">
  <div style="display:flex;align-items:center;gap:20px;">
    <span style="font-size:26px;font-weight:900;letter-spacing:-1px;">Adobe</span>
    <div>
      <div style="font-size:18px;font-weight:700;">[UserName]</div>
      <div style="font-size:12px;opacity:0.85;">[UserTitle] · Evangelist Impact Dashboard</div>
    </div>
  </div>
  <div style="font-size:12px;opacity:0.75;">
    Generated [Date] · <span id="filterDisplay">Current Year</span>
  </div>
</header>
```

---

## 2. Filter Bar

```html
<div style="background:white;border-bottom:1px solid var(--border);
  padding:10px 32px;display:flex;align-items:center;gap:12px;font-size:13px;">
  <label style="color:var(--text-secondary);font-weight:600;">View:</label>
  <select id="timeFilter" onchange="applyFilter(this.value)"
    style="border:1px solid var(--border);border-radius:4px;padding:4px 8px;font-size:13px;">
    <option value="current-year" selected>Current Year</option>
    <option value="q1">Q1</option>
    <option value="q2">Q2</option>
    <option value="q3">Q3</option>
    <option value="q4">Q4</option>
    <option value="last-30">Last 30 Days</option>
    <option value="last-90">Last 90 Days</option>
  </select>
  <span style="color:var(--text-secondary);">·</span>
  <span id="filterDateRange" style="color:var(--text-secondary);font-size:12px;"></span>
</div>
```

---

## 3. KPI Strip (8 cards, 4+4 layout)

```html
<div style="display:grid;grid-template-columns:repeat(4,1fr);gap:12px;
  padding:20px 32px;background:var(--page-bg);">

  <!-- Card pattern -->
  <div style="background:var(--card-bg);border-left:4px solid var(--red);
    border-radius:6px;padding:14px 18px;box-shadow:0 1px 3px rgba(0,0,0,.06);">
    <div id="kpi-accounts" style="font-size:30px;font-weight:800;color:var(--text-primary);">--</div>
    <div style="font-size:11px;color:var(--text-secondary);text-transform:uppercase;
      letter-spacing:.05em;margin-top:3px;">Active Accounts</div>
  </div>

  <!-- Repeat for: Pipeline Influenced, Total Touchpoints, Exec Touchpoints,
       Pending, Completion Rate, Accounts w/ Docs, Team Members Engaged -->
</div>
```

**KPI card IDs:** `kpi-accounts`, `kpi-pipeline`, `kpi-touchpoints`, `kpi-exec`,
`kpi-pending`, `kpi-completion`, `kpi-docs`, `kpi-team`

For pipeline: if no values available, show "No pipeline data in TPS" in smaller muted text.

---

## 4. Two-Column Row

```html
<div style="display:grid;grid-template-columns:1fr 1fr;gap:16px;padding:0 32px 16px;">

  <!-- Exec Summary -->
  <div style="background:white;border-radius:8px;padding:20px;
    box-shadow:0 1px 3px rgba(0,0,0,.06);">
    <div style="font-size:12px;font-weight:700;text-transform:uppercase;
      color:var(--red);letter-spacing:.08em;margin-bottom:10px;">Executive Summary</div>
    <div id="execSummary" contenteditable="true"
      style="font-size:14px;line-height:1.6;color:var(--text-primary);
      min-height:80px;outline:none;">
      [APPROVED_EXEC_SUMMARY]
    </div>
    <div style="font-size:11px;color:var(--text-secondary);margin-top:8px;">
      AI-generated draft · reviewed by [UserName] · click to edit before sharing with leadership
    </div>
  </div>

  <!-- Momentum Breakdown -->
  <div style="background:white;border-radius:8px;padding:20px;
    box-shadow:0 1px 3px rgba(0,0,0,.06);">
    <div style="font-size:12px;font-weight:700;text-transform:uppercase;
      color:var(--red);letter-spacing:.08em;margin-bottom:10px;">Portfolio Momentum</div>

    <!-- Momentum row pattern -->
    <div style="display:flex;align-items:center;gap:10px;margin-bottom:12px;">
      <span style="background:var(--trending);color:white;border-radius:4px;
        padding:2px 8px;font-size:12px;font-weight:700;min-width:90px;">↑ Trending</span>
      <span id="mom-trending" style="font-size:22px;font-weight:800;min-width:30px;">--</span>
      <div style="flex:1;background:#F3F4F6;border-radius:4px;height:8px;">
        <div id="bar-trending" style="background:var(--trending);height:8px;
          border-radius:4px;width:0;transition:width .3s;"></div>
      </div>
      <span id="mom-trending-accounts" style="font-size:11px;color:var(--text-secondary);
        max-width:120px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;"></span>
    </div>
    <!-- repeat for steady, stalled -->
  </div>
</div>
```

Momentum account names: show top 3 account names for each momentum state as a tooltip/subtitle.

---

## 5. Account Portfolio Table

```html
<div style="background:white;border-radius:8px;margin:0 32px 16px;
  box-shadow:0 1px 3px rgba(0,0,0,.06);overflow:hidden;">
  <div style="padding:16px 20px;border-bottom:1px solid var(--border);
    display:flex;justify-content:space-between;align-items:center;">
    <div style="font-size:12px;font-weight:700;text-transform:uppercase;
      color:var(--red);letter-spacing:.08em;">Account Portfolio</div>
    <div style="font-size:11px;color:var(--text-secondary);">
      Click any row to expand · Click column headers to sort
    </div>
  </div>
  <div style="overflow-x:auto;">
    <table id="accountTable" style="width:100%;border-collapse:collapse;font-size:13px;">
      <thead>
        <tr style="background:#F9FAFB;">
          <th onclick="sortBy('name')" style="...">Account ↕</th>
          <th>DR #</th>
          <th>Seg</th>
          <th onclick="sortBy('stage')">Stage ↕</th>
          <th onclick="sortBy('closeDate')">Close ↕</th>
          <th onclick="sortBy('touchpoints')">TPs ↕</th>
          <th onclick="sortBy('lastTouch')">Last Touch ↕</th>
          <th onclick="sortBy('momentum')">Momentum ↕</th>
          <th>Products</th>
          <th>Owner</th>
          <th>Docs</th>
          <th>Team</th>
        </tr>
      </thead>
      <tbody id="accountTableBody">
        <!-- rows generated by renderTable() -->
      </tbody>
    </table>
  </div>
</div>
```

**Row generation pattern:**
```javascript
function renderAccountRow(project, index) {
  const momentum = computeMomentum(ALL_TASKS, project.id);
  const touchCount = countTasksInWindow(ALL_TASKS, project.id, currentFilter);
  const lastTouch = getLastTouchDate(ALL_TASKS, project.id);
  const daysSince = daysSinceDate(lastTouch);

  return `
    <tr onclick="toggleDrawer('${project.id}')"
      style="cursor:pointer;border-bottom:1px solid var(--border);
      background:${index % 2 === 0 ? 'white' : '#FAFAFA'};"
      onmouseover="this.style.background='#FFF5F5'"
      onmouseout="this.style.background='${index % 2 === 0 ? 'white' : '#FAFAFA'}'">
      <td style="padding:10px 12px;font-weight:600;">${project.accountName}</td>
      <td style="padding:10px 8px;color:var(--text-secondary);font-size:11px;">${project.drNumber || '—'}</td>
      <td style="padding:10px 8px;">${renderSegmentBadge(project.segment)}</td>
      <td style="padding:10px 8px;">${renderStageBadge(project.dealStage)}</td>
      <td style="padding:10px 8px;">${renderCloseDate(project.closeDate)}</td>
      <td style="padding:10px 8px;font-weight:700;text-align:center;">${touchCount}</td>
      <td style="padding:10px 8px;">${renderLastTouch(daysSince)}</td>
      <td style="padding:10px 8px;">${renderMomentumBadge(momentum)}</td>
      <td style="padding:10px 8px;font-size:11px;">${renderProducts(project.products)}</td>
      <td style="padding:10px 8px;font-size:11px;color:var(--text-secondary);">${project.owner || '—'}</td>
      <td style="padding:10px 8px;text-align:center;">${renderDocCount(project.documentCount)}</td>
      <td style="padding:10px 8px;text-align:center;font-size:12px;">${project.teamSize || 1}</td>
    </tr>
    <tr id="drawer-${project.id}" style="display:none;">
      <td colspan="12" style="padding:0;">
        ${renderDrawer(project)}
      </td>
    </tr>
  `;
}
```

**Drawer content:**
```javascript
function renderDrawer(project) {
  const completedTasks = project.tasks.filter(t => t.status === 'CPL');
  const latestNotes = completedTasks.map(t => t.notes).filter(Boolean).slice(0, 3);
  const openNextSteps = project.tasks.filter(t => t.nextSteps && t.status !== 'CPL')
                         .map(t => t.nextSteps).filter(Boolean);
  const typeBreakdown = groupBy(project.tasks, 'touchpointType');

  return `
    <div style="background:#F9FAFB;border-top:2px solid var(--red);
      padding:16px 24px;display:grid;grid-template-columns:1fr 1fr 1fr;gap:16px;">

      <div>
        <div style="font-size:11px;font-weight:700;text-transform:uppercase;
          color:var(--text-secondary);margin-bottom:6px;">Latest Notes</div>
        ${latestNotes.length
          ? latestNotes.map(n => `<div style="font-size:12px;color:var(--text-primary);
              margin-bottom:6px;padding:6px 8px;background:white;border-radius:4px;
              border-left:3px solid var(--red);">${n.substring(0,200)}${n.length>200?'…':''}</div>`).join('')
          : '<div style="font-size:12px;color:var(--text-secondary);">No notes logged</div>'}
      </div>

      <div>
        <div style="font-size:11px;font-weight:700;text-transform:uppercase;
          color:var(--text-secondary);margin-bottom:6px;">Open Next Steps</div>
        ${openNextSteps.length
          ? openNextSteps.map(ns => `<div style="font-size:12px;color:var(--text-primary);
              margin-bottom:4px;">→ ${ns.substring(0,150)}${ns.length>150?'…':''}</div>`).join('')
          : '<div style="font-size:12px;color:var(--text-secondary);">No open next steps</div>'}
      </div>

      <div>
        <div style="font-size:11px;font-weight:700;text-transform:uppercase;
          color:var(--text-secondary);margin-bottom:6px;">Touchpoint Breakdown</div>
        ${Object.entries(typeBreakdown).sort((a,b)=>b[1]-a[1])
          .map(([type, count]) => `<div style="display:flex;justify-content:space-between;
            font-size:12px;margin-bottom:3px;">
            <span>${type || 'Unclassified'}</span>
            <span style="font-weight:600;">${count}</span>
          </div>`).join('')}
      </div>
    </div>
  `;
}
```

---

## 6. Touchpoint Timeline Chart

```html
<div style="background:white;border-radius:8px;margin:0 32px 16px;
  padding:20px;box-shadow:0 1px 3px rgba(0,0,0,.06);">
  <div style="font-size:12px;font-weight:700;text-transform:uppercase;
    color:var(--red);letter-spacing:.08em;margin-bottom:16px;">Touchpoint Activity</div>
  <div id="timelineChart" style="display:flex;align-items:flex-end;gap:4px;height:120px;"></div>
  <div id="timelineLabels" style="display:flex;gap:4px;margin-top:4px;"></div>
</div>
```

```javascript
function renderTimeline(tasks, filterKey) {
  const months = getMonthsInRange(filterKey);
  const maxCount = Math.max(...months.map(m =>
    tasks.filter(t => inMonth(t, m)).length), 1);

  document.getElementById('timelineChart').innerHTML = months.map(m => {
    const count = tasks.filter(t => inMonth(t, m)).length;
    const heightPct = count / maxCount * 100;
    const isCurrent = m.label === currentMonthLabel();
    return `<div style="flex:1;display:flex;flex-direction:column;align-items:center;gap:2px;">
      <span style="font-size:10px;color:var(--text-secondary);">${count || ''}</span>
      <div style="width:100%;height:${Math.max(heightPct,2)}%;
        background:${isCurrent ? 'var(--red)' : 'rgba(235,16,0,.35)'};
        border-radius:3px 3px 0 0;min-height:3px;"></div>
      <span style="font-size:9px;color:var(--text-secondary);white-space:nowrap;">${m.label}</span>
    </div>`;
  }).join('');
}
```

---

## 7. Two Mini-Charts Row

```html
<div style="display:grid;grid-template-columns:1fr 1fr;gap:16px;padding:0 32px 16px;">

  <!-- Touchpoint Type Mix -->
  <div style="background:white;border-radius:8px;padding:20px;
    box-shadow:0 1px 3px rgba(0,0,0,.06);">
    <div style="font-size:12px;font-weight:700;text-transform:uppercase;
      color:var(--red);letter-spacing:.08em;margin-bottom:12px;">Touchpoint Mix</div>
    <div id="typeMixChart"></div>
  </div>

  <!-- Industry / Segment Distribution -->
  <div style="background:white;border-radius:8px;padding:20px;
    box-shadow:0 1px 3px rgba(0,0,0,.06);">
    <div style="font-size:12px;font-weight:700;text-transform:uppercase;
      color:var(--red);letter-spacing:.08em;margin-bottom:12px;">Industry Mix</div>
    <div id="industryChart"></div>
  </div>
</div>
```

**Touchpoint mix**: horizontal bar chart per group (executive/technical/workshop/demo/partner/other).
**Industry mix**: horizontal bar chart per industry/segment.

Both use simple CSS bars — no external chart library.

---

## 8. Next Steps Panel

```html
<div style="background:white;border-radius:8px;margin:0 32px 16px;
  padding:20px;box-shadow:0 1px 3px rgba(0,0,0,.06);">
  <div style="font-size:12px;font-weight:700;text-transform:uppercase;
    color:var(--red);letter-spacing:.08em;margin-bottom:12px;">Open Next Steps</div>
  <div id="nextStepsPanel"></div>
</div>
```

```javascript
function renderNextStepsPanel(projects) {
  const items = aggregateNextSteps(projects); // from metric-computations.md
  if (items.length === 0) {
    document.getElementById('nextStepsPanel').innerHTML =
      '<div style="color:var(--text-secondary);font-size:13px;">No open next steps.</div>';
    return;
  }
  document.getElementById('nextStepsPanel').innerHTML = items.map(item => `
    <div style="display:flex;gap:12px;padding:8px 0;border-bottom:1px solid var(--border);">
      <span style="font-size:12px;font-weight:600;color:var(--red);
        min-width:160px;flex-shrink:0;">${item.account}</span>
      <span style="font-size:12px;color:var(--text-primary);">${item.nextSteps.substring(0,200)}${item.nextSteps.length>200?'…':''}</span>
    </div>
  `).join('');
}
```

---

## 9. Document Coverage Panel

```html
<div style="background:white;border-radius:8px;margin:0 32px 24px;
  padding:20px;box-shadow:0 1px 3px rgba(0,0,0,.06);">
  <div style="font-size:12px;font-weight:700;text-transform:uppercase;
    color:var(--red);letter-spacing:.08em;margin-bottom:12px;">
    Document Coverage
    <span style="font-weight:400;color:var(--text-secondary);margin-left:8px;">
      (decks, recordings, proposals attached to TPS projects)
    </span>
  </div>
  <div id="docCoveragePanel" style="display:flex;flex-wrap:wrap;gap:8px;"></div>
</div>
```

```javascript
function renderDocCoverage(projects) {
  document.getElementById('docCoveragePanel').innerHTML = projects.map(p => {
    const count = p.documentCount;
    const color = count === 0 ? '#F59E0B' : count >= 4 ? '#22C55E' : '#9CA3AF';
    const label = count === 0 ? '⚠️ 0' : `${count}`;
    return `<div style="display:flex;flex-direction:column;align-items:center;
      background:#F9FAFB;border:1px solid ${color};border-radius:6px;
      padding:8px 12px;min-width:110px;">
      <span style="font-size:18px;font-weight:800;color:${color};">${label}</span>
      <span style="font-size:11px;text-align:center;color:var(--text-primary);
        margin-top:2px;">${p.accountName}</span>
    </div>`;
  }).sort((a,b) => /* sort by doc count desc */).join('');
}
```

---

## Embedded Data Structure

```javascript
const DASHBOARD_DATA = {
  user: {
    name: "[UserName]",
    title: "[UserTitle]"
  },
  detailLevel: "standard",   // "standard" | "detailed" — notes/next steps/doc names only in detailed
  generatedAt: "[ISO timestamp]",
  projects: [ /* array of project objects per metric-computations.md */ ],
  // ALL_TASKS is a flat array across all projects for global queries
};

// Flatten for fast global queries
const ALL_TASKS = DASHBOARD_DATA.projects.flatMap(p =>
  p.tasks.map(t => ({ ...t, projectID: p.id, accountName: p.accountName }))
);

let currentFilter = "current-year";

function applyFilter(key) {
  currentFilter = key;
  const window = FILTERS[key];
  const filtered = ALL_TASKS.filter(t => inWindow(t, window));
  const kpis = computeGlobalKPIs(DASHBOARD_DATA.projects, filtered, {});
  renderKPIs(kpis);
  renderTable(DASHBOARD_DATA.projects, filtered);
  renderTimeline(filtered, key);
  renderMomentum(DASHBOARD_DATA.projects);
  renderNextStepsPanel(DASHBOARD_DATA.projects);
  document.getElementById('filterDisplay').textContent = FILTERS[key].label;
}

// Initial render on load
window.onload = () => applyFilter("current-year");
```

---

## Footer, Labels, and Hide Account Names

Required on every dashboard (also visible in print):

```html
<footer style="padding:12px 32px;font-size:11px;color:var(--text-secondary);
  border-top:1px solid var(--border);display:flex;justify-content:space-between;
  align-items:center;gap:12px;">
  <span>Internal — contains customer account data. AI-generated; verify pipeline figures,
    notes, and summaries against Workfront/CRM before sharing. Do not distribute externally.</span>
  <label style="white-space:nowrap;"><input type="checkbox" id="hideAccounts"
    onchange="toggleAccountNames(this.checked)"> Hide account names</label>
</footer>
```

```javascript
// Replaces account names/DR numbers with "Account 1…N" in tables, drawers, charts, and doc coverage.
// Re-render through the same render functions using a display-name map; never mutate source data.
function toggleAccountNames(hide) { window.HIDE_ACCOUNTS = hide; applyFilter(currentFilter); }
const displayName = (p, i) => window.HIDE_ACCOUNTS ? `Account ${i + 1}` : p.accountName;
```

Do not label the dashboard "Adobe Confidential". Pipeline KPI label must read "Pipeline
Influenced (est.)". At the Standard detail level omit the Next Steps panel and the notes /
next-steps / file-name sections of the account drawer. Escape all data when inserting into
the DOM (use `textContent` or an `escapeHtml()` helper) — notes and names come from Workfront.

---

## Print CSS

```css
@media print {
  header { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
  .filter-bar, .edit-hint, select, button { display: none !important; }
  .card { box-shadow: none !important; border: 1px solid #ddd !important; }
  body { background: white !important; }
  .account-drawer { display: none !important; }
}
```

---

## Badge Render Helpers

```javascript
function renderStageBadge(stage) {
  const colors = {
    "Discovery": "#3B82F6", "Evaluation": "#8B5CF6", "Validation": "#F59E0B",
    "Negotiation": "#F97316", "Proposal": "#F59E0B", "Closed Won": "#22C55E",
    "Closed Lost": "#9CA3AF", "On Hold": "#9CA3AF", "Not Set": "#E5E7EB"
  };
  const color = colors[stage] || "#E5E7EB";
  return `<span style="background:${color};color:white;border-radius:4px;
    padding:2px 6px;font-size:10px;font-weight:700;">${stage || 'Not Set'}</span>`;
}

function renderMomentumBadge(momentum) {
  const colors = { trending: "var(--trending)", steady: "var(--steady)", stalled: "var(--stalled)" };
  return `<span style="background:${colors[momentum.class]};color:white;border-radius:4px;
    padding:2px 6px;font-size:11px;font-weight:700;">${momentum.label}</span>`;
}

function renderProducts(products) {
  if (!products || products.length === 0) return '<span style="color:var(--text-secondary);">—</span>';
  const shown = products.slice(0, 2);
  const extra = products.length - 2;
  return shown.map(p => `<span style="display:inline-block;background:#F3F4F6;
    border-radius:3px;padding:1px 5px;font-size:10px;margin:1px;">${p}</span>`).join('')
    + (extra > 0 ? `<span style="font-size:10px;color:var(--text-secondary);"> +${extra}</span>` : '');
}
```
