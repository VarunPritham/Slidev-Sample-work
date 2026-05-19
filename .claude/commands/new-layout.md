---
description: Create a new layout .vue file in my-theme/layouts/ following all architecture rules. Usage: /new-layout <name> "<description of what it should do>". Example: /new-layout stat-grid "4 stat cards in a 2x2 grid with a header title"
---

The user wants to create a new layout. Their request: $ARGUMENTS

## What you must do

**Step 1 — Parse and validate**

Extract:
- `name`: the layout name (kebab-case). This becomes the filename and the `layout:` frontmatter value.
- `description`: what the layout should look like/do

Validate the name:
- Must be kebab-case (e.g. `stat-grid`, `hero-split`)
- Must not conflict with existing layouts: run `ls /Users/varunpritham/Desktop/my-slides/my-theme/layouts/` and check

If the name conflicts, tell the user and ask for a different name.

**Step 2 — Read the architecture rules**

Read `.claude/rules/01-theme-architecture.md` for the exact layout file structure every layout must follow.

**Step 3 — Design the layout structure**

Based on the description, determine:
- What slots are needed (default? header? named slots like `::right::`, `::aside::`, `::col2::`?)
- What the flex/grid structure should be
- Whether it needs a header slot above the content
- Whether it has a footer (every layout except `cover` and `end` must have the footer)

**Step 4 — Write the .vue file**

Create `my-theme/layouts/<name>.vue` following this exact anatomy:

```vue
<template>
  <div class="layout-<name>">
    <!-- header slot — include if layout has a title area -->
    <header class="header"><slot name="header" /></header>

    <!-- content area — adapt structure for the layout's purpose -->
    <main class="content">
      <slot />
      <!-- additional named slots as needed -->
    </main>

    <!-- footer — REQUIRED in all layouts except cover and end -->
    <footer class="footer">
      <span class="logo">● my.deck</span>
      <span class="page">{{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}</span>
    </footer>

    <!-- accent bar — REQUIRED in all layouts -->
    <div class="accent-bar" />
  </div>
</template>

<style scoped>
/* STRUCTURAL CSS ONLY here
   Never put table, markdown, or content styles here — see rules/03-table-styling.md */
.layout-<name> {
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

**Never use CSS tokens as literal color values** — always use `var(--theme-*)` custom properties. The tokens are defined in `my-theme/styles/index.css`.

**Step 5 — If the layout needs markdown/content CSS**

If the layout will render styled tables or styled content from markdown (not from its own template divs), add the CSS to `my-theme/styles/index.css` — NOT to the `.vue` file's `<style scoped>`. See `.claude/rules/03-table-styling.md` for why.

Pattern for adding content styles in `index.css`:
```css
/* == NEW LAYOUT: <name> == */
.layout-<name> .some-element { ... }
```

**Step 6 — Write a usage example**

After creating the file, show the user exactly how to use the new layout in `slides.md`:

```md
---
layout: <name>
---
::header::
# Title Here

[default slot content here]
```

**Step 7 — Confirm and verify**

```bash
ls /Users/varunpritham/Desktop/my-slides/my-theme/layouts/<name>.vue
```

Tell the user:
- The new layout is ready at `my-theme/layouts/<name>.vue`
- How to use it (`layout: <name>` in frontmatter)
- Which slots are available
- If any CSS was added to `index.css` and why
