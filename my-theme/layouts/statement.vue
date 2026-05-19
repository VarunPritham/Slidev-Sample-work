<template>
  <div class="layout-statement">
    <div class="content">
      <slot />
    </div>
    <footer class="footer">
      <span class="logo">● my.deck</span>
      <span class="page">{{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}</span>
    </footer>
    <div class="accent-bar" />
  </div>
</template>

<style scoped>
.layout-statement {
  display: flex;
  flex-direction: column;
  height: 100%;
  background: var(--theme-bg);
  color: var(--theme-text);
  font-family: var(--theme-font-sans);
}
.content {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: flex-start;
  padding: 2rem 3.5rem;
}
/* make whatever text is in the slot very large */
.content :deep(p),
.content :deep(h1),
.content :deep(h2) {
  font-size: 2.8rem;
  font-weight: 700;
  line-height: 1.25;
  max-width: 80%;
  background: linear-gradient(135deg, var(--theme-text) 60%, var(--theme-text-muted));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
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
