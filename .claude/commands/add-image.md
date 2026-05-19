---
description: Add an image to a slide safely — checks the public/ folder, gives exact copy instructions if the file is missing, and suggests the right image layout. Usage: /add-image "<image filename or description>" or /add-image slide=5 image=architecture.png
---

The user wants to add an image to their slides. Their request: $ARGUMENTS

## STEP 1 — Parse the request

Extract:
- `slide`: slide number (if given), otherwise "new slide" or "unspecified"
- `image`: filename or description of the image

If the user gave a description instead of a filename (e.g. "a diagram of my architecture"), note that as the intended content and pick a placeholder filename based on it (e.g. `architecture-diagram.png`).

---

## STEP 2 — Check what images actually exist

Run:
```bash
ls -la /Users/varunpritham/Desktop/my-slides/public/ 2>/dev/null || echo "EMPTY"
```

Show the user what files are currently in `public/`.

---

## STEP 3 — Does the target image file exist?

### If the file EXISTS in public/:

Great — proceed to Step 4.

### If the file does NOT exist:

Print this entire block verbatim — do not summarize it:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚠️  IMAGE FILE NOT FOUND — ACTION REQUIRED
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

The image file "[filename]" is not in the public/ folder.
Slidev can only use images that exist at:
  /Users/varunpritham/Desktop/my-slides/public/

HOW TO ADD YOUR IMAGE
─────────────────────

Option A — Copy via Terminal (open a separate terminal):

  cp "/path/to/your/image.png" "/Users/varunpritham/Desktop/my-slides/public/[filename]"

  Example (if your file is on the Desktop):
  cp ~/Desktop/architecture.png /Users/varunpritham/Desktop/my-slides/public/architecture.png

Option B — Finder drag-and-drop:
  1. Open Finder
  2. Navigate to: /Users/varunpritham/Desktop/my-slides/public/
  3. Drag your image file into the public/ folder

SUPPORTED FORMATS
─────────────────
  ✓ .jpg / .jpeg  — photos, screenshots
  ✓ .png          — diagrams, transparent backgrounds
  ✓ .svg          — logos, icons, vector diagrams
  ✓ .webp         — modern web images
  ✓ .gif          — animations (use sparingly in slides)
  ✗ .pdf          — not supported
  ✗ .pptx/.docx  — not supported

SIZING TIP
──────────
  For best quality on slides (1280×720 or 1920×1080 output):
  - Photos: 1920px wide or wider
  - Diagrams: 1200–1600px wide
  - Logos: SVG (infinitely scalable) or 400px+ PNG

AFTER COPYING
─────────────
  The dev server (npm run dev) reloads automatically.
  No restart needed.
  
  Tell me when the file is copied and I will add it to your slide.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Ask: "Once you have copied the file, tell me and I will add it to the slide."

If the user wants to add it as a placeholder now (so the slide structure is ready), write the slide with a clear HTML comment placeholder:

```md
::image::
<!-- ⚠️ IMAGE PLACEHOLDER
     File needed: /Users/varunpritham/Desktop/my-slides/public/[filename]
     After copying, replace this comment with:
     ![Description](./public/[filename]) -->
```

---

## STEP 4 — Recommend the right layout

Look at the slide the user wants to modify (read `slides.md` for that slide number if specified).

Ask: "What do you want the slide to look like?"

Based on their answer, recommend the best layout:

| Use case | Best layout |
|---|---|
| Image is the whole slide | `image-full` |
| Image right, text left | `image-right` |
| Image left, text right | `image-left` |
| Image banner at top, text below | `image-top` |
| Image at top, two text columns below | `image-cols` |
| Two images side by side | `image-two` |
| Three images in a row | `image-three` |
| 2×2 image grid | `image-grid` |
| One large + two small stacked | `image-mosaic` |

If the current slide layout is not an image layout, ask whether to:
a) Change the layout of the existing slide
b) Add a new slide with an image layout

---

## STEP 5 — Write the slide

Build the complete slide markdown using the image file (if it exists) or the placeholder comment (if not).

**Image in a named slot (correct syntax):**
```md
---
layout: image-right
---
# Title
Text content here.

::image::
![Descriptive alt text](./public/[filename])
```

**Image in image-full layout:**
```md
---
layout: image-full
---
::image::
![](./public/[filename])
## Optional overlay headline
```

Note: In Vue template attributes, use `/filename.ext` (root-relative). In markdown `![]()` syntax, use `./public/filename.ext`. These are different contexts.

---

## STEP 6 — Apply to slides.md

If modifying an existing slide: use the Edit tool to update the relevant slide in `slides.md`.
If creating a new slide: append it with a `---` separator.

Confirm the change and show the user which slide number was affected.
