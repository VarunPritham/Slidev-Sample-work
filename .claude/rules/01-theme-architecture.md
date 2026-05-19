# Rule 01 — Theme Architecture

## How the theme works

The theme lives at `my-theme/`. Slidev picks it up via `theme: ./my-theme` in the
global frontmatter of `slides.md`. The folder must contain `package.json` with
`"keywords": ["slidev-theme"]` — without this Slidev ignores the folder.

```
my-theme/
├── layouts/        ← Vue SFC files — one per layout name
├── styles/
│   └── index.css   ← automatically loaded by Slidev as global CSS
└── package.json    ← registers the folder as a theme
```

## CSS token system

All design tokens are CSS custom properties in `my-theme/styles/index.css`.
**Never hardcode colors, fonts, or radii anywhere else.**

```css
:root {
  --theme-bg:          #0d0d1a;   /* slide background */
  --theme-bg-card:     #13132a;   /* elevated surfaces, cards */
  --theme-bg-code:     #0a0a15;   /* code block background */

  --theme-primary:     #7c6af7;   /* purple — main accent */
  --theme-secondary:   #4EC5D4;   /* teal — secondary accent */
  --theme-accent:      #f472b6;   /* pink — highlight/end slide */

  --theme-text:        #e2e8f0;   /* body text */
  --theme-text-muted:  #64748b;   /* captions, secondary text */
  --theme-border:      rgba(255,255,255,0.08);

  --theme-font-sans:   'Inter', sans-serif;
  --theme-font-mono:   'Fira Code', monospace;
  --theme-radius:      12px;
}
```

To change the entire deck's colour scheme: edit these variables only. Everything updates.

## How styles are applied — the hierarchy

```
my-theme/styles/index.css   ← global, applies everywhere, no scoping needed
       ↓
my-theme/layouts/*.vue      ← scoped styles for layout chrome only (header/footer/structure)
       ↓
slides.md <style> block     ← per-slide overrides (use sparingly)
```

## Layout file anatomy

Every layout file follows this exact structure:

```vue
<template>
  <div class="layout-[name]">          <!-- class name used by global CSS to scope styles -->
    <header class="header">            <!-- optional — not all layouts have a header slot -->
      <slot name="header" />
    </header>

    <main class="content">
      <slot />                         <!-- default slot — your slide markdown goes here -->
    </main>

    <footer class="footer">           <!-- every layout has this footer -->
      <span class="logo">● my.deck</span>
      <span class="page">{{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}</span>
    </footer>

    <div class="accent-bar" />         <!-- 3-colour gradient line at bottom -->
  </div>
</template>

<style scoped>
/* ONLY structural CSS here — flex layout, padding, footer, accent bar */
/* NEVER put table CSS here — it will not reach markdown-rendered elements */
.layout-[name] { display:flex; flex-direction:column; height:100%; ... }
.content { flex:1; ... }
.footer { ... }
.accent-bar { height:3px; background:linear-gradient(...); }
</style>
```

## The accent bar — used everywhere

Every layout ends with this 3-colour gradient bar at the very bottom:
```css
.accent-bar {
  height: 3px;
  background: linear-gradient(90deg, var(--theme-primary), var(--theme-secondary), var(--theme-accent));
}
```

## Footer — used in every layout except `cover` and `end`

```html
<footer class="footer">
  <span class="logo">● my.deck</span>
  <span class="page">{{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}</span>
</footer>
```

To brand for a firm: replace `● my.deck` with the firm name or an `<img>` tag pointing to a logo in `public/`.

## Slidev global API available in all layouts

```js
$slidev.nav.currentPage   // current slide number
$slidev.nav.total         // total slides
$slidev.configs.title     // deck title from frontmatter
$slidev.nav.next()        // go to next slide
$slidev.nav.prev()        // go to previous slide
```

## Adding a new layout

1. Create `my-theme/layouts/my-new-layout.vue`
2. Give the root div a unique class: `class="layout-my-new-layout"`
3. Add structural CSS in `<style scoped>` — flex structure only
4. If the layout needs table/markdown styles, add them to `styles/index.css` under `.layout-my-new-layout table { ... }`
5. Use it in slides.md: `layout: my-new-layout` in frontmatter
