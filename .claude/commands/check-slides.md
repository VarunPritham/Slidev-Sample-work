---
description: Validate slides.md for common mistakes — broken image references, wrong slot syntax, unknown layouts, missing required slots, and CSS in wrong places. Run with no arguments: /check-slides
---

You are a validator for this Slidev project. Run a thorough audit of `slides.md` and the theme files. Report every issue found with exact line numbers and exact fixes.

## STEP 1 — Read everything needed

Read these files:
- `slides.md` — the presentation content
- `.claude/rules/02-layouts.md` — all valid layout names and their required slots
- `.claude/rules/05-slides-syntax.md` — syntax rules

Run:
```bash
ls /Users/varunpritham/Desktop/my-slides/public/ 2>/dev/null || echo "EMPTY"
ls /Users/varunpritham/Desktop/my-slides/my-theme/layouts/ 2>/dev/null
```

---

## STEP 2 — Run these checks in sequence

### Check A: Layout names

Extract all `layout:` values from slides.md:
```bash
grep -n "^layout:" /Users/varunpritham/Desktop/my-slides/slides.md
```

Compare each value against the 35 valid layouts:
`cover`, `default`, `section`, `center`, `statement`, `fact`, `quote`, `end`,
`two-cols`, `two-cols-header`, `three-cols`, `four-cols`, `col-wide-narrow`, `col-narrow-wide`,
`image-full`, `image-two`, `image-three`, `image-grid`, `image-mosaic`, `image-top`,
`image-right`, `image-left`, `image-cols`,
`table-data`, `table-compare`, `table-metrics`, `table-checklist`, `table-alerts`,
`code`, `terminal`, `dual-terminal`, `split-code`,
`comparison`, `bento`, `timeline`

Also accept any `.vue` file names found in `my-theme/layouts/`.

Flag: any `layout:` value that doesn't match the above list.

### Check B: Broken image references

Extract all image markdown syntax from slides.md:
```bash
grep -n "!\[" /Users/varunpritham/Desktop/my-slides/slides.md
```

For each image reference like `![alt](./public/filename.ext)`:
1. Extract the filename
2. Check: `ls /Users/varunpritham/Desktop/my-slides/public/[filename] 2>/dev/null`
3. Flag if the file does not exist

For each broken reference, report:
```
❌ LINE [N]: Broken image reference
   In slides.md: ![alt](./public/missing-file.jpg)
   File not found at: /Users/varunpritham/Desktop/my-slides/public/missing-file.jpg
   Fix: Copy the file there, or remove the image reference
```

### Check C: Wrong slot syntax

Check for Vue template slot syntax (which does NOT work in slides.md):
```bash
grep -n "template #\|<template #\|v-slot:" /Users/varunpritham/Desktop/my-slides/slides.md
```

Flag each occurrence with:
```
❌ LINE [N]: Wrong slot syntax — Vue template syntax does not work in slides.md
   Found: <template #right>
   Fix:   Use ::right:: instead (on its own line)
```

### Check D: Slide separator integrity

Check for malformed separators:
```bash
grep -n "^----\|^-{5,}\|^- - -\|^-- " /Users/varunpritham/Desktop/my-slides/slides.md
```

Flag any separators that are not exactly `---`.

### Check E: Table layouts without header slot

For each slide using a table layout (`table-data`, `table-compare`, `table-metrics`, `table-checklist`, `table-alerts`), check if it has a `::header::` slot. A table slide with no `::header::` will render the title inside the table content area — not ideal but not broken. Flag as a warning.

### Check F: `:deep()` in .vue files (the critical bug)

```bash
grep -rn ":deep(" /Users/varunpritham/Desktop/my-slides/my-theme/layouts/
```

Flag any file where `:deep()` is used on table elements:
```
⚠️ FILE [path], LINE [N]: :deep() targeting table/markdown elements
   Found: .content :deep(table) { ... }
   Risk:  This CSS silently fails for markdown-rendered tables
   Fix:   Move this CSS to my-theme/styles/index.css as a global rule
          scoped to the layout class: .layout-[name] table { ... }
```

### Check G: Hardcoded colors in .vue files

```bash
grep -rn "#[0-9a-fA-F]\{3,6\}\|rgb(" /Users/varunpritham/Desktop/my-slides/my-theme/layouts/
```

Flag any color values that are not CSS custom property references:
```
⚠️ FILE [path], LINE [N]: Hardcoded color value
   Found: color: #7c6af7
   Fix:   Replace with CSS token: color: var(--theme-primary)
```

### Check H: Image files in the wrong location

```bash
find /Users/varunpritham/Desktop/my-slides -name "*.png" -o -name "*.jpg" -o -name "*.svg" 2>/dev/null | grep -v "node_modules\|public\|.claude"
```

Flag any image files found outside of `public/`:
```
⚠️ Image file found outside public/:
   Path: [path]
   Fix: Move to /Users/varunpritham/Desktop/my-slides/public/[filename]
        Then update references in slides.md to: ./public/[filename]
```

---

## STEP 3 — Report

Group findings into sections:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📋 SLIDES.MD VALIDATION REPORT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Total slides: [N]
Total layouts used: [list unique layouts]

ERRORS (must fix — will break the presentation)
────────────────────────────────────────────────
[list errors with line numbers and fixes]

WARNINGS (should fix — visual issues)
──────────────────────────────────────
[list warnings]

✅ PASSED CHECKS
─────────────────
[list checks that found no issues]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

If there are NO errors and NO warnings:
```
✅ All checks passed — slides.md looks clean!
```

---

## STEP 4 — Offer to fix

If errors were found, ask:
> "Would you like me to auto-fix the issues I can fix automatically? (Wrong slot syntax and hardcoded colors can be fixed without any information from you. Broken image references require you to provide the actual files.)"

If yes:
- Fix wrong slot syntax using Edit tool
- Fix hardcoded colors using Edit tool
- For broken image references: write placeholder comments and provide the exact copy instructions
