---
description: Apply firm/corporate branding to the theme — logo in footer, brand colors, fonts. Walks through every step including exactly where to copy logo files. Run with no arguments: /apply-branding
---

You are applying corporate branding to this Slidev theme. This is a careful multi-step process. Work through each step methodically and tell the user what you are doing at every stage.

## STEP 1 — Audit what already exists

Run these commands and show the results:

```bash
ls /Users/varunpritham/Desktop/my-slides/public/ 2>/dev/null && echo "--- public/ exists" || echo "--- public/ is EMPTY or missing"
```

```bash
grep "theme-primary\|theme-secondary\|theme-accent\|theme-font-sans" /Users/varunpritham/Desktop/my-slides/my-theme/styles/index.css | head -10
```

Tell the user what logo files (if any) are already in `public/` and what the current brand colors are.

---

## STEP 2 — Logo file check (CRITICAL)

Run:
```bash
ls /Users/varunpritham/Desktop/my-slides/public/*.{svg,png,jpg,jpeg,webp} 2>/dev/null || echo "NO image files found in public/"
```

### If NO logo file exists:

Print this entire block to the user verbatim — do not paraphrase it:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚠️  LOGO FILE NEEDED — ACTION REQUIRED BEFORE CONTINUING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Your logo file needs to be in the public/ folder before it
can appear in the slides. Here is exactly what to do:

1. FIND your logo file on your computer
   Common locations: Desktop, Downloads, brand assets folder
   Your IT/design team may have a logo kit — ask for:
     - "White/light version on transparent background"
     - SVG format preferred, PNG also works

2. COPY the file to the project:

   Open a terminal window (separate from this session) and run:

   cp "/path/to/your/logo.svg" "/Users/varunpritham/Desktop/my-slides/public/logo.svg"

   Replace /path/to/your/logo.svg with the actual path to your file.
   
   Or drag-and-drop the file into this folder using Finder:
   /Users/varunpritham/Desktop/my-slides/public/

3. NAMING CONVENTION — rename your file to one of:
     logo.svg      ← preferred (SVG scales at all sizes)
     logo.png      ← use if SVG not available
     logo-white.svg ← if you have a white version specifically

4. FORMAT GUIDANCE:
   ✓ SVG  — best: scalable, transparent background, tiny file size
   ✓ PNG  — good: use a version with transparent background (not white bg)
   ✗ JPEG — avoid: no transparency support, logo will have white box around it
   ✗ GIF  — avoid

5. After copying, come back and tell me:
   - The exact filename you used (e.g. "logo.svg")
   - I will then update ALL layout .vue files to show your logo

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Then WAIT — do not proceed with logo changes. Ask the user: "Once you have copied the logo file, tell me the filename and I will continue."

### If a logo file IS found:

Tell the user what was found:
> "Found logo file: `public/logo.svg` (or whatever was found). I will use this in the footer."

Ask: "Is this the correct logo to use? (y/n)"

---

## STEP 3 — Brand colors

Ask the user:

```
What are your firm's brand colors? If you have hex codes, share them.
If you are not sure, here are the current defaults:
  Primary (purple):   #7c6af7
  Secondary (teal):   #4EC5D4  
  Accent (pink):      #f472b6

Tell me any or all of these — I will update only what you provide.
You can also say "keep defaults" to skip color changes.

Common formats accepted: #3b82f6  or  rgb(59, 130, 246)
```

Wait for the user's response, then parse the hex codes.

---

## STEP 4 — Apply color changes to index.css

Read `my-theme/styles/index.css` first. Then use Edit to update the `:root` block with the new color values.

Update only the tokens the user specified. For unchanged tokens, keep existing values.

After the edit, show the user the updated `:root` block:
```bash
grep -A 20 ":root {" /Users/varunpritham/Desktop/my-slides/my-theme/styles/index.css | head -22
```

---

## STEP 5 — Apply logo to all layout files

If the logo file exists (confirmed in Step 2), update every layout `.vue` file that contains the footer.

First, find all footer-bearing layouts:
```bash
grep -l "● my.deck" /Users/varunpritham/Desktop/my-slides/my-theme/layouts/*.vue
```

For each file found, use the Edit tool to:

1. Replace:
```html
<span class="logo">● my.deck</span>
```
with:
```html
<img src="/logo.svg" alt="Logo" class="logo-img" />
```
(use the actual filename from Step 2, not necessarily `logo.svg`)

2. Add to the `<style scoped>` block in that same file:
```css
.logo-img {
  height: 22px;
  width: auto;
  object-fit: contain;
  opacity: 0.85;
  display: block;
}
```

Note: The `src` path uses `/logo.svg` — a root-relative path. Slidev serves the `public/` folder at `/`. Do NOT write `./public/logo.svg` — that is wrong for Vue template `src` attributes.

Process all files found by the grep command. After editing, verify:
```bash
grep -l "logo-img\|logo.svg" /Users/varunpritham/Desktop/my-slides/my-theme/layouts/*.vue | wc -l
```

---

## STEP 6 — Optional: update the deck title

Ask: "Would you like to update the presentation title? It appears in the browser tab and can be set in the global frontmatter of slides.md. Current title: [read from slides.md]"

If yes, edit the first frontmatter block of `slides.md` and update `title:`.

---

## STEP 7 — Final summary

Print a complete summary:

```
✅ Branding applied

Colors updated:
  --theme-primary:   [new or unchanged value]
  --theme-secondary: [new or unchanged value]
  --theme-accent:    [new or unchanged value]

Logo:
  [✓ Applied to N layout files / ⚠️ Skipped — logo file not provided]
  File used: public/logo.svg

Files modified:
  my-theme/styles/index.css
  my-theme/layouts/*.vue  (N files)

To preview changes:
  npm run dev
  Open: http://localhost:3030

If the logo looks too large or small, adjust `height: 22px` in
the .logo-img style inside any layout .vue file.
```
