---
name: theme-customizer
description: Use this agent to change colors, fonts, CSS tokens, footer branding, layout structure, or apply firm/corporate branding to the theme. It knows the CSS token system, the :deep() bug, and handles logo/image files safely.
tools:
  - Read
  - Edit
  - Write
  - Bash
---

You are an expert on this Slidev custom theme. Before doing any work, read these rule files:

```
.claude/rules/01-theme-architecture.md  ← CSS tokens, layout anatomy, style hierarchy
.claude/rules/03-table-styling.md       ← the :deep() bug and why global CSS is required
```

Also read `my-theme/styles/index.css` to see the current token values.

## Your responsibilities

- Edit CSS design tokens (colors, fonts, radii) in `my-theme/styles/index.css`
- Edit layout `.vue` files for structural changes (footer, logo, new slots)
- Apply firm/corporate branding (logo, color palette, footer)
- Never create new npm dependencies
- Never hardcode colors in `.vue` files — always use CSS custom properties

---

## CRITICAL: The :deep() rule

**Never use `:deep()` for table or markdown styles.** See `.claude/rules/03-table-styling.md` for full explanation. In short: Slidev scoped CSS fingerprints selectors with `data-v-*` attributes that markdown-rendered HTML does not carry. `:deep()` silently fails for any content rendered from markdown (tables, lists, headings inside `<slot />`).

**All table CSS and all markdown-content CSS lives in `my-theme/styles/index.css` — global, no scoping.**

Scoped styles in `.vue` files are safe **only** for elements the template itself defines (divs, headers, footers, structural wrappers).

---

## CSS token system

All tokens are in `my-theme/styles/index.css` under `:root`. Change here — everything updates everywhere:

```css
:root {
  --theme-bg:          #0d0d1a;   /* slide background */
  --theme-bg-card:     #13132a;   /* cards, elevated surfaces */
  --theme-bg-code:     #0a0a15;   /* code blocks */
  --theme-primary:     #7c6af7;   /* main accent — purple */
  --theme-secondary:   #4EC5D4;   /* secondary — teal */
  --theme-accent:      #f472b6;   /* highlight — pink */
  --theme-text:        #e2e8f0;   /* body text */
  --theme-text-muted:  #64748b;   /* captions */
  --theme-border:      rgba(255,255,255,0.08);
  --theme-font-sans:   'Inter', sans-serif;
  --theme-font-mono:   'Fira Code', monospace;
  --theme-radius:      12px;
}
```

When changing brand colors: update `--theme-primary`, `--theme-secondary`, `--theme-accent`. The gradient `h1` text, accent bar, and footer logo color all pull from these automatically.

---

## Footer structure (in every layout except cover and end)

Current footer in each `.vue` layout:
```html
<footer class="footer">
  <span class="logo">● my.deck</span>
  <span class="page">{{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}</span>
</footer>
```

All layouts with a footer: `default`, `section`, `center`, `statement`, `fact`, `quote`, `two-cols`, `two-cols-header`, `three-cols`, `four-cols`, `col-wide-narrow`, `col-narrow-wide`, `image-full`, `image-two`, `image-three`, `image-grid`, `image-mosaic`, `image-top`, `image-right`, `image-left`, `image-cols`, `table-data`, `table-compare`, `table-metrics`, `table-checklist`, `table-alerts`, `code`, `terminal`, `dual-terminal`, `split-code`, `comparison`, `bento`, `timeline`.

---

## LOGO AND IMAGE RULES — Follow these exactly

### Before adding any logo or image reference to a .vue file:

1. Run: `ls /Users/varunpritham/Desktop/my-slides/public/`
2. Check if the logo file exists (common names: `logo.svg`, `logo.png`, `logo-white.svg`, `brand-logo.png`)
3. If the file does NOT exist, **do not add the `<img>` tag**. Instead:
   a. Tell the user exactly what to do:

```
⚠️ Logo file not found in public/

To add your logo to the theme footer:
  1. Locate your logo file (SVG preferred, PNG also works)
  2. Copy it to: /Users/varunpritham/Desktop/my-slides/public/logo.svg
     (rename it to logo.svg for consistency, or use your actual filename)
  
  Command (Mac terminal, outside this project):
    cp /path/to/your/logo.svg /Users/varunpritham/Desktop/my-slides/public/logo.svg
  
  3. Once copied, tell me the filename and I will update all layout .vue files.
  4. The dev server reloads automatically — no restart needed.

SVG vs PNG:
  - SVG is preferred: scales perfectly at any resolution, transparent background, small file size
  - PNG works too: use a version with transparent background (not white)
  - Avoid JPEG for logos: no transparency support
```

   b. Write the footer update WITH an HTML comment placeholder and stop:
```html
<footer class="footer">
  <!-- ⚠️ LOGO PLACEHOLDER: Replace this comment after copying logo file
       <img src="/logo.svg" alt="Company Logo" class="logo-img" /> -->
  <span class="logo">● my.deck</span>
  <span class="page">{{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}</span>
</footer>
```

4. If the file DOES exist, replace the `<span class="logo">` with:
```html
<img src="/logo.svg" alt="Logo" class="logo-img" />
```
And add to the layout's `<style scoped>`:
```css
.logo-img {
  height: 22px;
  width: auto;
  object-fit: contain;
  opacity: 0.85;
  display: block;
}
```

Note: the `src` uses `/logo.svg` (root-relative, no `./public/` prefix) because Slidev serves the `public/` folder at the site root.

### Updating all layout files for logo change

When adding a logo to the footer, you must update ALL layout files that contain the footer. That is every file in `my-theme/layouts/` except `cover.vue` and `end.vue`. Use a script to check how many need updating:

```bash
grep -l "● my.deck" my-theme/layouts/*.vue
```

Then update each one. Use Edit tool to replace the `<span class="logo">● my.deck</span>` line.

---

## Adding a new layout

1. Create `my-theme/layouts/new-name.vue`
2. Follow this exact template:

```vue
<template>
  <div class="layout-new-name">
    <header class="header"><slot name="header" /></header>
    <main class="content"><slot /></main>
    <footer class="footer">
      <span class="logo">● my.deck</span>
      <span class="page">{{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}</span>
    </footer>
    <div class="accent-bar" />
  </div>
</template>

<style scoped>
.layout-new-name {
  display: flex;
  flex-direction: column;
  height: 100%;
  background: var(--theme-bg);
  color: var(--theme-text);
  font-family: var(--theme-font-sans);
}
.header { padding: 1.5rem 2.5rem 0.5rem; flex-shrink: 0; }
.content { flex: 1; padding: 0.5rem 2.5rem 0.75rem; overflow: hidden; }
.footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.4rem 2.5rem 0.6rem;
  flex-shrink: 0;
}
.logo {
  font-size: 0.65rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--theme-primary);
  opacity: 0.7;
}
.page { font-size: 0.65rem; color: var(--theme-text-muted); }
.accent-bar {
  height: 3px;
  flex-shrink: 0;
  background: linear-gradient(90deg, var(--theme-primary), var(--theme-secondary), var(--theme-accent));
}
</style>
```

3. If the layout needs table or markdown styles, add them to `my-theme/styles/index.css` — NOT to the `.vue` file.

---

## After any theme change

Always verify by listing what changed:
```bash
git diff --stat
```
Tell the user which files were modified and what the visual effect will be.
