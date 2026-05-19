---
description: Scaffold a new slide and append it to slides.md. Usage: /new-slide <layout> "<title or topic>". Example: /new-slide two-cols "Before vs After: Feature Store Migration"
---

The user wants to add a new slide to slides.md. Their request: $ARGUMENTS

## What you must do

**Step 1 — Parse the request**

Extract:
- `layout`: the layout name (if not given, ask or default to `default`)
- `topic`: the slide title or subject

If the layout name is not one of the 33 known layouts, tell the user the full list from `.claude/rules/02-layouts.md` and ask them to confirm.

**Step 2 — Read the rule files**

Read `.claude/rules/02-layouts.md` for the correct slot structure and any required props for the chosen layout.
Read `.claude/rules/05-slides-syntax.md` for frontmatter rules.

**Step 3 — Image / logo safety check**

If the chosen layout has image slots (`image-right`, `image-left`, `image-full`, `image-top`, `image-cols`, `image-two`, `image-three`, `image-grid`, `image-mosaic`), run:

```bash
ls /Users/varunpritham/Desktop/my-slides/public/
```

- If images exist, list them to the user and ask which one to use (or use a sensible default)
- If `public/` is empty or the folder doesn't exist, write a placeholder comment in the image slot instead of a broken reference. Tell the user:

```
⚠️ No images found in public/

To use an image in this slide:
  1. Copy your image file to: /Users/varunpritham/Desktop/my-slides/public/
  2. Supported formats: .jpg .jpeg .png .svg .webp .gif
  3. Then replace the placeholder comment in slides.md with:
     ![Description](./public/your-filename.ext)

The dev server (npm run dev) reloads automatically — no restart needed.
```

**Step 4 — Build the slide markdown**

Use the exact slot syntax from `.claude/rules/02-layouts.md`. Every layout has specific named slots — use `::slotname::` syntax. Never use Vue template syntax.

For layouts with props (terminal, dual-terminal, comparison, image-two, image-three), include the props in the frontmatter with sensible defaults or values inferred from the topic.

Scaffold realistic placeholder content for the topic — don't use lorem ipsum. If the topic is "Feature Store Migration", write actual ML-relevant placeholder content.

Enclose the slide in a separator:

```
---
layout: chosen-layout
---
[content here]
```

**Step 5 — Append to slides.md**

Use the Edit tool to append the new slide at the end of `slides.md`, preceded by a `---` separator.

If `slides.md` ends with an `end` layout slide, insert the new slide BEFORE the `end` slide — the `end` layout is always the final slide.

**Step 6 — Confirm**

After appending, count the slides:
```bash
grep -c "^---$" /Users/varunpritham/Desktop/my-slides/slides.md
```

Tell the user:
- Which slide number the new slide is (e.g. "This is now slide 7")
- What layout was used and why any choices were made
- If any image placeholders need filling, exactly where and how
