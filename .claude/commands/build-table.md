---
description: Build a complete table slide interactively. Usage: /build-table <type> where type is one of: data, compare, metrics, checklist, alerts. Example: /build-table metrics
---

The user wants to build a table slide. Their request: $ARGUMENTS

## STEP 1 — Parse and confirm the table type

Extract the type from the arguments. Valid types: `data`, `compare`, `metrics`, `checklist`, `alerts`.

If no type was given or the type is unclear, show this menu and ask:

```
Which type of table do you need?

  data       — General data rows with a colored header
               Use for: pipeline runs, dataset stats, cost breakdowns
  
  compare    — Feature comparison matrix with ✓ ✗ ~ symbols
               Use for: tool selection, vendor comparison, option analysis
  
  metrics    — KPI dashboard with colored delta and badge status
               Use for: model performance, business KPIs, SLA tracking
  
  checklist  — Task list with status icons per row
               Use for: release checklist, sprint tasks, go-live plan
  
  alerts     — Operations alert feed with severity stripes
               Use for: monitoring dashboard, incident review, system health

Type the name of the table type you want.
```

Wait for the user's selection.

---

## STEP 2 — Gather content

Ask for the content. Tailor the question to the table type:

**For `data`:**
```
Tell me:
1. Slide title
2. Column names (e.g. "Pipeline, Status, Duration, Records, Cost")
3. 4–8 rows of data — paste them or describe them
```

**For `compare`:**
```
Tell me:
1. Slide title
2. What are you comparing? (e.g. "Pinecone vs Weaviate vs Chroma")
3. What features/attributes go in the rows? (5–10 features)
4. For each feature × tool, is it: ✓ (yes), ✗ (no), or ~ (partial)?
```

**For `metrics`:**
```
Tell me:
1. Slide title (e.g. "Model KPIs — Week 22")
2. Column names (typically: Metric, Value, Delta, Status)
3. 4–8 metrics — for each give me:
   - Metric name
   - Current value (e.g. "96.4%", "312ms")
   - Delta (e.g. "+2.1%", "-15ms", "0%")
   - Delta direction: up (positive/green), down (negative/red), or flat
   - Status: On Track / Watch / Alert / Stable
```

**For `checklist`:**
```
Tell me:
1. Slide title (e.g. "Release Checklist — v2.1")
2. Column names (typically: Item, Owner, Due, Status)
3. 5–10 checklist items — for each:
   - Item description
   - Owner name/team
   - Due date or milestone
   - Status: done (✓), in-progress (↻), blocked (✗), not-started (–)
4. Do any rows need a background tint?
   - Green tint: rows that are fully complete
   - Red tint: rows that are blocked
   - Faded: rows that are skipped/cancelled
   (If yes, I will use an HTML table instead of markdown)
```

**For `alerts`:**
```
Tell me:
1. Slide title (e.g. "Active Alerts — Prod")
2. 4–8 alert rows — for each:
   - Severity: CRIT, WARN, INFO, or OK
   - Alert name (short, e.g. "P99 Spike")
   - Description (one line)
   - Source service (e.g. "inference-svc")
   - Timestamp (e.g. "09:11")
3. Should rows have colored left-stripe borders?
   (If yes, I will use HTML table — much better visual result)
```

---

## STEP 3 — Build the slide markdown

Read `.claude/rules/03-table-styling.md` for the exact class names and structure.

Build the complete slide using the correct layout and slot structure:

**Always include a `::header::` slot** with the title and optional subtitle above the table.

**For `metrics` and `compare` with no row states** — markdown table is fine, insert HTML spans for badges/deltas inline.

**For `checklist` with row states or `alerts`** — build an HTML `<table>`. Markdown `|` syntax cannot add classes to `<tr>` elements.

**Span reference (copy these exactly — wrong class names will not style):**

Metrics:
- `<span class="up">▲ 2.1%</span>`
- `<span class="down">▼ 15ms</span>`
- `<span class="flat">– 0%</span>`
- `<span class="badge badge-green">On Track</span>`
- `<span class="badge badge-yellow">Watch</span>`
- `<span class="badge badge-red">Alert</span>`
- `<span class="badge badge-blue">Stable</span>`

Checklist:
- `<span class="tick">✓</span>`
- `<span class="cross">✗</span>`
- `<span class="spin">↻</span>`
- `<span class="dash">–</span>`

Alerts:
- `<span class="sev sev-crit">CRIT</span>`
- `<span class="sev sev-warn">WARN</span>`
- `<span class="sev sev-info">INFO</span>`
- `<span class="sev sev-ok">OK</span>`

Row classes (HTML table only):
- Checklist: `<tr class="done">`, `<tr class="block">`, `<tr class="skip">`
- Alerts: `<tr class="crit">`, `<tr class="warn">`, `<tr class="info">`, `<tr class="ok">`

---

## STEP 4 — Append to slides.md

Use the Edit tool to append the new slide at the end of `slides.md` (before the `end` layout if present).

After appending, confirm:
```bash
grep -n "layout: table-" /Users/varunpritham/Desktop/my-slides/slides.md
```

Tell the user the slide number and remind them:
> "The table styling comes from `my-theme/styles/index.css` — it is applied automatically. No extra CSS is needed in the slide itself."
