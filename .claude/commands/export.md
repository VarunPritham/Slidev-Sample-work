---
description: Export the presentation to PDF or PPTX. Checks if playwright-chromium is available, handles corporate environment issues, and runs the correct command. Usage: /export pdf or /export pptx
---

The user wants to export their presentation. Their request: $ARGUMENTS

## STEP 1 — Parse format

Extract the format: `pdf` or `pptx`. If not specified, ask:

```
Which format do you want to export?

  pdf   — Best quality, exact pixel-perfect render, what you see in browser
  pptx  — Slide-per-screenshot, not editable text, but opens in PowerPoint/Keynote

Type: pdf or pptx
```

---

## STEP 2 — Check if playwright-chromium is installed

Run:
```bash
npx playwright install --dry-run chromium 2>&1 | head -5
ls /Users/varunpritham/Desktop/my-slides/node_modules/.bin/playwright 2>/dev/null && echo "playwright found" || echo "playwright NOT found"
```

Also check:
```bash
cd /Users/varunpritham/Desktop/my-slides && npx slidev export --help 2>&1 | head -3
```

### If playwright-chromium is NOT installed:

Tell the user:

```
⚠️  playwright-chromium is required for export

Slidev uses a headless Chrome browser to render each slide and capture it.
This is a one-time download (~150MB).

To install:
  cd /Users/varunpritham/Desktop/my-slides
  npx playwright install chromium

Corporate environment note:
  - This downloads a Chromium binary from storage.googleapis.com
  - If your firm blocks this URL, ask IT to whitelist it or use a proxy
  - The binary is stored in: ~/Library/Caches/ms-playwright/
  - Once installed, export works offline — no internet needed per export

Run the install command and then run /export again.
```

Stop and wait for the user.

---

## STEP 3 — Ensure the dev server is NOT running on port 3030

Export works best with a clean build, not alongside the dev server. Check:
```bash
lsof -ti:3030 2>/dev/null && echo "Port 3030 in use" || echo "Port 3030 free"
```

If port 3030 is busy, tell the user:
> "The dev server is running on port 3030. Export will still work — it starts its own server on a different port. No action needed."

---

## STEP 4 — Run the export

### PDF export:
```bash
cd /Users/varunpritham/Desktop/my-slides && npx slidev export --output slides-export.pdf 2>&1
```

### PPTX export:
```bash
cd /Users/varunpritham/Desktop/my-slides && npx slidev export --format pptx --output slides-export.pptx 2>&1
```

Show the output to the user. Export typically takes 30–90 seconds depending on slide count.

---

## STEP 5 — Confirm output location

After export completes:
```bash
ls -lh /Users/varunpritham/Desktop/my-slides/slides-export.* 2>/dev/null
```

Tell the user the full path:
```
✅ Export complete

File: /Users/varunpritham/Desktop/my-slides/slides-export.[pdf/pptx]
Size: [X MB]

To open it:
  open /Users/varunpritham/Desktop/my-slides/slides-export.pdf
```

---

## Troubleshooting common export errors

**`Error: browserType.launch: Executable doesn't exist`**
→ playwright-chromium not installed. Run: `npx playwright install chromium`

**`TimeoutError: Timeout 30000ms exceeded`**
→ A slide has a component that never resolves. Try: `npx slidev export --timeout 60000`

**`EADDRINUSE: address already in use :::3030`**
→ The export port conflicts. Add: `--port 3031` to the export command

**`Error: net::ERR_NAME_NOT_RESOLVED`**
→ Export is trying to load an external URL. Check `slides.md` for `http://` image references. All images must be local in `public/`.

**Export is slow (>2 min)**
→ Normal for large decks (30+ slides). Each slide takes ~2–3 seconds to render.

**PPTX slides look blurry**
→ PPTX export embeds slides as images. This is expected — PPTX is screenshot-based, not vector-based. Use PDF for crisp output.

**Corporate proxy / firewall blocks playwright download**
→ Options:
1. Download from a personal machine and copy the binary to `~/Library/Caches/ms-playwright/`
2. Ask IT to whitelist `storage.googleapis.com` temporarily
3. Use the PDF export workaround: print the browser page to PDF (`Cmd+P` → Save as PDF) while `npm run dev` is running
