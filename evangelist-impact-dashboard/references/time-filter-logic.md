# Time Filter Logic

## Default Behavior

On initial load, show **Current Year** (January 1 of the current year through today).
The date range is computed at dashboard generation time and embedded in the HTML.

## Filter Options

```javascript
const FILTERS = {
  "current-year": {
    label: "Current Year",
    start: new Date(new Date().getFullYear(), 0, 1),
    end: new Date()
  },
  "q1": {
    label: "Q1",
    start: new Date(new Date().getFullYear(), 0, 1),
    end: new Date(new Date().getFullYear(), 2, 31)
  },
  "q2": {
    label: "Q2",
    start: new Date(new Date().getFullYear(), 3, 1),
    end: new Date(new Date().getFullYear(), 5, 30)
  },
  "q3": {
    label: "Q3",
    start: new Date(new Date().getFullYear(), 6, 1),
    end: new Date(new Date().getFullYear(), 8, 30)
  },
  "q4": {
    label: "Q4",
    start: new Date(new Date().getFullYear(), 9, 1),
    end: new Date(new Date().getFullYear(), 11, 31)
  },
  "last-30": {
    label: "Last 30 Days",
    start: new Date(Date.now() - 30 * 86400000),
    end: new Date()
  },
  "last-90": {
    label: "Last 90 Days",
    start: new Date(Date.now() - 90 * 86400000),
    end: new Date()
  }
};
```

## Applying Filters to Embedded Data

All task/touchpoint data is embedded in the HTML as a JS const at generation time:

```javascript
const ALL_TASKS = [ /* ... task objects with dates ... */ ];
const ALL_PROJECTS = [ /* ... project objects ... */ ];
```

When user selects a filter, call `applyFilter(filterKey)` which:

1. Filters `ALL_TASKS` to those whose `plannedCompletionDate` or `actualCompletionDate` falls within range
2. Recomputes per-account touchpoint counts, momentum, last touch date
3. Recomputes global KPI strip numbers
4. Re-renders the account table, timeline chart, and KPI strip
5. Does NOT re-fetch from Workfront — data is already embedded

## Momentum Computation with Filters

Momentum is ALWAYS computed on a rolling 30/30 day window regardless of the selected filter.
This keeps momentum meaningful even when viewing a full-year view.

```javascript
function computeMomentum(tasks) {
  const now = Date.now();
  const recent = tasks.filter(t => {
    const d = new Date(t.date).getTime();
    return d >= now - 30 * 86400000 && d <= now;
  }).length;
  const prior = tasks.filter(t => {
    const d = new Date(t.date).getTime();
    return d >= now - 60 * 86400000 && d < now - 30 * 86400000;
  }).length;

  const daysSinceLast = tasks.length > 0
    ? Math.floor((now - Math.max(...tasks.map(t => new Date(t.date).getTime()))) / 86400000)
    : 999;

  if (daysSinceLast >= 45) return "stalled";
  if (recent > prior) return "trending";
  if (Math.abs(recent - prior) <= 1) return "steady";
  return "stalled";
}
```

## Date Display Format

All dates displayed in the dashboard use: `MMM D, YYYY` (e.g., "Jun 18, 2026").
"Days since last touch" displays as: "3 days ago", "2 weeks ago", "45 days ago".
