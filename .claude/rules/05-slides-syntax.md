# Rule 05 — slides.md Syntax

## File structure

`slides.md` is the single source of truth for all slide content. Slides are separated by `---` (three dashes on their own line).

```md
---
theme: ./my-theme          ← REQUIRED: global frontmatter (first slide only)
title: My Presentation
highlighter: shiki
lineNumbers: false
---

# Slide 1 content

---

# Slide 2 content

---
layout: section
---

# Chapter 2
```

---

## Frontmatter keys

### Global frontmatter (first `---` block only)

```yaml
---
theme: ./my-theme          # path to local theme folder (NOT a package name)
title: Presentation Title  # shown in browser tab
author: Your Name
highlighter: shiki         # syntax highlighter (shiki = default, good)
lineNumbers: false         # show line numbers in code blocks
colorSchema: dark          # force dark mode
---
```

### Per-slide frontmatter

```yaml
---
layout: section           # which layout to use (default if omitted)
transition: fade          # slide transition (fade, slide-left, slide-up)
class: my-class           # adds CSS class to the slide's root element
---
```

**Available transitions:** `fade`, `fade-out`, `slide-left`, `slide-right`, `slide-up`, `slide-down`

---

## Named slots — the most important syntax rule

Named slots are how you send content to different parts of a layout. The syntax is `::slotname::` on its own line. Everything after that line goes into that slot until the next `::slotname::` or the end of the slide.

```md
---
layout: two-cols
---

Left column content here.
This is the DEFAULT slot — no `::default::` needed.

::right::

Right column content here.
This continues until the slide separator or end of file.
```

**Common slot names by layout:**

| Layout | Slots |
|---|---|
| `two-cols` | default (left), `right` |
| `two-cols-header` | `header`, default (left), `right` |
| `three-cols` | `header`, default, `col2`, `col3` |
| `four-cols` | `header`, default, `col2`, `col3`, `col4` |
| `col-wide-narrow` | default (wide), `aside` |
| `col-narrow-wide` | `aside`, default (wide) |
| `image-right` | default (text), `image` |
| `image-left` | default (text), `image` |
| `image-full` | `image`, default (overlay) |
| `image-top` | `image`, default (below) |
| `image-cols` | `image`, default (left col), `col2` |
| `image-two` | `left`, `right` |
| `image-three` | `header`, `img1`, `img2`, `img3` |
| `image-grid` | `header`, `img1`, `img2`, `img3`, `img4` |
| `image-mosaic` | `header`, `main`, `img2`, `img3` |
| `code` | `header`, default |
| `terminal` | default |
| `dual-terminal` | default (left), `right` |
| `split-code` | `header`, default (code), `notes` |
| `comparison` | default (left), `right` |
| `bento` | `header`, default |
| `timeline` | `header`, default |
| All table layouts | `header`, default |

**Wrong slot syntax (do not use):**
```md
<!-- ❌ Vue template syntax — does NOT work in slides.md -->
<template #right>Content</template>
#right
<!-- ❌ Hash prefix -->
```

**Correct slot syntax:**
```md
<!-- ✅ Slidev's own syntax -->
::right::
Content here
```

---

## Markdown in slides

Standard markdown works everywhere in the default slot and named slots:

```md
# H1 — gradient text (via global CSS)
## H2 — white, 1.5rem
### H3 — muted, 1.1rem

**Bold** and *italic* work normally.

- Bullet list
  - Nested bullet
- Another item

1. Ordered list
2. Second item

> Blockquote text

`inline code` — rendered with teal color and dark bg

[Link text](https://url.com) — teal underline on hover
```

---

## Code blocks with syntax highlighting

Slidev uses Shiki for syntax highlighting. Specify the language after the opening fence:

````md
```python
def train_model(X, y):
    return model.fit(X, y)
```

```sql
SELECT user_id, COUNT(*) as events
FROM events
WHERE created_at > NOW() - INTERVAL '7 days'
GROUP BY user_id
```

```bash
npm run dev
```

```json
{ "key": "value", "nested": { "a": 1 } }
```
````

### Line highlighting (Slidev-specific)

Add a highlight spec in curly braces after the language:

````md
```python {all|1-2|4-6|all}
import pandas as pd           # step 1: highlighted first
import numpy as np

def process(df):              # step 2: highlighted second
    df = df.dropna()
    return df.reset_index()
```
````

- `{all}` — highlight everything (dim nothing)
- `{1-3}` — highlight lines 1 to 3, dim the rest
- `{1,4,7}` — highlight specific lines (comma-separated)
- `{all|1-3|5-8|all}` — click through stages: all → lines 1-3 → lines 5-8 → all

---

## Click animations (`v-click`)

Elements with `v-click` appear one at a time as you advance the slide:

```md
# Model Training Steps

<v-click>

**Step 1:** Load and validate data

</v-click>

<v-click>

**Step 2:** Feature engineering

</v-click>

<v-click>

**Step 3:** Train with cross-validation

</v-click>
```

For lists, use `v-clicks` on the parent to auto-apply to children:

```md
<v-clicks>

- Load data
- Clean and validate
- Feature engineering
- Model training
- Evaluation

</v-clicks>
```

---

## Images

Use standard markdown image syntax:

```md
![Alt text](./public/image.jpg)
![Alt text](https://example.com/image.png)
```

**Important:** Place local images in the `public/` folder at the project root. Reference them without the `public/` prefix:

```
public/
├── logo.png
└── architecture.png
```

```md
![Architecture](./public/architecture.png)
```

For image layouts, put the image tag inside the image slot:

```md
---
layout: image-right
---
# Title
Text content on the left side.

::image::
![](./public/diagram.png)
```

---

## HTML in slides

Raw HTML works in slides.md — Slidev doesn't sanitize it:

```md
<div class="card">
  <strong>Custom HTML card</strong>
  <p>With paragraph inside</p>
</div>

<span class="accent">Colored text</span>
```

Utility classes from `styles/index.css` are available:
- `.card` — dark card with border and radius
- `.accent` — purple text (`--theme-primary`)
- `.teal` — teal text
- `.pink` — pink text
- `.muted` — muted gray text

---

## Mermaid diagrams

Slidev has built-in Mermaid support. Use a `mermaid` code block:

````md
```mermaid
graph LR
  A[Raw Data] --> B[Ingestion]
  B --> C[Feature Store]
  C --> D[Training]
  D --> E[Model Registry]
  E --> F[Serving]
```

```mermaid
sequenceDiagram
  Client->>API: POST /predict
  API->>Model: run inference
  Model-->>API: {"score": 0.94}
  API-->>Client: 200 OK
```
````

Supported diagram types: `graph`, `sequenceDiagram`, `flowchart`, `classDiagram`, `gantt`, `pie`

---

## Per-slide style overrides

Add a `<style>` block inside a slide to override CSS for that slide only:

```md
---
layout: default
---
# My Slide

Content here

<style>
h1 { font-size: 3rem; }
.content { padding: 2rem 4rem; }
</style>
```

Use sparingly — prefer global CSS tokens or layout-level CSS.

---

## Common mistakes

**1. Wrong separator** — use exactly three dashes, nothing else on the line:
```md
---          ← correct
----         ← wrong (four dashes)
- - -        ← wrong (spaces)
```

**2. Slot content before the first named slot** — that content goes to the default slot:
```md
---
layout: two-cols
---
THIS GOES TO DEFAULT SLOT (left column)

::right::
This goes to right slot
```

**3. Forgetting `::header::` before the table in table layouts** — the header slot holds the title/subtitle; the table goes in the default slot:
```md
---
layout: table-data
---
::header::
# My Table Title

| Col | Col |      ← this goes in DEFAULT slot (below the header)
|---|---|
| data | data |
```

**4. Using Vue template syntax instead of `::slot::`** — `<template #name>` does not work in slides.md.

**5. Adding `layout: default` explicitly** — unnecessary; it's the fallback when no layout is specified.
