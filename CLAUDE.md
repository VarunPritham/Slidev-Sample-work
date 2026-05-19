# Slidev Custom Theme — Project Guide

## What this project is
A Slidev presentation project with a fully custom theme (`my-theme/`) built from scratch.
No extra npm packages beyond what Slidev ships. Safe to replicate at a corporate environment.

## Stack
- **Slidev** — presentation framework (markdown → browser slides)
- **Vue 3** — component system (`.vue` files)
- **UnoCSS** — utility CSS (built into Slidev, like Tailwind)
- **Plain CSS** — all theme styles, no CSS libraries

## Project structure
```
my-slides/
├── slides.md              ← all presentation content lives here
├── components/            ← custom Vue components (auto-imported)
├── my-theme/              ← custom theme folder
│   ├── layouts/           ← 33 layout files
│   ├── styles/index.css   ← ALL theme CSS — tokens + table styles
│   └── package.json       ← registers folder as a Slidev theme
├── package.json
└── .claude/rules/         ← detailed rules for working on this project
```

## Dev commands
```bash
npm run dev      # start dev server → http://localhost:3030
npm run build    # build static site → dist/
npm run export   # export PDF (requires playwright-chromium)
```

## Detailed rules — read these before making any changes
| Rule file | Covers |
|---|---|
| `.claude/rules/01-theme-architecture.md` | Theme structure, CSS token system, how styles flow |
| `.claude/rules/02-layouts.md` | All 33 layouts — usage, slots, props |
| `.claude/rules/03-table-styling.md` | Table CSS — the `:deep()` bug, global CSS fix, all 5 table types |
| `.claude/rules/04-vue-components.md` | Writing Vue components, props, reactivity |
| `.claude/rules/05-slides-syntax.md` | slides.md frontmatter, slot syntax, markdown rules |

## Critical rules (short version)
1. **Never use `:deep()` for table styles** — it does not reach markdown-rendered tables. Use global CSS in `my-theme/styles/index.css` scoped to the layout class instead.
2. **All CSS tokens live in `my-theme/styles/index.css`** — never hardcode colors in layout files.
3. **Table styles are global** — all 5 table layouts get their CSS from `styles/index.css`, not from their `.vue` files.
4. **Named slots in slides.md use `::slotname::` syntax** — not `#slotname` or any Vue syntax.
5. **No extra npm packages** — everything must work with Slidev's built-in dependencies only.
6. **`theme: ./my-theme`** in slides.md frontmatter — local path, not a package name.
