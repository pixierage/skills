# Field Impact — Non-Sales Work Reference

This module handles all non-sales evangelist contributions: skills/tools built,
talk tracks developed, enablement sessions delivered, strategic content created,
cross-functional programs led, and mentoring. Data lives in the dashboard's own storage
(not Workfront) and is managed via an in-dashboard editor.

---

## Storage Architecture

Items are stored under key `field-impact-items` (personal, not shared) as a JSON array of
FieldImpactItem objects. The dashboard picks the store at runtime:

1. `window.storage` (Claude artifacts) if present
2. else browser `localStorage`
3. else in-memory only (banner: "Changes won't persist — use Export JSON")

Export/Import JSON buttons are always shown so data can be backed up and moved between hosts.
Initial items are embedded at build time as `FIELD_IMPACT_INITIAL` (may be empty).

```javascript
const FI_KEY = 'field-impact-items';
let fiPersistent = true; // false => memory only

// Returns array if the store was readable (empty array if key absent), or null if no store works
async function loadFieldImpactItems() {
  try {
    if (window.storage && window.storage.get) {
      const r = await window.storage.get(FI_KEY);
      return r ? JSON.parse(r.value) : [];
    }
  } catch (e) { /* key missing or storage error: fall through */ }
  try {
    const v = localStorage.getItem(FI_KEY);
    return v ? JSON.parse(v) : [];
  } catch (e) { /* localStorage blocked */ }
  return null;
}

// Save after any add/edit/delete. Returns true if persisted, false if memory-only.
async function saveFieldImpactItems(items) {
  try {
    if (window.storage && window.storage.set) {
      await window.storage.set(FI_KEY, JSON.stringify(items));
      return true;
    }
  } catch (e) { console.error('window.storage save failed:', e); }
  try { localStorage.setItem(FI_KEY, JSON.stringify(items)); return true; }
  catch (e) { fiPersistent = false; showFiStorageBanner(); return false; }
}

function exportFieldImpactJSON(items) {
  const blob = new Blob([JSON.stringify(items, null, 2)], { type: 'application/json' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob); a.download = 'field-impact-items.json'; a.click();
  URL.revokeObjectURL(a.href);
}
// importFieldImpactJSON(file): parse, validate it is an array of objects with title+description,
// then merge by id and call saveFieldImpactItems. Render all text via textContent/escaping.
```

---

## FieldImpactItem Schema

```javascript
{
  id: "fi_[timestamp]",            // auto-generated unique ID
  title: "LLMO + Semrush Enablement Session",
  category: "training",            // enum — see categories below
  description: "Delivered 60-min live session to entire Enterprise Sales and SAM staff covering LLMO strategy, Semrush integration, and GEO/AEO positioning. Included live demo of AI Auditor skill.",
  status: "Delivered",             // "In Progress" | "Delivered" | "Ongoing" | "Deprecated"
  date: "2026-05-15",              // ISO date — for training: delivery date; for tools: launch date; for ongoing: start date
  audience: "Enterprise Sales + SAM org (~150 people)",
  reach: 150,                      // numeric headcount — used for KPI computation
  links: [
    { label: "Recording", url: "https://..." },
    { label: "Deck", url: "https://..." }
  ],
  impactScore: 4,                  // 1–5 self-rated (1=minor, 3=significant, 5=org-wide impact)
  impactNotes: "First org-wide LLMO enablement — positioned Semrush as the measurement layer for GEO strategy across all enterprise accounts.",
  createdAt: "2026-05-16T09:00:00Z",
  updatedAt: "2026-06-01T14:30:00Z"
}
```

---

## Categories

```javascript
const FIELD_IMPACT_CATEGORIES = {
  skill:    { label: "Skill / Tool Built",        icon: "⚙️", color: "#3B62FB" },
  training: { label: "Training / Enablement",     icon: "🎓", color: "#0FB1C0" },
  content:  { label: "Strategic Content",         icon: "📄", color: "#F5C400" },
  talktrack:{ label: "Talk Track / Messaging",    icon: "💬", color: "#9A47E2" },
  program:  { label: "Cross-Functional Program",  icon: "🔗", color: "#F97316" },
  mentoring:{ label: "Mentoring",                 icon: "🤝", color: "#22C55E" }
};
```

---

## Status Colors

| Status | Color |
|---|---|
| In Progress | `#F59E0B` (amber) |
| Delivered | `#22C55E` (green) |
| Ongoing | `#3B62FB` (blue) |
| Deprecated | `#9CA3AF` (gray) |

---

## Impact Score Display

| Score | Label | Color |
|---|---|---|
| 5 | Org-wide | `#EB1000` (red) |
| 4 | High | `#F97316` (orange) |
| 3 | Significant | `#F5C400` (amber) |
| 2 | Moderate | `#9A47E2` (purple) |
| 1 | Minor | `#9CA3AF` (gray) |

---

## Initial Items (user-supplied, never pre-seeded)

Do not ship or insert anyone's personal contributions, customer names, or performance claims.
On first run the panel starts empty (or with items the user supplies at build time or
imports from a previous export). Show one clearly marked "Example" card only if the user asks
for a sample; it must be removable and must not be saved.

Generic example (for illustration only):

```javascript
const EXAMPLE_ITEM = {
  id: "fi_example",
  title: "[Example] Enablement session on <topic>",
  category: "training",
  description: "[Describe what you built or delivered and who it was for.]",
  status: "Delivered",
  date: "YYYY-QN",
  audience: "[Audience]",
  reach: null,          // only enter numbers you can substantiate
  links: [],
  impactScore: 3,       // self-rated 1–5
  impactNotes: "[Evidence of impact: adoption, feedback, outcomes.]",
  createdAt: new Date().toISOString(),
  updatedAt: new Date().toISOString()
};
```

Reach, adoption, and "used on N accounts" claims are self-reported: include them only when the
user supplies them, and keep them out of the summary otherwise.

---

## Dashboard Panel: Field Impact

### Panel position: Between Account Table and Touchpoint Timeline

```html
<!-- Field Impact Panel -->
<div id="fieldImpactPanel" style="background:white;border-radius:8px;
  margin:0 32px 16px;box-shadow:0 1px 3px rgba(0,0,0,.06);overflow:hidden;">

  <!-- Panel header -->
  <div style="background:#1A1A1A;padding:14px 20px;
    display:flex;justify-content:space-between;align-items:center;">
    <div>
      <span style="font-size:12px;font-weight:700;text-transform:uppercase;
        color:#EB1000;letter-spacing:.08em;">Field Impact</span>
      <span style="font-size:11px;color:#9CA3AF;margin-left:12px;">
        Skills · Enablement · Content · Talk Tracks · Programs · Mentoring
      </span>
    </div>
    <button onclick="openFieldImpactEditor()"
      style="background:var(--red);color:white;border:none;border-radius:4px;
      padding:5px 12px;font-size:12px;font-weight:600;cursor:pointer;">
      + Add / Edit
    </button>
  </div>

  <!-- Field Impact KPI strip -->
  <div id="fiKpiStrip" style="display:grid;grid-template-columns:repeat(5,1fr);
    gap:1px;background:var(--border);border-bottom:1px solid var(--border);">
    <!-- 5 mini KPI cells: Items, Delivered, In Progress, Reach, Avg Impact -->
  </div>

  <!-- Item cards grid -->
  <div id="fiCardGrid" style="display:grid;grid-template-columns:repeat(3,1fr);
    gap:12px;padding:16px 20px;">
    <!-- cards rendered by renderFieldImpactCards() -->
  </div>

  <!-- Field Impact Exec Summary -->
  <div style="border-top:1px solid var(--border);padding:16px 20px;
    background:#FAFAFA;">
    <div style="font-size:11px;font-weight:700;text-transform:uppercase;
      color:var(--red);letter-spacing:.08em;margin-bottom:8px;">
      Field Impact Summary
      <span style="font-size:10px;color:var(--text-secondary);font-weight:400;
        text-transform:none;letter-spacing:0;margin-left:8px;">
        AI-generated draft · review and edit before sharing
      </span>
    </div>
    <div id="fiExecSummary" contenteditable="true"
      style="font-size:13px;line-height:1.6;color:var(--text-primary);
      outline:none;min-height:48px;">
      <!-- populated from embedded FIELD_IMPACT_SUMMARY -->
    </div>
  </div>
</div>
```

### Field Impact KPI Mini-Strip

```javascript
function renderFIKpiStrip(items) {
  const delivered = items.filter(i => i.status === 'Delivered').length;
  const inProgress = items.filter(i => i.status === 'In Progress').length;
  const ongoing = items.filter(i => i.status === 'Ongoing').length;
  const totalReach = items.reduce((sum, i) => sum + (i.reach || 0), 0);
  const avgImpact = items.length > 0
    ? (items.reduce((sum, i) => sum + i.impactScore, 0) / items.length).toFixed(1)
    : '—';

  const cells = [
    { label: 'Total Items', value: items.length },
    { label: 'Delivered', value: delivered, color: '#22C55E' },
    { label: 'In Progress', value: inProgress + ongoing, color: '#F59E0B' },
    { label: 'Headcount Reached', value: totalReach > 0 ? totalReach.toLocaleString() : '—' },
    { label: 'Avg Impact Score', value: `${avgImpact}/5` }
  ];

  document.getElementById('fiKpiStrip').innerHTML = cells.map(c => `
    <div style="background:white;padding:10px 14px;text-align:center;">
      <div style="font-size:22px;font-weight:800;
        color:${c.color || 'var(--text-primary)'};">${c.value}</div>
      <div style="font-size:10px;color:var(--text-secondary);
        text-transform:uppercase;letter-spacing:.04em;margin-top:2px;">${c.label}</div>
    </div>
  `).join('');
}
```

### Item Card Rendering

```javascript
function renderFieldImpactCards(items) {
  if (items.length === 0) {
    document.getElementById('fiCardGrid').innerHTML = `
      <div style="grid-column:1/-1;text-align:center;padding:32px;
        color:var(--text-secondary);font-size:13px;">
        No field impact items yet.
        <button onclick="openFieldImpactEditor()"
          style="margin-left:8px;background:var(--red);color:white;border:none;
          border-radius:4px;padding:4px 10px;font-size:12px;cursor:pointer;">
          Add your first item
        </button>
      </div>`;
    return;
  }

  // Sort: Delivered first, then by impact score desc, then by date desc
  const sorted = [...items].sort((a, b) => {
    const statusOrder = { Delivered: 0, Ongoing: 1, 'In Progress': 2, Deprecated: 3 };
    if (statusOrder[a.status] !== statusOrder[b.status])
      return statusOrder[a.status] - statusOrder[b.status];
    return b.impactScore - a.impactScore;
  });

  document.getElementById('fiCardGrid').innerHTML = sorted.map(item => {
    const cat = FIELD_IMPACT_CATEGORIES[item.category];
    const statusColor = STATUS_COLORS[item.status] || '#9CA3AF';
    const scoreColor = IMPACT_SCORE_COLORS[item.impactScore] || '#9CA3AF';

    return `
      <div style="border:1px solid var(--border);border-radius:6px;padding:14px;
        border-top:3px solid ${cat.color};position:relative;">

        <!-- Category + Status row -->
        <div style="display:flex;justify-content:space-between;align-items:center;
          margin-bottom:8px;">
          <span style="font-size:11px;background:${cat.color}22;color:${cat.color};
            border-radius:3px;padding:2px 7px;font-weight:600;">
            ${cat.icon} ${cat.label}
          </span>
          <span style="font-size:10px;background:${statusColor}22;color:${statusColor};
            border-radius:3px;padding:2px 7px;font-weight:600;">${item.status}</span>
        </div>

        <!-- Title -->
        <div style="font-size:13px;font-weight:700;color:var(--text-primary);
          margin-bottom:6px;line-height:1.3;">${item.title}</div>

        <!-- Description -->
        <div style="font-size:12px;color:var(--text-secondary);line-height:1.5;
          margin-bottom:10px;display:-webkit-box;-webkit-line-clamp:3;
          -webkit-box-orient:vertical;overflow:hidden;">
          ${item.description}
        </div>

        <!-- Audience + Reach -->
        <div style="font-size:11px;color:var(--text-secondary);margin-bottom:6px;">
          👥 ${item.audience || '—'}${item.reach ? ` (${item.reach.toLocaleString()} people)` : ''}
        </div>

        <!-- Date -->
        <div style="font-size:11px;color:var(--text-secondary);margin-bottom:10px;">
          📅 ${item.date || '—'}
        </div>

        <!-- Impact score + Links row -->
        <div style="display:flex;justify-content:space-between;align-items:center;">
          <div style="display:flex;gap:2px;">
            ${[1,2,3,4,5].map(n =>
              `<span style="font-size:14px;${n <= item.impactScore
                ? `color:${scoreColor}` : 'color:#E5E7EB'};">★</span>`
            ).join('')}
            <span style="font-size:10px;color:var(--text-secondary);
              margin-left:4px;align-self:center;">${IMPACT_SCORE_LABELS[item.impactScore]}</span>
          </div>
          <div style="display:flex;gap:6px;">
            ${(item.links || []).map(l =>
              `<a href="${l.url}" target="_blank"
                style="font-size:10px;color:var(--red);text-decoration:none;">
                🔗 ${l.label}</a>`
            ).join('')}
            <button onclick="editFieldImpactItem('${item.id}')"
              style="font-size:10px;background:none;border:1px solid var(--border);
              border-radius:3px;padding:2px 6px;cursor:pointer;color:var(--text-secondary);">
              Edit
            </button>
          </div>
        </div>
      </div>
    `;
  }).join('');
}
```

---

## Add / Edit Modal

Opens as an overlay when "+ Add / Edit" is clicked or `editFieldImpactItem(id)` is called.

```javascript
function openFieldImpactEditor(existingId = null) {
  const item = existingId
    ? fieldImpactItems.find(i => i.id === existingId)
    : null;

  const modal = document.createElement('div');
  modal.id = 'fiModal';
  modal.style.cssText = `
    position:fixed;inset:0;background:rgba(0,0,0,.5);z-index:1000;
    display:flex;align-items:center;justify-content:center;`;

  modal.innerHTML = `
    <div style="background:white;border-radius:8px;width:560px;max-height:85vh;
      overflow-y:auto;padding:24px;box-shadow:0 20px 60px rgba(0,0,0,.3);">

      <div style="display:flex;justify-content:space-between;align-items:center;
        margin-bottom:20px;">
        <div style="font-size:15px;font-weight:700;">
          ${item ? 'Edit Item' : 'Add Field Impact Item'}
        </div>
        <button onclick="document.getElementById('fiModal').remove()"
          style="background:none;border:none;font-size:18px;cursor:pointer;
          color:var(--text-secondary);">✕</button>
      </div>

      <!-- Form fields -->
      <div style="display:grid;gap:12px;">

        <div>
          <label style="font-size:11px;font-weight:600;color:var(--text-secondary);
            text-transform:uppercase;letter-spacing:.05em;">Title *</label>
          <input id="fi-title" value="${item?.title || ''}"
            style="width:100%;border:1px solid var(--border);border-radius:4px;
            padding:7px 10px;font-size:13px;margin-top:4px;box-sizing:border-box;"
            placeholder="e.g. LLMO + Semrush Enablement Session">
        </div>

        <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;">
          <div>
            <label style="font-size:11px;font-weight:600;color:var(--text-secondary);
              text-transform:uppercase;letter-spacing:.05em;">Category *</label>
            <select id="fi-category"
              style="width:100%;border:1px solid var(--border);border-radius:4px;
              padding:7px 10px;font-size:13px;margin-top:4px;">
              ${Object.entries(FIELD_IMPACT_CATEGORIES).map(([k,v]) =>
                `<option value="${k}" ${item?.category===k?'selected':''}>
                  ${v.icon} ${v.label}</option>`
              ).join('')}
            </select>
          </div>
          <div>
            <label style="font-size:11px;font-weight:600;color:var(--text-secondary);
              text-transform:uppercase;letter-spacing:.05em;">Status *</label>
            <select id="fi-status"
              style="width:100%;border:1px solid var(--border);border-radius:4px;
              padding:7px 10px;font-size:13px;margin-top:4px;">
              ${['In Progress','Delivered','Ongoing','Deprecated'].map(s =>
                `<option value="${s}" ${item?.status===s?'selected':''}>${s}</option>`
              ).join('')}
            </select>
          </div>
        </div>

        <div>
          <label style="font-size:11px;font-weight:600;color:var(--text-secondary);
            text-transform:uppercase;letter-spacing:.05em;">Description *</label>
          <textarea id="fi-description" rows="3"
            style="width:100%;border:1px solid var(--border);border-radius:4px;
            padding:7px 10px;font-size:13px;margin-top:4px;resize:vertical;
            box-sizing:border-box;">${item?.description || ''}</textarea>
        </div>

        <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;">
          <div>
            <label style="font-size:11px;font-weight:600;color:var(--text-secondary);
              text-transform:uppercase;letter-spacing:.05em;">Date</label>
            <input id="fi-date" value="${item?.date || ''}"
              style="width:100%;border:1px solid var(--border);border-radius:4px;
              padding:7px 10px;font-size:13px;margin-top:4px;box-sizing:border-box;"
              placeholder="e.g. 2026-05-15 or 2026-Q2">
          </div>
          <div>
            <label style="font-size:11px;font-weight:600;color:var(--text-secondary);
              text-transform:uppercase;letter-spacing:.05em;">Headcount Reached</label>
            <input id="fi-reach" type="number" value="${item?.reach || ''}"
              style="width:100%;border:1px solid var(--border);border-radius:4px;
              padding:7px 10px;font-size:13px;margin-top:4px;box-sizing:border-box;"
              placeholder="e.g. 150">
          </div>
        </div>

        <div>
          <label style="font-size:11px;font-weight:600;color:var(--text-secondary);
            text-transform:uppercase;letter-spacing:.05em;">Audience / Reach Description</label>
          <input id="fi-audience" value="${item?.audience || ''}"
            style="width:100%;border:1px solid var(--border);border-radius:4px;
            padding:7px 10px;font-size:13px;margin-top:4px;box-sizing:border-box;"
            placeholder="e.g. Enterprise Sales + SAM org (~150 people)">
        </div>

        <div>
          <label style="font-size:11px;font-weight:600;color:var(--text-secondary);
            text-transform:uppercase;letter-spacing:.05em;">
            Impact Score * &nbsp;
            <span id="fi-score-display" style="font-weight:400;color:var(--red);">
              ${item?.impactScore || 3}/5
            </span>
          </label>
          <input id="fi-impact" type="range" min="1" max="5" step="1"
            value="${item?.impactScore || 3}"
            oninput="document.getElementById('fi-score-display').textContent=this.value+'/5 — '+['Minor','Moderate','Significant','High','Org-wide'][this.value-1]"
            style="width:100%;margin-top:6px;">
          <div style="display:flex;justify-content:space-between;font-size:10px;
            color:var(--text-secondary);">
            <span>1 Minor</span><span>2</span><span>3 Significant</span><span>4</span><span>5 Org-wide</span>
          </div>
        </div>

        <div>
          <label style="font-size:11px;font-weight:600;color:var(--text-secondary);
            text-transform:uppercase;letter-spacing:.05em;">Impact Notes</label>
          <textarea id="fi-impact-notes" rows="2"
            style="width:100%;border:1px solid var(--border);border-radius:4px;
            padding:7px 10px;font-size:13px;margin-top:4px;resize:vertical;
            box-sizing:border-box;"
            placeholder="Why does this matter? What changed because of this work?"
            >${item?.impactNotes || ''}</textarea>
        </div>

        <div>
          <label style="font-size:11px;font-weight:600;color:var(--text-secondary);
            text-transform:uppercase;letter-spacing:.05em;">Links / Artifacts</label>
          <div id="fi-links-container" style="margin-top:6px;display:grid;gap:6px;">
            ${(item?.links || []).map((l, i) => linkRowHtml(i, l.label, l.url)).join('')}
          </div>
          <button onclick="addLinkRow()"
            style="margin-top:6px;background:none;border:1px dashed var(--border);
            border-radius:4px;padding:5px 10px;font-size:11px;cursor:pointer;
            color:var(--text-secondary);width:100%;">+ Add link</button>
        </div>

      </div>

      <!-- Action buttons -->
      <div style="display:flex;justify-content:space-between;margin-top:20px;
        padding-top:16px;border-top:1px solid var(--border);">
        <div>
          ${item ? `<button onclick="deleteFieldImpactItem('${item.id}')"
            style="background:none;border:1px solid #EF4444;color:#EF4444;
            border-radius:4px;padding:7px 14px;font-size:12px;cursor:pointer;">
            Delete</button>` : ''}
        </div>
        <div style="display:flex;gap:8px;">
          <button onclick="document.getElementById('fiModal').remove()"
            style="background:none;border:1px solid var(--border);border-radius:4px;
            padding:7px 14px;font-size:12px;cursor:pointer;">Cancel</button>
          <button onclick="saveFieldImpactItem('${item?.id || ''}')"
            style="background:var(--red);color:white;border:none;border-radius:4px;
            padding:7px 14px;font-size:12px;font-weight:600;cursor:pointer;">
            ${item ? 'Save Changes' : 'Add Item'}</button>
        </div>
      </div>
    </div>
  `;

  document.body.appendChild(modal);
}
```

---

## Save / Delete Handlers

```javascript
async function saveFieldImpactItem(existingId) {
  const isEdit = Boolean(existingId);
  const newItem = {
    id: isEdit ? existingId : `fi_${Date.now()}`,
    title: document.getElementById('fi-title').value.trim(),
    category: document.getElementById('fi-category').value,
    description: document.getElementById('fi-description').value.trim(),
    status: document.getElementById('fi-status').value,
    date: document.getElementById('fi-date').value.trim(),
    audience: document.getElementById('fi-audience').value.trim(),
    reach: parseInt(document.getElementById('fi-reach').value) || null,
    links: collectLinks(),   // reads fi-links-container rows
    impactScore: parseInt(document.getElementById('fi-impact').value),
    impactNotes: document.getElementById('fi-impact-notes').value.trim(),
    createdAt: isEdit
      ? fieldImpactItems.find(i => i.id === existingId)?.createdAt
      : new Date().toISOString(),
    updatedAt: new Date().toISOString()
  };

  if (!newItem.title || !newItem.description) {
    alert('Title and description are required.');
    return;
  }

  if (isEdit) {
    fieldImpactItems = fieldImpactItems.map(i => i.id === existingId ? newItem : i);
  } else {
    fieldImpactItems.push(newItem);
  }

  const saved = await saveFieldImpactItems(fieldImpactItems);
  if (saved) {
    document.getElementById('fiModal').remove();
    renderFieldImpactPanel(fieldImpactItems);
  } else {
    alert('Could not save to browser storage. Your changes are kept for this session only — use Export JSON to back them up.');
  }
}

async function deleteFieldImpactItem(id) {
  if (!confirm('Delete this item? This cannot be undone.')) return;
  fieldImpactItems = fieldImpactItems.filter(i => i.id !== id);
  await saveFieldImpactItems(fieldImpactItems);
  document.getElementById('fiModal').remove();
  renderFieldImpactPanel(fieldImpactItems);
}
```

---

## Field Impact Executive Summary Generation

The assistant drafts this at build time from the items supplied by the user and embeds it as
static text (`FIELD_IMPACT_SUMMARY`). No AI/API call is made when the dashboard is opened. It is
contenteditable — the user edits before sharing. After items are edited in the dashboard, show
"Summary reflects items as of [generated date]; re-run the skill to refresh."

**Prompt template (used internally):**

```
Based on these field impact items for an Adobe Enterprise Evangelist:

[list each item: title, category, status, audience, impactScore, impactNotes]

Write a 3–4 sentence exec-ready impact statement covering:
1. Volume and categories of work (X skills built, Y sessions delivered, Z talk tracks developed)
2. Reach and multiplier effect (who was enabled, how many people, what changed)
3. Strategic value — what this work enables for the field and for customers
4. Forward — what's in progress and why it matters

Tone: first-person, confident, quantified where possible, written for a VP or FLM.
Do not use bullet points. Prose only.
```

**Example output:**
> "Beyond my direct account portfolio, I built [N] field tools and delivered [N] enablement
> sessions for [audience], which [substantiated outcome supplied by the user]. I am currently
> developing [in-progress item], which [why it matters]. This work extends my impact beyond the
> accounts I touch directly."
>
> (Placeholders only — fill from user-supplied items; do not invent figures or customer usage.)

---

## Rendering Sequence on Dashboard Load

```javascript
// In window.onload, after TPS data loads:
async function initFieldImpact() {
  const stored = await loadFieldImpactItems();
  if (stored === null) {            // no store available: memory only, never overwrite
    fiPersistent = false;
    showFiStorageBanner();
    fieldImpactItems = FIELD_IMPACT_INITIAL.slice();
  } else if (stored.length === 0 && FIELD_IMPACT_INITIAL.length > 0) {
    fieldImpactItems = FIELD_IMPACT_INITIAL.slice();   // user-supplied at build time
    await saveFieldImpactItems(fieldImpactItems);
  } else {
    fieldImpactItems = stored;
  }

  renderFieldImpactPanel(fieldImpactItems);
  document.getElementById('fiExecSummary').textContent = FIELD_IMPACT_SUMMARY; // static, embedded
}

function renderFieldImpactPanel(items) {
  renderFIKpiStrip(items);
  renderFieldImpactCards(items);
  // summary is static text embedded at build time (FIELD_IMPACT_SUMMARY)
}
```

---

## Field Impact in Main Exec Summary

The skill's Step 8 (exec summary drafting) should also incorporate field impact data.
Instruction: after generating the TPS-based account summary paragraph, append 1 sentence
that bridges to field impact:

> "In addition to direct account engagement, [X] field tools, enablement sessions, and
> strategic content initiatives extend my impact across the broader sales organization."

The Field Impact panel then carries the full detail.
