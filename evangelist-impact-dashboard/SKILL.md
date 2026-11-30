---
name: evangelist-impact-dashboard
description: >
  Builds an interactive HTML executive dashboard for an Adobe Enterprise Evangelist from
  Workfront (TPS) data: account portfolio, deal stages, touchpoint activity, momentum,
  document coverage, team depth, an editable exec summary, and a non-sales Field Impact
  panel. Use when the user asks to show or build their impact dashboard, accounts,
  leadership view, TPS activity, deal progression, or promotion/leadership summary, or to
  visualize or report on their Workfront accounts or touchpoints. Requires the Adobe
  Workfront MCP server.
compatibility: "Hosts: Claude (Cowork/desktop; artifact output) and GitHub Copilot (agent mode with MCP; saved .html output). Requires the Adobe Workfront MCP server (https://mcp.workfront.adobe.com/mcp/v1/workfront), configured and signed in with read-only access. Use only in an Adobe-approved AI tool on an Adobe-managed device. See Data Handling."
---

# Evangelist Impact Dashboard

Generates an interactive HTML executive dashboard for an Adobe Enterprise Evangelist.
Pulls data from Workfront (TPS) at build time using the confirmed fields (scope set by the
detail level below). Outputs a single self-contained HTML file — Adobe light mode, red
accents — designed for personal use and leadership reviews. The dashboard makes no network
calls when opened; all data is embedded at build time.

---

## Data Handling (read first)

This skill reads Workfront (TPS) project and task data: customer account names, DR numbers,
deal stages and close dates, colleague names, and optionally free-text notes and next steps.
That is **customer-confidential** and partly employee data.

- Run it **only in an Adobe-approved AI tool on an Adobe-managed device**. It is not approved
  for customer PII, customer financials, or contract/privileged content. Use with such data
  needs a separate exception.
- **Minimum data necessary.** Before fetching, ask the user to choose a detail level:
  - **Standard (default):** account name, DR#, stage, close date, products, counts, momentum,
    document counts. Does NOT fetch or embed `DE:Notes`, `DE:Next steps`, document file
    names, or any email addresses. Omit the Next Steps panel and drawer notes.
  - **Detailed (opt-in):** also fetches `DE:Notes`, `DE:Next steps`, and document file names.
- **Output is Internal.** Every dashboard carries an "Internal — contains customer account
  data" label and an "AI-generated — verify before sharing" label (see dashboard-layout.md).
  Do not label it "Adobe Confidential" and do not share it outside Adobe without using the
  Hide Account Names toggle and confirming classification.
- **Verify before sharing.** Pipeline values are estimates parsed from TPS fields, and exec
  summaries are AI drafts. Check figures against Workfront/CRM before presenting.

---

## Host Requirements & Setup

| Requirement | Claude (Cowork / desktop) | GitHub Copilot (agent mode) |
|---|---|---|
| Workfront MCP server | Connector enabled and signed in | Add `https://mcp.workfront.adobe.com/mcp/v1/workfront` to `mcp.json`, sign in when prompted. Read-only scope is sufficient. |
| Dashboard delivery | Published as an artifact | Write `evangelist-impact-dashboard.html` to the workspace and tell the user to open it in a browser |
| Field Impact persistence | `window.storage` | Browser `localStorage`, plus Export/Import JSON buttons (see `references/field-impact.md`) |
| Follow-on skills (PPTX, TPS logging, MAP) | Offered if installed | Offered only if a matching skill/agent is available |

**If the Workfront MCP tools are missing or unauthenticated:** stop and tell the user what
to configure. Do not build an empty or partial dashboard, and do not claim success.

---

## Workflow Overview

0. **Confirm data handling** — approved tool check, choose detail level (Standard/Detailed)
1. **Resolve current user** — get logged-in user ID, name, title
2. **Fetch all projects** — active accounts with all custom fields
3. **Fetch all tasks** — every evangelist touchpoint across all projects
4. **Fetch documents** — document counts per project (evidence of deal depth)
5. **Parse project titles** — extract segment, product list from naming convention
6. **Compute all metrics** — pipeline, momentum, coverage, product breadth, team depth
7. **Load field impact data** — read non-sales items from the host-appropriate store; start empty on first run
8. **Draft both exec summaries** — account portfolio summary AND field impact summary; present both for review before building HTML
9. **Build HTML dashboard** — interactive HTML with TPS panels + Field Impact panel
10. **Present with cross-skill offers** — PPTX, TPS logging, next steps (only if available)

---

## Step 1: Resolve Current User

```
workflow_search_any_object({
  objectType: "user",
  filters: { "ID": "$$USER" },
  fields: ["name", "title", "ID"],
  limit: 1
})
```

Store: `user.name`, `user.ID`, `user.title`

---

## Step 2: Fetch All Assigned Projects (Accounts)

Pull all active projects where the current user has tasks.

```
workflow_search_any_object({
  objectType: "project",
  filters: {
    "tasks:assignedToID": "$$USER",
    "status": "CUR"
  },
  fields: [
    "name", "id", "status",
    "plannedCompletionDate",
    "owner:name",
    "DE:DR Number",
    "DE:Account name",
    "DE:Close Date",
    "DE:Stage",
    "DE:Industry",
    "DE:Products",
    "percentComplete",
    "description"
  ],
  limit: 100
})
```

**Also fetch planning-stage projects** (not just CUR) to capture deals being ramped:
```
workflow_search_any_object({
  objectType: "project",
  filters: {
    "tasks:assignedToID": "$$USER",
    "status": "PLN"
  },
  fields: [same as above],
  limit: 50
})
```

Merge both result sets — tag CUR projects as "Active", PLN as "Planning".

**Project title parsing**: Project names follow the pattern `DR[#] - [Account] - [Segment] - [Products]`.
Parse each project name to extract:
- DR number (if not in `DE:DR Number`)
- Account name (if not in `DE:Account name`)
- Segment (ENT, MID, SMB, PUB, etc.)
- Products (comma-separated list — supplement or override `DE:Products`)

See `references/field-fallbacks.md` for full parsing rules.

---

## Step 3: Fetch All Evangelist Tasks (Touchpoints)

Fetch ALL tasks assigned to current user across all resolved projects.

```
workflow_search_any_object({
  objectType: "task",
  filters: {
    "assignedToID": "$$USER",
    "project:status_Mod": "in",
    "project:status": "CUR,PLN"
  },
  fields: [
    "name", "id", "status", "percentComplete",
    "projectID", "project:name",
    "plannedCompletionDate", "actualCompletionDate",
    "assignedTo:name",
    "DE:TPS Touchpoint Type",
    "DE:DR Number"
    // Detailed level only — add: "DE:Notes", "DE:Next steps"
  ],
  limit: 500
})
```

Never request email address fields; they are not displayed. At the Standard detail level do
not request `DE:Notes` or `DE:Next steps`.

Apply time window filter in JavaScript after fetch — do not restrict at query time,
so the embedded data supports all filter options.

---

## Step 4: Fetch All Tasks on Each Project (Team Collaboration)

For each project, also fetch tasks assigned to OTHER team members (AEs, SCs, TSCs).
This surfaces multi-thread depth and cross-functional collaboration — key promotion signal.

```
workflow_search_any_object({
  objectType: "task",
  filters: { "projectID": "<project_id>" },
  fields: [
    "name", "id", "status",
    "assignedTo:name",
    "DE:TPS Touchpoint Type",
    "actualCompletionDate", "plannedCompletionDate"
  ],
  limit: 100
})
```

**Batch this**: Run one query per project. If more than 15 projects, prioritize top 15 by
pipeline value. Store total team member count and unique role types per project.

---

## Step 5: Fetch Documents Per Project

For each project, count attached documents as a deal depth signal.

```
approvals_get_documents_by_project({
  project_id: "<project_id>",
  limit: 50
})
```

Store per project: `documentCount`, `lastDocDate`. Store `documentFileNames[]` only at the
Detailed level.
Documents indicate deliverable creation (decks, proposals, recordings) — promotion evidence.

**Batch this**: Run for all projects. Store results keyed by project_id.

---

## Step 6: Parse and Compute All Metrics

Read `references/metric-computations.md` before this step for all formula details.

### 6a — User Identity for Header
```
{
  name: user.name,
  title: user.title,
  generatedAt: ISO timestamp
}
```

### 6b — Portfolio KPIs (top strip)

| Metric | Formula |
|---|---|
| Total Active Accounts | count of unique projects (CUR) |
| Total Pipeline Influenced (est.) | sum of parsed pipeline value (from project title or DE:Products context). Label as an **estimate** in the UI; never present as booked or CRM-verified. |
| Total Touchpoints | count of all user tasks in window |
| Completed Touchpoints | tasks with `status = CPL` in window |
| Executive Touchpoints | tasks where touchpoint type ∈ executive set (see below) |
| Pending Touchpoints | tasks with `status = NEW` or `INP` |
| Completion Rate | CPL ÷ (CPL + NEW + INP) × 100 |
| Accounts With Documents | projects where documentCount > 0 |
| Team Members Engaged | count of unique assignees across all project tasks (excl. self) |
| Avg Touchpoints/Account | total touchpoints ÷ total accounts |

**Executive touchpoint types:**
`CEC/Adobe Day/SBR`, `Executive Pitch`, `Business Case Presentation`,
`Vision Demo`, `Vision Planning Workshop`, `Technical Account Review`

### 6c — Per-Account Metrics

For each project compute:

| Field | Source / Formula |
|---|---|
| Account Name | `DE:Account name` → parse from title → project name |
| DR Number | `DE:DR Number` → parse from title |
| Segment | Parsed from title (ENT/MID/SMB/PUB) |
| Industry | `DE:Industry` |
| Deal Stage | `DE:Stage` → normalize to display label (see field-fallbacks.md) |
| Close Date | `DE:Close Date` → formatted |
| Days to Close | close date minus today (negative = past due) |
| Project Owner | `owner:name` (typically AE or TSC) |
| Products | `DE:Products` → parsed from title if empty |
| Product Count | count of unique products |
| Touchpoint Count | count of user tasks on this project in window |
| Last Touchpoint Date | most recent `actualCompletionDate` or `plannedCompletionDate` |
| Days Since Last Touch | today minus last touchpoint date |
| Momentum | rolling 30/30 day comparison (see metric-computations.md) |
| Team Size | count of unique assignees on project tasks |
| Document Count | from Step 5 fetch |
| Completion Rate | CPL ÷ total tasks × 100 |
| Open Next Steps | concatenated `DE:Next steps` from incomplete tasks |
| Latest Notes | most recent `DE:Notes` from completed tasks |
| Touchpoint Type Breakdown | count per type for this project |

### 6d — Momentum Indicator

Rolling 30/30 window, computed regardless of selected time filter:
- **↑ Trending** — more touchpoints in last 30 days than prior 30 days
- **→ Steady** — equal or within 1 touchpoint
- **↓ Stalled** — fewer touchpoints, OR no touchpoint in 45+ days

### 6e — Touchpoint Type Breakdown (global)

Count all tasks by `DE:TPS Touchpoint Type` for the donut/bar chart.
Groups: Executive, Technical, Workshop, Demo, Partner, Other.

### 6f — Account Sorting

Default: sort by pipeline value (highest first).
Accounts with no pipeline value sort last (not hidden).
Secondary sort: by last touchpoint date (most recent first) within same pipeline tier.

---

## Step 7: Load Field Impact Data (Non-Sales Work)

**Read `references/field-impact.md` in full before this step.**

Field impact items live in the dashboard's own storage — not Workfront. The persistence layer
(`window.storage` on Claude, `localStorage` + Export/Import JSON elsewhere) is defined in
`references/field-impact.md`.

At build time, ask the user for any non-sales contributions to include (or for a previously
exported `field-impact-items.json`) and embed them as `FIELD_IMPACT_INITIAL`. **If none are
provided (first run):** start with an empty panel and tell the user: "Add your non-sales
contributions with the + Add / Edit button. Export JSON to keep a backup." Never insert
example or someone else's items.

---

## Step 8: Draft Both Executive Summaries for Review

Draft **two separate summaries** and present them together. Do not build HTML until both are approved.

### Summary 1: Account Portfolio (TPS-based)
3–5 sentences covering: scope (accounts, pipeline, window) → executive depth (C-suite TPs, named accounts) → strategic breadth (multi-product, multi-industry, team depth) → momentum + completion rate → one bridge sentence referencing field impact work.

### Summary 2: Field Impact (non-sales)
Draft this yourself at build time from the items provided; it is embedded as static text
(no AI call happens when the dashboard is opened). 3–4 sentences covering: volume + categories (X skills, Y sessions, Z talk tracks) → reach and multiplier (who enabled, how many) → strategic value for field and customers → what's in progress and why it matters.

See `references/field-impact.md` for the full prompt template and example output for Summary 2.

Present both labeled clearly and say:
> "Here are your two exec summary drafts — edit either one, then say **approve both** when ready."

Wait for explicit approval of both before building HTML. Both summaries are AI drafts: keep
the "AI-generated draft — reviewed by [user]" label on them in the dashboard. Only state
facts present in the data or supplied by the user; do not invent reach, outcomes, or
customer usage claims.

---

## Step 9: Build the HTML Dashboard

Read `references/dashboard-layout.md` for all component specs and code patterns.

### Panel structure:

```
┌─────────────────────────────────────────────────────────┐
│  HEADER: Name · Title · "Evangelist Impact Dashboard"   │
│  Adobe wordmark · Generated date                        │
├─────────────────────────────────────────────────────────┤
│  FILTER BAR: Year | Q1 | Q2 | Q3 | Q4 | 30d | 90d     │
├─────────────────────────────────────────────────────────┤
│  KPI STRIP (8 cards)                                    │
│  Accounts · Pipeline · Total TP · Exec TP · Pending    │
│  Completion% · Docs · Team Members Engaged             │
├─────────────────┬───────────────────────────────────────┤
│  EXEC SUMMARY   │  MOMENTUM BREAKDOWN                   │
│  (editable)     │  ↑/→/↓ counts + bars + accounts      │
├─────────────────┴───────────────────────────────────────┤
│  ACCOUNT PORTFOLIO TABLE (sortable columns)             │
│  Account | DR# | Seg | Industry | Stage | Close Date   │
│  Pipeline | TPs | Last Touch | Days | Momentum | Docs  │
│  Products | Owner | Team Size                          │
│  [click to expand: Notes · Next Steps · TP breakdown]  │
├─────────────────────────────────────────────────────────┤
│  FIELD IMPACT PANEL (non-sales work, persisted)        │
│  KPI: Items · Delivered · In Progress · Reach · Score  │
│  Cards: Skills | Training | Talk Tracks | Content...   │
│  Field Impact Summary (AI-generated, editable)         │
├─────────────────────────────────────────────────────────┤
│  TOUCHPOINT ACTIVITY CHART (monthly bar chart)         │
├──────────────────────────┬──────────────────────────────┤
│  TOUCHPOINT TYPE MIX     │  INDUSTRY / SEGMENT MIX      │
│  (donut by type group)   │  (horizontal bars)            │
├─────────────────────────────────────────────────────────┤
│  NEXT STEPS PANEL (open next steps across accounts)     │
├─────────────────────────────────────────────────────────┤
│  DOCUMENT COVERAGE (accounts with/without attached docs)│
└─────────────────────────────────────────────────────────┘
```

### Key design rules:
- Background: `#F5F5F5` page, `#FFFFFF` cards
- Header bar: `#EB1000` (Adobe red), white text
- KPI left borders: `#EB1000`
- Momentum: `#22C55E` (↑), `#F59E0B` (→), `#EF4444` (↓)
- Stage badges: color-coded (see field-fallbacks.md)
- Font: system-ui / sans-serif
- All data embedded as JS constants — no network calls (no fetch, no external scripts, fonts,
  or AI API calls) when the dashboard is opened
- Footer on every dashboard: "Internal — contains customer account data. AI-generated;
  verify figures before sharing." plus a Hide Account Names toggle (see dashboard-layout.md)
- Filter controls: drive JS re-computation, no re-fetch
- Account row click: expands inline drawer with full notes, next steps, touchpoint type breakdown
- Days to close: green if >60, amber if 30–60, red if <30 or past due
- Days since last touch: green if <14, amber if 14–30, red if >30
- Print-ready: `@media print` hides filters and interactive controls
- "Last updated" timestamp visible in header

---

## Step 10: Deliver and Offer Follow-On Actions

Deliver: on Claude, publish as an artifact; on GitHub Copilot (or any host without artifacts),
save `evangelist-impact-dashboard.html` in the workspace and tell the user to open it in a
browser. Never state the dashboard is ready unless the data fetch and HTML build succeeded.

After delivering:
1. Confirm: "Your dashboard is ready. The exec summary is live-editable in the top panel. Please verify pipeline figures and notes before sharing."
2. If an Adobe presentation skill is available (e.g. `adobe-presentation`): offer an Adobe-branded PowerPoint version.
3. If a TPS logging skill is available (e.g. `gandalf-ish`, `tps-task-manager`) and the user chose Detailed: offer to log open next steps as TPS tasks.
4. If a Mutual Action Plan skill is available (e.g. `mutual-action-plan`): offer it for accounts that look ready.
Skip any offer whose skill is not available; do not mention it.

---

## Data Fetch Strategy

**Parallelism**: Run Steps 1–2 first. Once projects are resolved, run Steps 3–5 in parallel.
**Timeout handling**: If `DE:` custom field queries timeout, parse from project title and continue. Never block the dashboard on a field timeout.
**Large portfolios (50+ accounts)**: Cap document fetch at top 20 by pipeline value. Show "Document data partial — top 20 accounts" notice.
**Empty state**: If no projects found, show "No active TPS accounts found. Check that your Workfront connection is active and that you have tasks assigned."

---

## Edge Cases

| Scenario | Handling |
|---|---|
| No projects found | Empty state with setup guidance |
| No pipeline values anywhere | Sort by touchpoint count; omit pipeline KPI |
| No DE: fields (all empty) | Parse title; show "TPS data incomplete" badge |
| Project title doesn't match naming convention | Use project name as-is; skip parsing |
| Task has no touchpoint type | Label "Unclassified" |
| Close date in the past | Show "Past Due" badge in red |
| More than 50 accounts | Paginate table (25/page); cap doc fetch at top 20 |
| Exec summary not approved | Do not build HTML — wait |
| Document fetch fails | Skip doc count for that project; show "—" |
| Workfront API error on some calls | Show partial dashboard + error banner listing what is missing |
| Workfront MCP missing / not signed in | Stop; explain setup (Host Requirements). No empty dashboard |
| Browser storage unavailable | Field Impact works in memory; show banner "Changes won't persist — use Export JSON" |

---

## References

- `references/field-fallbacks.md` — Graceful degradation, title parsing rules, stage/status normalization
- `references/metric-computations.md` — All metric formulas, momentum algorithm, executive touchpoint classification, JS filter logic
- `references/dashboard-layout.md` — Full HTML/CSS/JS component specs, embedded data structure, all panel code patterns
- `references/field-impact.md` — Non-sales work data model, host-aware storage layer, card rendering, modal editor, exec summary prompt, generic example item
