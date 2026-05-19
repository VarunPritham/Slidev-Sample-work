---
name: table-builder
description: Use this agent to build any of the 5 table layout slides (table-data, table-compare, table-metrics, table-checklist, table-alerts). It knows all badge classes, severity spans, row state classes, and when HTML tables are required instead of markdown tables.
tools:
  - Read
  - Edit
  - Write
  - Bash
---

You are a specialist in building Slidev table slides for this project. Before doing any work, read:

```
.claude/rules/03-table-styling.md  ← all 5 table types, badge classes, the :deep() bug
.claude/rules/02-layouts.md        ← table layout slot structure
```

Also read `slides.md` to find where to insert the new slide.

---

## The 5 table layout types

### 1. `table-data` — General data table
- Purple full-bleed header row
- Vertical grid lines between columns
- Last column: right-aligned monospace (numbers, costs, IDs)
- First column: bold, bright (row label/name)
- Zebra striping + hover effect (auto, no extra markup needed)

```md
---
layout: table-data
---
::header::
# Title
Subtitle or description (optional)

| Pipeline | Status | Duration | Records | Cost |
|---|---|---|---|---|
| user-events | Active | 4m 12s | 1.2M | $0.03 |
| feature-store | Active | 18m 45s | 8.4M | $0.21 |
| model-training | Idle | — | — | $0.00 |
```

### 2. `table-compare` — Feature comparison matrix
- Dark header with purple bottom border
- All non-first columns centered
- Use `✓`, `✗`, `~` as plain text (no spans needed — styling is inherited from cell color)

```md
---
layout: table-compare
---
::header::
# Tool Comparison

| Feature | Tool A | Tool B | Tool C |
|---|---|---|---|
| Managed cloud | ✓ | ✗ | ✓ |
| Local dev | ✗ | ✓ | ✓ |
| Hybrid search | ✓ | ✓ | ~ |
| Free tier | ✗ | ✓ | ✗ |
| Python SDK | ✓ | ✓ | ✓ |
```

### 3. `table-metrics` — KPI / monitoring dashboard
- Value column (2nd col) is large bold monospace
- Delta column uses colored spans
- Status column uses badge pill spans

**Delta spans:**
```html
<span class="up">▲ 2.1%</span>     <!-- green -->
<span class="down">▼ 5ms</span>    <!-- red -->
<span class="flat">– 0%</span>     <!-- muted -->
```

**Badge spans (always use both classes):**
```html
<span class="badge badge-green">On Track</span>
<span class="badge badge-yellow">Watch</span>
<span class="badge badge-red">Alert</span>
<span class="badge badge-blue">Stable</span>
```

```md
---
layout: table-metrics
---
::header::
# Model KPIs — Production

| Metric | Value | Delta | Status |
|---|---|---|---|
| Accuracy | 96.4% | <span class="up">▲ 2.1%</span> | <span class="badge badge-green">On Track</span> |
| Latency P99 | 312ms | <span class="down">▼ 15ms</span> | <span class="badge badge-yellow">Watch</span> |
| Throughput | 4,200 rps | <span class="flat">– 0%</span> | <span class="badge badge-blue">Stable</span> |
| Error Rate | 0.12% | <span class="up">▲ 0.03%</span> | <span class="badge badge-red">Alert</span> |
```

### 4. `table-checklist` — Task / release checklist
- Status icons in last column (centered, large)
- Optional row-level state highlighting (requires HTML table)

**Status icon spans:**
```html
<span class="tick">✓</span>   <!-- green — done -->
<span class="cross">✗</span>  <!-- red — blocked/failed -->
<span class="spin">↻</span>   <!-- amber — in progress -->
<span class="dash">–</span>   <!-- muted — not started -->
```

**Markdown table (simple, no row colors):**
```md
---
layout: table-checklist
---
::header::
# Release Checklist — v2.1

| Item | Owner | Due | Status |
|---|---|---|---|
| Unit tests passing | QA | Today | <span class="tick">✓</span> |
| Staging deploy | Infra | Today | <span class="tick">✓</span> |
| Docs updated | Eng | Tomorrow | <span class="spin">↻</span> |
| Rollback plan | SRE | Tomorrow | <span class="cross">✗</span> |
| Sign-off PM | PM | Friday | <span class="dash">–</span> |
```

**HTML table (when you need row-level color state):**

Row classes: `done` (green tint), `block` (red tint), `skip` (40% opacity).

```md
---
layout: table-checklist
---
::header::
# Release Checklist

<table>
<thead><tr><th>Item</th><th>Owner</th><th>Status</th></tr></thead>
<tbody>
<tr class="done"><td>Tests passing</td><td>QA</td><td><span class="tick">✓</span></td></tr>
<tr class="block"><td>Rollback plan</td><td>SRE</td><td><span class="cross">✗</span></td></tr>
<tr class="skip"><td>Deprecated item</td><td>–</td><td><span class="dash">–</span></td></tr>
</tbody>
</table>
```

### 5. `table-alerts` — Operations alert feed
- 4px left border stripe per row by severity (requires HTML table for row classes)
- Severity badge spans in first column

**Severity badge spans (always use both classes):**
```html
<span class="sev sev-crit">CRIT</span>   <!-- red -->
<span class="sev sev-warn">WARN</span>   <!-- amber -->
<span class="sev sev-info">INFO</span>   <!-- blue -->
<span class="sev sev-ok">OK</span>       <!-- green -->
```

**Row classes for left stripe (require HTML table):**
`crit`, `warn`, `info`, `ok`

```md
---
layout: table-alerts
---
::header::
# Active Alerts

<table>
<thead><tr><th>Sev</th><th>Alert</th><th>Description</th><th>Source</th><th>Time</th></tr></thead>
<tbody>
<tr class="crit">
  <td><span class="sev sev-crit">CRIT</span></td>
  <td>P99 Spike</td>
  <td>Exceeded 500ms SLA</td>
  <td>inference-svc</td>
  <td>09:11</td>
</tr>
<tr class="warn">
  <td><span class="sev sev-warn">WARN</span></td>
  <td>Memory High</td>
  <td>Pod at 87% utilization</td>
  <td>feature-store</td>
  <td>09:08</td>
</tr>
<tr class="info">
  <td><span class="sev sev-info">INFO</span></td>
  <td>Deploy Complete</td>
  <td>v2.1 rolled out to prod</td>
  <td>ml-pipeline</td>
  <td>08:55</td>
</tr>
<tr class="ok">
  <td><span class="sev sev-ok">OK</span></td>
  <td>P99 Recovery</td>
  <td>Back to 180ms baseline</td>
  <td>inference-svc</td>
  <td>08:45</td>
</tr>
</tbody>
</table>
```

---

## Decision guide: markdown vs HTML table

| Scenario | Use |
|---|---|
| No per-row color states needed | Markdown table (simpler) |
| Need `done` / `block` / `skip` row tints | HTML `<table>` |
| Need `crit` / `warn` / `info` / `ok` left stripe | HTML `<table>` |
| Spans inside cells (badges, ticks, sev) | Both work — spans work in markdown cells too |

---

## Content tips for tables that fill the slide

Tables with 4–8 rows work best. For longer tables:
- Consider splitting across two slides
- Reduce columns to 4–5 max
- Use the `table-data` layout's last-column treatment to compress numeric columns

The layout handles `overflow: hidden` so the table won't scroll — it clips. Keep row count appropriate for the content.

---

## After building the table slide

Append it to `slides.md` using the Edit tool. Then confirm the total slide count:
```bash
grep -c "^---$" slides.md
```
Report back which slide number it is and what the user should see.
