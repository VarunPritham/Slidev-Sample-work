# Rule 03 — Table Styling

## The Critical Bug: Why `:deep()` Doesn't Work

### What we tried (and why it failed)

When tables first rendered with no borders or spacing, the natural Vue instinct was to use `:deep()` in the layout's `<style scoped>` block:

```vue
<!-- ❌ THIS DOES NOT WORK IN SLIDEV -->
<style scoped>
.content :deep(table) { width: 100%; border-collapse: collapse; }
.content :deep(thead th) { background: #7c6af7; padding: 1rem; }
.content :deep(tbody td) { border-bottom: 1px solid rgba(255,255,255,0.08); }
</style>
```

Tables still had no borders. No styling applied at all.

### Root cause (confirmed via Slidev GitHub issues)

Slidev scoped CSS works by adding a unique data attribute fingerprint to every element that the component owns — e.g. `data-v-3f29ab`. When you write `.content :deep(table)`, Vue compiles it to `.content[data-v-3f29ab] table`. The **problem**: Slidev renders your slide markdown via `v-html` (or its internal markdown renderer), which produces raw DOM nodes that do NOT carry the scoped attribute. So the selector `[data-v-3f29ab] table` never matches anything.

`:deep()` is designed for components with known DOM structure. It does not penetrate markdown-generated HTML.

### The correct fix: global CSS in `styles/index.css`

All table styles live in `my-theme/styles/index.css`. This file is loaded globally by Slidev — no scoping, no fingerprinting. Styles are scoped manually using the layout's root class name:

```css
/* ✅ CORRECT — global CSS, manually scoped to layout */
.layout-table-data table { width: 100%; border-collapse: collapse; }
.layout-table-data thead th { background: #7c6af7; padding: 1rem 1.5rem; }
.layout-table-data tbody td { border-bottom: 1px solid rgba(255,255,255,0.08); }
```

The `.layout-table-data` class is set on the root `<div>` of the layout's `<template>` — it acts as the namespace and prevents styles leaking to other layouts.

### The golden rule

> **Never put table CSS in a layout `.vue` file.** Not in `<style scoped>`, not via `:deep()`. Always put table/markdown styles in `my-theme/styles/index.css`.

---

## Shared Base (all 5 table layouts share this)

```css
.layout-table-data table,
.layout-table-compare table,
.layout-table-metrics table,
.layout-table-checklist table,
.layout-table-alerts table {
  width: 100%;
  border-collapse: collapse;
  border: 1px solid rgba(255,255,255,0.12);
  border-radius: 10px;
  overflow: hidden;
  font-family: var(--theme-font-sans);
}
```

---

## Table 1: `table-data`

**Purpose:** General data tables. Purple full-bleed header. Vertical grid lines between columns. Last column right-aligned monospace (for numbers).

```md
---
layout: table-data
---
::header::
# Pipeline Run Summary
| Pipeline | Last Run | Duration | Records | Cost |
|---|---|---|---|---|
| user-events | 2 min ago | 4m 12s | 1.2M | $0.03 |
| feature-store | 12 min ago | 18m 45s | 8.4M | $0.21 |
```

**Visual rules:**
- Header row: solid purple (`#7c6af7`) background, white uppercase text
- Vertical dividers: `border-right: 1px solid rgba(255,255,255,0.07)` on every `td`/`th`
- Last column: right-aligned, monospace font, dimmed color (for cost/values)
- First column: slightly brighter, bold (row label)
- Zebra striping: even rows get `rgba(255,255,255,0.03)` background
- Hover: `rgba(124,106,247,0.12)` on row

**Key CSS selectors:**
```css
.layout-table-data thead tr { background: #7c6af7; }
.layout-table-data thead th { ... border-right: 1px solid rgba(255,255,255,0.2); }
.layout-table-data tbody td { ... border-right: 1px solid rgba(255,255,255,0.07); }
.layout-table-data tbody td:last-child { text-align: right; font-family: 'Fira Code', monospace; }
```

---

## Table 2: `table-compare`

**Purpose:** Feature comparison matrix. ✓ ✗ ~ symbols. Dark header with purple bottom border. Symbols centred.

```md
---
layout: table-compare
---
::header::
# Vector DB Comparison
| Feature | Pinecone | Weaviate | Chroma |
|---|---|---|---|
| Managed | ✓ | ✗ | ✗ |
| Local dev | ✗ | ✓ | ✓ |
| Hybrid search | ✓ | ✓ | ~ |
```

**Visual rules:**
- Header: dark background, purple bottom border (2px), all-caps muted labels
- First column: left-aligned, bright (it's the feature name)
- All other columns: centered — including symbols
- Use `✓` (green-ish from text color), `✗` (muted red), `~` (neutral) — these are just plain text, not spans
- Hover: very subtle purple tint

**Key CSS selectors:**
```css
.layout-table-compare thead tr { background: rgba(255,255,255,0.04); border-bottom: 2px solid #7c6af7; }
.layout-table-compare tbody td { text-align: center; }
.layout-table-compare tbody td:first-child { text-align: left; }
```

---

## Table 3: `table-metrics`

**Purpose:** KPI/monitoring dashboard table. Value column is large and bold. Delta column uses coloured spans. Status uses badge pills.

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

**Delta spans:**
| Class | Color | Use for |
|---|---|---|
| `.up` | `#4ade80` green | Positive change |
| `.down` | `#f87171` red | Negative change |
| `.flat` | muted white | No change |

**Badge spans (use two classes together):**
| Classes | Color |
|---|---|
| `.badge .badge-green` | Green pill |
| `.badge .badge-yellow` | Amber pill |
| `.badge .badge-red` | Red pill |
| `.badge .badge-blue` | Blue pill |

**Key CSS selectors:**
```css
.layout-table-metrics tbody td:nth-child(2) { font-size: 1.2rem; font-weight: 700; font-family: 'Fira Code', monospace; }
.layout-table-metrics .up   { color: #4ade80; font-weight: 600; }
.layout-table-metrics .down { color: #f87171; font-weight: 600; }
.layout-table-metrics .badge { display: inline-flex; padding: 0.28rem 0.8rem; border-radius: 999px; }
.layout-table-metrics .badge-green { background: rgba(74,222,128,0.14); color: #4ade80; }
```

---

## Table 4: `table-checklist`

**Purpose:** Task/release checklist with status icons in the last column.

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
| Sign-off | PM | Friday | <span class="dash">–</span> |
```

**Status icon spans:**
| Class | Color | Meaning |
|---|---|---|
| `.tick` | `#4ade80` green | Done |
| `.cross` | `#f87171` red | Blocked / failed |
| `.spin` | `#fbbf24` amber | In progress |
| `.dash` | muted white | Not started |

**Row state classes (require HTML `<table>` — markdown can't add row classes):**
```html
<tr class="done">...</tr>    <!-- green tint background -->
<tr class="block">...</tr>   <!-- red tint background -->
<tr class="skip">...</tr>    <!-- 40% opacity (de-emphasised) -->
```

**When to use HTML instead of markdown table:**
If you need per-row state classes (`done`, `block`, `skip`), write a full HTML `<table>` in the slide's default slot. Markdown table syntax cannot add classes to `<tr>` elements.

---

## Table 5: `table-alerts`

**Purpose:** Operations / monitoring alert feed. Each row has a 4px left border stripe indicating severity.

```md
---
layout: table-alerts
---
::header::
# Active Alerts
| Sev | Alert | Description | Source | Time |
|---|---|---|---|---|
| <span class="sev sev-crit">CRIT</span> | P99 Spike | Exceeded 500ms SLA | inference-svc | 09:11 |
| <span class="sev sev-warn">WARN</span> | Memory High | Pod at 87% | feature-store | 09:08 |
| <span class="sev sev-info">INFO</span> | Deploy | v2.1 rolled out | ml-pipeline | 08:55 |
| <span class="sev sev-ok">OK</span> | Recovery | P99 back to 180ms | inference-svc | 08:45 |
```

**Severity badge spans (always use both classes):**
| Classes | Color | Use for |
|---|---|---|
| `.sev .sev-crit` | Red | Critical — SLA breach, down |
| `.sev .sev-warn` | Amber | Warning — approaching threshold |
| `.sev .sev-info` | Blue | Informational — deploy, config |
| `.sev .sev-ok` | Green | Recovery / resolved |

**Row state classes (require HTML table):**
```html
<tr class="crit">...</tr>   <!-- red left stripe + red tint background -->
<tr class="warn">...</tr>   <!-- amber left stripe + amber tint -->
<tr class="info">...</tr>   <!-- blue left stripe -->
<tr class="ok">...</tr>     <!-- green left stripe -->
```

**Column layout expected:**
- Col 1: severity badge (centered)
- Col 2: alert name (bold, bright)
- Col 3: description (muted)
- Col 4 (if present): source/service
- Last col: timestamp (right-aligned, monospace, very muted)

---

## Why markdown table rows can't have classes

Markdown `| cell | cell |` syntax has no mechanism for adding HTML attributes to the `<tr>` element. The markdown parser generates clean `<tr>` tags with no attributes.

**Workarounds:**
1. Use the inline span classes on cells — these work fine with markdown tables (`.tick`, `.sev`, `.badge`, etc.)
2. Write a raw HTML `<table>` block in the slide when you need per-row state classes

---

## Adding a new table layout

1. Create `my-theme/layouts/table-myname.vue`
2. Give the root div `class="layout-table-myname"`
3. Keep the `.vue` file scoped styles minimal — just flex structure and padding
4. Add ALL table CSS to `my-theme/styles/index.css` under `.layout-table-myname table { ... }`
5. Add `.layout-table-myname table` to the shared base selector group at the top of the table section in `index.css`
