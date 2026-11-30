# Metric Computations Reference

All metrics computed by the assistant after data fetch — embedded as JS constants in the HTML file.

---

## Time Filter Logic

Default: **Current calendar year** (Jan 1 of current year through today).

```javascript
const FILTERS = {
  "current-year": { label: "Current Year",
    start: new Date(new Date().getFullYear(), 0, 1), end: new Date() },
  "q1": { label: "Q1",
    start: new Date(new Date().getFullYear(), 0, 1), end: new Date(new Date().getFullYear(), 2, 31) },
  "q2": { label: "Q2",
    start: new Date(new Date().getFullYear(), 3, 1), end: new Date(new Date().getFullYear(), 5, 30) },
  "q3": { label: "Q3",
    start: new Date(new Date().getFullYear(), 6, 1), end: new Date(new Date().getFullYear(), 8, 30) },
  "q4": { label: "Q4",
    start: new Date(new Date().getFullYear(), 9, 1), end: new Date(new Date().getFullYear(), 11, 31) },
  "last-30": { label: "Last 30 Days",
    start: new Date(Date.now() - 30 * 86400000), end: new Date() },
  "last-90": { label: "Last 90 Days",
    start: new Date(Date.now() - 90 * 86400000), end: new Date() }
};
```

Task is "in window" if `actualCompletionDate || plannedCompletionDate` falls within range.
When filter changes: recompute all per-account and global metrics; re-render affected panels.
Accounts stay visible regardless of filter — only their touchpoint counts change.

---

## Momentum Algorithm

**Always computed on rolling 30/30 day window — independent of selected filter.**
This keeps momentum meaningful even when viewing Q1 data in June.

```javascript
function computeMomentum(tasks, projectId) {
  const now = Date.now();
  const myTasks = tasks.filter(t => t.projectID === projectId);

  const recent = myTasks.filter(t => {
    const d = new Date(t.actualCompletionDate || t.plannedCompletionDate).getTime();
    return d >= now - 30 * 86400000 && d <= now;
  }).length;

  const prior = myTasks.filter(t => {
    const d = new Date(t.actualCompletionDate || t.plannedCompletionDate).getTime();
    return d >= now - 60 * 86400000 && d < now - 30 * 86400000;
  }).length;

  const lastTouchMs = myTasks.length > 0
    ? Math.max(...myTasks.map(t =>
        new Date(t.actualCompletionDate || t.plannedCompletionDate || 0).getTime()))
    : 0;
  const daysSinceLast = lastTouchMs > 0
    ? Math.floor((now - lastTouchMs) / 86400000) : 999;

  if (daysSinceLast >= 45) return { label: "↓ Stalled", class: "stalled", score: 0 };
  if (recent > prior) return { label: "↑ Trending", class: "trending", score: 2 };
  if (Math.abs(recent - prior) <= 1) return { label: "→ Steady", class: "steady", score: 1 };
  return { label: "↓ Stalled", class: "stalled", score: 0 };
}
```

---

## Executive Touchpoint Classification

```javascript
const EXECUTIVE_TYPES = new Set([
  "Executive Pitch",
  "Business Case Presentation",
  "CEC/Adobe Day/SBR",
  "Vision Planning Workshop",
  "Technical Account Review"
]);

function isExecutive(task) {
  return EXECUTIVE_TYPES.has(task["DE:TPS Touchpoint Type"]);
}
```

---

## Touchpoint Type Group Assignment

```javascript
const TYPE_GROUPS = {
  executive: ["Executive Pitch","Business Case Presentation","CEC/Adobe Day/SBR",
              "Vision Planning Workshop","Technical Account Review"],
  technical: ["Architecture Review","Security Review","Proof of Concept",
              "Prototype","Product Trial","Hands-on Lab"],
  workshop:  ["Use Case Workshop","Customer Journey","Vision Demo","Discovery"],
  demo:      ["Live Demo","Repeatable Demo","1:Many Demo"],
  partner:   ["Partner Engagement","Marketing Events","NSOM","NSTA"],
  other:     ["Customer Meeting","Internal Alignment","Post-Sales Support",
               "RFX Advisory",null,undefined,""]
};

function getTypeGroup(touchpointType) {
  for (const [group, types] of Object.entries(TYPE_GROUPS)) {
    if (types.includes(touchpointType)) return group;
  }
  return "other";
}
```

---

## Global KPI Computations

```javascript
function computeGlobalKPIs(projects, tasks, documents, filterKey) {
  const window = FILTERS[filterKey];
  const filteredTasks = tasks.filter(t => inWindow(t, window));

  return {
    totalAccounts: projects.filter(p => p.status === "CUR").length,
    // Pipeline: sum if values available, else null
    totalPipeline: projects.reduce((sum, p) => p.pipelineValue ? sum + p.pipelineValue : sum, 0),
    pipelineAvailable: projects.some(p => p.pipelineValue > 0),
    totalTouchpoints: filteredTasks.length,
    completedTouchpoints: filteredTasks.filter(t => t.status === "CPL").length,
    execTouchpoints: filteredTasks.filter(isExecutive).length,
    pendingTouchpoints: filteredTasks.filter(t => ["NEW","INP"].includes(t.status)).length,
    completionRate: filteredTasks.length > 0
      ? Math.round(filteredTasks.filter(t => t.status === "CPL").length / filteredTasks.length * 100)
      : 0,
    accountsWithDocs: Object.values(documents).filter(d => d.count > 0).length,
    teamMembersEngaged: new Set(
      tasks.filter(t => t["assignedTo:name"] !== currentUser.name)
           .map(t => t["assignedTo:name"])
    ).size
  };
}
```

---

## Per-Account Data Object (embedded in HTML)

```javascript
// Shape of each project in DASHBOARD_DATA.projects
{
  id: "guid",
  name: "DR00000000 - Example Corp - ENT - AEP, AJO",
  drNumber: "DR02332406",
  accountName: "Example Corp",
  segment: "ENT",
  industry: "Financial Services",
  dealStage: "Evaluation",        // normalized
  dealStageRaw: "EVAL",           // as-returned
  closeDate: "2026-09-30",        // ISO date
  pipelineValue: null,            // null if not in TPS
  owner: "Jane Smith",
  ownerEmail: "jsmith@adobe.com",
  products: ["Adobe Experience Platform","Adobe Journey Optimizer"],
  productCount: 2,
  status: "CUR",                  // CUR or PLN
  documentCount: 4,
  teamSize: 3,                    // unique assignees
  tasks: [
    {
      id: "task-guid",
      name: "Executive Pitch – Example Corp – 2026-05-12",
      status: "CPL",
      touchpointType: "Executive Pitch",
      typeGroup: "executive",
      date: "2026-05-12",         // actualCompletionDate || plannedCompletionDate
      notes: "...",
      nextSteps: "..."
    }
    // ... more tasks
  ]
}
```

---

## Timeline Chart (Monthly Touchpoints)

```javascript
function getMonthsInRange(filterKey) {
  const f = FILTERS[filterKey];
  const months = [];
  let cur = new Date(f.start.getFullYear(), f.start.getMonth(), 1);
  while (cur <= f.end) {
    months.push({
      label: cur.toLocaleString('default', { month: 'short', year: '2-digit' }),
      start: new Date(cur),
      end: new Date(cur.getFullYear(), cur.getMonth() + 1, 0)
    });
    cur = new Date(cur.getFullYear(), cur.getMonth() + 1, 1);
  }
  return months;
}
```

For each month: count tasks where date falls in month range.
Bar height proportional to max count. Color = Adobe red with 70% opacity; current month = full red.

---

## Industry/Segment Distribution

```javascript
function computeIndustryMix(projects) {
  const counts = {};
  for (const p of projects) {
    const key = p.industry || p.segment || "Unknown";
    counts[key] = (counts[key] || 0) + 1;
  }
  return Object.entries(counts)
    .sort((a, b) => b[1] - a[1])
    .slice(0, 8); // top 8
}
```

---

## Next Steps Aggregation

```javascript
function aggregateNextSteps(projects) {
  return projects
    .flatMap(p => p.tasks
      .filter(t => t.nextSteps && t.status !== "CPL")
      .map(t => ({
        account: p.accountName,
        drNumber: p.drNumber,
        touchpointType: t.touchpointType,
        nextSteps: t.nextSteps,
        date: t.date
      }))
    )
    .sort((a, b) => new Date(b.date) - new Date(a.date))
    .slice(0, 20); // top 20 most recent
}
```

---

## Sort Functions (applied to account table)

```javascript
const SORTERS = {
  pipeline: (a, b) => (b.pipelineValue || 0) - (a.pipelineValue || 0),
  touchpoints: (a, b) => b.touchpointCount - a.touchpointCount,
  lastTouch: (a, b) => new Date(b.lastTouchDate || 0) - new Date(a.lastTouchDate || 0),
  name: (a, b) => a.accountName.localeCompare(b.accountName),
  stage: (a, b) => STAGE_ORDER.indexOf(a.dealStage) - STAGE_ORDER.indexOf(b.dealStage),
  momentum: (a, b) => b.momentum.score - a.momentum.score,
  closeDate: (a, b) => new Date(a.closeDate || "2099") - new Date(b.closeDate || "2099")
};

const STAGE_ORDER = ["Discovery","Evaluation","Validation","Negotiation",
                     "Proposal","Closed Won","Closed Lost","On Hold","Not Set"];
```

Default sort: pipeline descending. Click column header to re-sort. Click again to reverse.

---

## Date Display Format

```javascript
function formatDate(dateStr) {
  if (!dateStr) return "—";
  return new Date(dateStr).toLocaleDateString('en-US', {
    month: 'short', day: 'numeric', year: 'numeric'
  }); // e.g. "Jun 18, 2026"
}

function formatRelative(days) {
  if (days === null) return "Never";
  if (days === 0) return "Today";
  if (days === 1) return "Yesterday";
  if (days < 7) return `${days} days ago`;
  if (days < 30) return `${Math.floor(days/7)} weeks ago`;
  if (days < 365) return `${Math.floor(days/30)} months ago`;
  return `${Math.floor(days/365)} years ago`;
}
```
