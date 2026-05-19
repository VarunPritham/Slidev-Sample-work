<template>
  <div class="layout-code">
    <header class="header" v-if="$slots.header">
      <slot name="header" />
    </header>
    <main class="content">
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
.layout-code {
  display: flex;
  flex-direction: column;
  height: 100%;
  background: var(--theme-bg-code);
  color: var(--theme-text);
  font-family: var(--theme-font-sans);
}
.header {
  padding: 1.5rem 2.5rem 0.75rem;
  border-bottom: 1px solid var(--theme-border);
}
.content {
  flex: 1;
  padding: 1.5rem 2.5rem 1rem;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  justify-content: center;
}
/* make code blocks fill available space */
.content :deep(pre) {
  flex: 1;
  margin: 0;
  height: 100%;
  border-radius: 8px;
  border: 1px solid var(--theme-border);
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
