<template>
  <div class="layout-two-cols-header">
    <header class="header">
      <slot name="header" />
    </header>
    <div class="rule" />
    <main class="content">
      <div class="col left">
        <slot />
      </div>
      <div class="divider" />
      <div class="col right">
        <slot name="right" />
      </div>
    </main>
    <footer class="footer">
      <span class="logo">● my.deck</span>
      <span class="page">{{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}</span>
    </footer>
    <div class="accent-bar" />
  </div>
</template>

<style scoped>
.layout-two-cols-header {
  display: flex;
  flex-direction: column;
  height: 100%;
  background: var(--theme-bg);
  color: var(--theme-text);
  font-family: var(--theme-font-sans);
}
.header { padding: 2rem 3rem 0.5rem; }
.rule {
  height: 1px;
  background: var(--theme-border);
  margin: 0 3rem;
}
.content {
  flex: 1;
  display: flex;
  flex-direction: row;
  padding: 1.5rem 3rem 1rem;
  overflow: hidden;
}
.col { flex: 1; overflow: hidden; padding: 0 1.5rem; }
.col.left { padding-left: 0; }
.col.right { padding-right: 0; }
.divider {
  width: 1px;
  background: var(--theme-border);
  flex-shrink: 0;
}
.footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 3rem 0.6rem;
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
