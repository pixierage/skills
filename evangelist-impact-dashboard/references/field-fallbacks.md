# Field Fallbacks & Normalization Reference

## Project Title Parsing (CRITICAL)

TPS project names follow a naming convention that encodes key data.
Always parse the title — it's often more reliable than custom fields.

**Pattern:** `DR[number] - [Account Name] - [Segment] - [Products]`

**Examples:**
- `DR00000000 - Example Corp - ENT - AEP, AJO`
- `DR4645548 - Armstrong World Industries - MID - AEM Assets, Sites`
- `DR4704004 - Carter's - ENT - GenStudio, Firefly`

**Parsing rules:**

```javascript
function parseProjectTitle(name) {
  const parts = name.split(' - ');
  return {
    drNumber:    parts[0]?.match(/DR\d+/)?.[0] || null,
    accountName: parts[1]?.trim() || null,
    segment:     parts[2]?.trim() || null,
    products:    parts[3]?.split(',').map(p => p.trim()).filter(Boolean) || []
  };
}
```

**Segment codes:**
| Code | Label |
|---|---|
| ENT | Enterprise |
| MID | Mid-Market |
| SMB | Small Business |
| PUB | Public Sector |
| FSI | Financial Services |
| HLS | Healthcare & Life Sciences |

---

## Custom Field Fallback Priority

For each data point, resolve in this order:

| Data Point | Priority 1 | Priority 2 | Priority 3 | If all empty |
|---|---|---|---|---|
| Account name | `DE:Account name` | Parse from title (part 2) | Project `name` | Show "Unknown Account" |
| DR number | `DE:DR Number` | Parse from title (part 1) | — | Show "—" |
| Products | `DE:Products` | Parse from title (part 4) | Infer from task names | Show "—" |
| Stage | `DE:Stage` | — | — | Show "Not set" (gray) |
| Industry | `DE:Industry` | Segment code mapping | — | Show "—" |
| Close date | `DE:Close Date` | `plannedCompletionDate` | — | Show "TBD" |
| Pipeline value | Not in TPS natively | Infer from segment (see below) | — | Show "—" |

---

## Pipeline Value Inference

TPS does not store pipeline value as a confirmed field. Strategies:

1. **If `DE:Products` + segment available**: reference the `references/pipeline-inference.md` lookup table (add this file when actual values are known from CRM)
2. **If not available**: show "—" in pipeline column; exclude from sum; show "Pipeline data not available in TPS — sync with your AE" notice
3. **Never fabricate a number** — pipeline must come from real data or be clearly marked as estimated

---

## Deal Stage Normalization

`DE:Stage` values vary — normalize for display:

| Raw value (any case) | Display label | Badge color |
|---|---|---|
| discovery, disc, 1, stage 1 | Discovery | `#3B82F6` (blue) |
| evaluation, eval, 2, stage 2 | Evaluation | `#8B5CF6` (purple) |
| validation, val, 3, stage 3 | Validation | `#F59E0B` (amber) |
| negotiation, neg, 4, stage 4 | Negotiation | `#F97316` (orange) |
| proposal, prop | Proposal | `#F59E0B` (amber) |
| closed won, cw, won | Closed Won | `#22C55E` (green) |
| closed lost, cl, lost | Closed Lost | `#9CA3AF` (gray) |
| on hold, hold | On Hold | `#9CA3AF` (gray) |
| not set, empty | Not Set | `#E5E7EB` (light gray) |

Matching: case-insensitive substring match.

---

## Touchpoint Type Groupings (for charts)

Group the 26 touchpoint types into 6 display categories:

| Group | Label | Color | Types |
|---|---|---|---|
| executive | Executive | `#EB1000` | Executive Pitch, Business Case Presentation, CEC/Adobe Day/SBR, Vision Planning Workshop, Technical Account Review |
| technical | Technical | `#3B62FB` | Architecture Review, Security Review, Proof of Concept, Prototype, Product Trial, Hands-on Lab |
| workshop | Workshop | `#F5C400` | Use Case Workshop, Customer Journey, Vision Demo, Discovery, Vision Planning Workshop |
| demo | Demo | `#0FB1C0` | Live Demo, Repeatable Demo, 1:Many Demo |
| partner | Partner & Events | `#9A47E2` | Partner Engagement, Marketing Events, NSOM, NSTA |
| other | Other | `#9CA3AF` | Customer Meeting, Internal Alignment, Post-Sales Support, RFX Advisory, Unclassified |

---

## Product Display Names

Normalize product strings for consistent display:

| Raw value | Display name |
|---|---|
| AEP, Experience Platform | Adobe Experience Platform |
| RTCDP, Real-Time CDP, CDP | Adobe Real-Time CDP |
| AJO, Journey Optimizer | Adobe Journey Optimizer |
| AEM, AEM Sites, Sites, Edge Delivery | Adobe Experience Manager |
| AEM Assets, Assets | Adobe Experience Manager Assets |
| GenStudio, GS4PM | Adobe GenStudio |
| Workfront, WF | Adobe Workfront |
| Analytics, AA, Adobe Analytics | Adobe Analytics |
| CJA, Customer Journey Analytics | Adobe Customer Journey Analytics |
| Target | Adobe Target |
| Marketo, Marketo Engage | Adobe Marketo Engage |
| Firefly | Adobe Firefly |
| Express | Adobe Express |
| Frame.io, Frame | Frame.io |
| Mix Modeler, MMM | Adobe Mix Modeler |

---

## Days Calculations

```javascript
function daysSince(dateStr) {
  if (!dateStr) return null;
  return Math.floor((Date.now() - new Date(dateStr).getTime()) / 86400000);
}

function daysUntil(dateStr) {
  if (!dateStr) return null;
  return Math.floor((new Date(dateStr).getTime() - Date.now()) / 86400000);
}
```

**Days since last touch thresholds:**
- < 14 days → green `#22C55E`
- 14–30 days → amber `#F59E0B`
- > 30 days → red `#EF4444`
- null → gray `#9CA3AF`, label "Never"

**Days to close thresholds:**
- > 60 days → green
- 30–60 days → amber
- < 30 days → red
- Negative (past due) → red + "Past Due" label
- null → gray "TBD"

---

## Document Count Display

| Count | Display |
|---|---|
| 0 | "No docs ⚠️" (amber) |
| 1–3 | "X docs" (gray) |
| 4–9 | "X docs" (green) |
| 10+ | "X docs ★" (green, star = well-documented) |
| fetch failed | "—" |

---

## Team Size Interpretation (for dashboard tooltips)

| Unique team members on project | Interpretation |
|---|---|
| 1 (self only) | Solo engagement |
| 2–3 | Core team |
| 4–6 | Multi-threaded |
| 7+ | Full account team — high strategic depth |
