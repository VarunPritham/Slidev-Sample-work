<template>
  <div class="layout-bento">
    <header class="header">
      <slot name="header" />
    </header>
    <main class="grid">
      <slot />
    </main>
    <footer class="footer">
      <span class="logo">● my.deck</span>
      <span class="page">{{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}</span>
    </footer>
    <div class="accent-bar" />
  </div>
</template>

<style scoped>
.layout-bento {
  display: flex;
  flex-direction: column;
  height: 100%;
  background: var(--theme-bg);
  color: var(--theme-text);
  font-family: var(--theme-font-sans);
}
.header {
  padding: 1.5rem 2.5rem 0.75rem;
}
/*
  The default slot renders a grid.
  Children use CSS classes: .bento-lg (2 cols), .bento-sm (1 col)
  Users place <div class="bento-lg"> and <div class="bento-sm"> inside
*/
.grid {
  flex: 1;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 1fr;
  gap: 0.75rem;
  padding: 0 2.5rem 0.5rem;
  overflow: hidden;
}
/* expose these as usable classes inside slides */
.grid :deep(.bento-lg) {
  grid-column: span 2;
  background: var(--theme-bg-card);
  border: 1px solid var(--theme-border);
  border-radius: 12px;
  padding: 1.5rem;
}
.grid :deep(.bento-sm) {
  grid-column: span 1;
  background: var(--theme-bg-card);
  border: 1px solid var(--theme-border);
  border-radius: 12px;
  padding: 1.25rem;
}
.footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 2.5rem 0.6rem;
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
  background: linear-gradient(90deg, var(--theme-primary), var(--theme-secondary), var(--theme-accent));
}
</style>
