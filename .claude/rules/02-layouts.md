# Rule 02 — All 33 Layouts

## How to use a layout in slides.md

```md
---
layout: layout-name
optionalProp: value
---

Default slot content here (your markdown)

::named-slot::

Named slot content here
```

---

## Category 1 — Structure / Opening / Closing (8 layouts)

### `cover`
Opening slide. Glowing CSS orbs in background (pure CSS, no images). No footer, no page number.
```md
---
layout: cover
---
# Title
### Subtitle
```
**Slots:** default only (centered)

### `default`
Every regular content slide. Auto-applied if no layout is specified.
Footer: logo bottom-left, page number bottom-right. Gradient accent bar at bottom.
```md
---
layout: default   ← or just omit, this is the fallback
---
# Title
Content here
```
**Slots:** default only

### `section`
Chapter divider. Darker background. Large faded page number as a decorative element behind the title.
```md
---
layout: section
---
# Chapter Title
Brief description
```
**Slots:** default only

### `center`
Single idea, perfectly centred both horizontally and vertically.
Use for: key terms, questions, punchy one-liners.
```md
---
layout: center
---
# One idea here
Supporting line
```
**Slots:** default only

### `statement`
One bold sentence fills the slide. Text is large (2.8rem), left-aligned, gradient.
Do not put a title — just write the statement as a paragraph or h1.
```md
---
layout: statement
---
Latency is not a bug. It is a product decision.
```
**Slots:** default only

### `fact`
Giant metric hero. `h1` = the number (7rem). `h2` = label below it. `p` = supporting sentence.
```md
---
layout: fact
---
# 96.4%
## Model Accuracy
Measured on 50k holdout samples
```
**Slots:** default only

### `quote`
Large pull-quote with decorative quotation mark. `h2` = the quote. `h3` = attribution.
```md
---
layout: quote
---
## The goal of data engineering is to make data boring.
### — Maxime Beauchemin, Creator of Apache Airflow
```
**Slots:** default only

### `end`
Closing slide. Pink/purple orbs (different from cover). "Thank you" in large gradient text.
Content below it = contact info (use `p` tags or plain text).
```md
---
layout: end
---
varun@firm.com · github.com/varunpritham
```
**Slots:** default only

---

## Category 2 — Column Layouts (6 layouts)

### `two-cols`
Two equal columns with a vertical divider. Default slot = left. `::right::` slot = right.
```md
---
layout: two-cols
---
Left content
::right::
Right content
```
**Slots:** default (left), `right`

### `two-cols-header`
Full-width title spanning both columns, then two-column body below with a horizontal rule separator.
```md
---
layout: two-cols-header
---
::header::
# Full Width Title
::default::
Left content
::right::
Right content
```
**Slots:** `header`, default (left), `right`

### `three-cols`
Three equal columns with vertical dividers.
```md
---
layout: three-cols
---
::header::
# Title
::default::
Column 1
::col2::
Column 2
::col3::
Column 3
```
**Slots:** `header`, default (col1), `col2`, `col3`

### `four-cols`
Four equal narrow columns. Use only for short content: numbers, labels, icons.
Prose does not fit — keep each column to a stat + label max.
```md
---
layout: four-cols
---
::header::
# Title
::default::
**Q1** content
::col2::
**Q2** content
::col3::
**Q3** content
::col4::
**Q4** content
```
**Slots:** `header`, default (col1), `col2`, `col3`, `col4`

### `col-wide-narrow`
2/3 main content + 1/3 sidebar. Sidebar has a slightly darker background. Use for: main narrative + supporting stat or annotation.
```md
---
layout: col-wide-narrow
---
# Main content (2/3)
Main body here
::aside::
**Sidebar**
Supporting note or stat
```
**Slots:** default (wide left), `aside` (narrow right)

### `col-narrow-wide`
1/3 sidebar + 2/3 main content. Sidebar has a slightly darker background. Good for navigation context on the left.
```md
---
layout: col-narrow-wide
---
::aside::
**Context**
Where you are
::default::
# Main content (2/3)
Main body here
```
**Slots:** `aside` (narrow left), default (wide right)

---

## Category 3 — Image Only (6 layouts)

### `image-full`
100% full-bleed image. Optional text overlays via default slot (bottom gradient scrim applied automatically).
```md
---
layout: image-full
---
::image::
![](https://url-to-image.jpg)
## Optional overlay text
```
**Slots:** `image` (required), default (optional overlay text)

### `image-two`
Two images side by side with optional labels below each. Props: `labelLeft`, `labelRight`.
```md
---
layout: image-two
labelLeft: "Before"
labelRight: "After"
---
::left::
![](image1.jpg)
::right::
![](image2.jpg)
```
**Slots:** `left`, `right`
**Props:** `labelLeft` (String), `labelRight` (String)

### `image-three`
Three images in a row with optional labels. Props: `label1`, `label2`, `label3`.
```md
---
layout: image-three
label1: "Step 1"
label2: "Step 2"
label3: "Step 3"
---
::header::
# Optional title
::img1::
![](image1.jpg)
::img2::
![](image2.jpg)
::img3::
![](image3.jpg)
```
**Slots:** `header`, `img1`, `img2`, `img3`
**Props:** `label1`, `label2`, `label3` (all String)

### `image-grid`
2×2 grid of four images.
```md
---
layout: image-grid
---
::header::
# Title
::img1::
![](image1.jpg)
::img2::
![](image2.jpg)
::img3::
![](image3.jpg)
::img4::
![](image4.jpg)
```
**Slots:** `header`, `img1`, `img2`, `img3`, `img4`

### `image-mosaic`
One large image (left, 3/5 width) + two stacked small images (right, 2/5 width).
```md
---
layout: image-mosaic
---
::header::
# Title
::main::
![](big-image.jpg)
::img2::
![](small1.jpg)
::img3::
![](small2.jpg)
```
**Slots:** `header`, `main` (large), `img2` (top-right), `img3` (bottom-right)

### `image-top`
Image fills the top 45% of the slide. Title and content sit in the bottom 55%.
```md
---
layout: image-top
---
::image::
![](image.jpg)
# Title
Content below image
```
**Slots:** `image` (top panel), default (bottom text area)

---

## Category 4 — Image + Text (3 layouts)

### `image-right`
Text left (~55%), image bleeds flush to right edge (~45%). No border/radius on image.
```md
---
layout: image-right
---
# Title
Text content on left
::image::
![](image.jpg)
```
**Slots:** default (left text), `image` (right panel)

### `image-left`
Image bleeds flush to left edge (~45%), text on right (~55%).
```md
---
layout: image-left
---
# Title
Text content on right
::image::
![](image.jpg)
```
**Slots:** default (right text), `image` (left panel)

### `image-cols`
Image fills top 42%, then two equal text columns below it.
```md
---
layout: image-cols
---
::image::
![](image.jpg)
::default::
**Left column** content
::col2::
**Right column** content
```
**Slots:** `image` (top), default (left col), `col2` (right col)

---

## Category 5 — Table Layouts (5 layouts)

See `.claude/rules/03-table-styling.md` for CSS rules.
All table CSS is in `my-theme/styles/index.css` — not in the `.vue` files.

### `table-data`
General data table. Purple full-color header. Vertical grid lines between columns. Last column right-aligned monospace.
```md
---
layout: table-data
---
::header::
# Title
| Col A | Col B | Col C |
|---|---|---|
| Row 1 | Data | $0.03 |
```

### `table-compare`
Feature comparison matrix. Dark header with purple bottom border. ✓ ✗ ~ symbols centered in cells.
```md
---
layout: table-compare
---
::header::
# Title
| Feature | Tool A | Tool B |
|---|---|---|
| Fast | ✓ | ✗ |
| Cheap | ✗ | ✓ |
```

### `table-metrics`
KPI monitoring table. Muted header. Value column is large and bold. Delta uses `.up`/`.down`/`.flat` spans. Status uses `.badge .badge-green/yellow/red/blue` spans.
```md
---
layout: table-metrics
---
::header::
# Title
| Metric | Value | Delta | Status |
|---|---|---|---|
| Accuracy | 96.4% | <span class="up">▲ 2%</span> | <span class="badge badge-green">On Track</span> |
```

### `table-checklist`
Checklist with status column. Use `.tick` / `.cross` / `.spin` / `.dash` spans in the last column.
Row classes: add `class="done"` / `class="block"` / `class="skip"` to `<tr>` — but since markdown can't add row classes, use HTML table instead of markdown table for full control.
```md
---
layout: table-checklist
---
::header::
# Release Checklist
| Item | Owner | Status |
|---|---|---|
| Tests passing | QA | <span class="tick">✓</span> |
| Docs updated | Eng | <span class="cross">✗</span> |
```

### `table-alerts`
Monitoring alert table. Left 4px severity stripe per row. Use `.sev .sev-crit/warn/info/ok` spans for the badge cell.
Row severity classes (require HTML table): `.crit` / `.warn` / `.info` / `.ok`
```md
---
layout: table-alerts
---
::header::
# Alerts
| Sev | Alert | Description | Time |
|---|---|---|---|
| <span class="sev sev-crit">CRIT</span> | P99 Spike | Exceeded threshold | 09:11 |
```

---

## Category 6 — Code / Terminal (4 layouts)

### `code`
Full-slide code block. Darker background (`--theme-bg-code`). Optional header slot for title.
Use Slidev's line highlighting: ` ```python {all|1-3|5-8} `
```md
---
layout: code
---
::header::
# Title
```python {all|1|3}
code here
```
**Slots:** `header` (optional), default (code block)

### `terminal`
Simulated macOS terminal window (traffic light dots). Green monospace text on black.
Prop: `title` — the window title text (default: `"bash"`).
```md
---
layout: terminal
title: "zsh — project"
---
```
$ command output here
```
**Slots:** default (terminal content)
**Props:** `title` (String, default `"bash"`)

### `dual-terminal`
Two terminal windows side by side. Left = default slot. Right = `::right::` slot.
```md
---
layout: dual-terminal
titleLeft: "Request"
titleRight: "Response"
---
```
Left terminal
```
::right::
```
Right terminal
```
**Slots:** default (left), `right`
**Props:** `titleLeft` (String), `titleRight` (String)

### `split-code`
Code on the left (darker bg). Numbered annotation notes on the right (lighter bg).
Use an `<ol>` list in the `::notes::` slot for numbered annotations.
```md
---
layout: split-code
---
::header::
# Title
```python {1|3|5}
line 1
line 2
line 3
```
::notes::
1. First thing explained
2. Second thing explained
3. Third thing explained
```
**Slots:** `header` (optional), default (code), `notes` (annotations)

---

## Category 7 — Special (3 layouts)

### `comparison`
Two panels side by side with coloured top label bar. Left = red tint, right = green tint.
Props: `labelLeft` (default `"Before"`), `labelRight` (default `"After"`).
```md
---
layout: comparison
labelLeft: "Old Stack"
labelRight: "New Stack"
---
Old stack bullets
::right::
New stack bullets
```
**Slots:** default (left panel), `right`
**Props:** `labelLeft` (String), `labelRight` (String)

### `bento`
Apple-style asymmetric tile grid (3-column CSS grid). Use `.bento-lg` (spans 2 cols) and `.bento-sm` (spans 1 col) div classes inside the default slot.
These classes are defined in the layout CSS and apply automatically.
```md
---
layout: bento
---
::header::
# Title
<div class="bento-lg">Large tile content</div>
<div class="bento-sm">Small tile</div>
<div class="bento-sm">Small tile</div>
<div class="bento-sm">Small tile</div>
```
**Slots:** `header` (optional), default (bento cells as divs)

### `timeline`
Horizontal timeline with a gradient spine. Use the `.tl-items` wrapper and `.tl-item` children with `.tl-dot`, `.tl-date`, `.tl-title`, `.tl-desc` inside.
These classes are defined globally — use them as raw HTML divs inside the slot.
```md
---
layout: timeline
---
::header::
# Roadmap
<div class="tl-items">
  <div class="tl-item">
    <div class="tl-dot"></div>
    <div class="tl-date">Q1 2025</div>
    <div class="tl-title">Milestone</div>
    <div class="tl-desc">Description</div>
  </div>
</div>
```
**Slots:** `header` (optional), default (timeline HTML)
