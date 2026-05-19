<template>
  <div class="layout-quote">
    <div class="content">
      <div class="quotemark">"</div>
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
.layout-quote {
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
  flex-direction: column;
  justify-content: center;
  padding: 1rem 4rem 1rem 3.5rem;
  position: relative;
}
.quotemark {
  font-size: 10rem;
  line-height: 0.6;
  color: var(--theme-primary);
  opacity: 0.3;
  font-family: Georgia, serif;
  margin-bottom: 1rem;
  user-select: none;
}
/* h2 = the quote text, h3 = attribution */
.content :deep(h2) {
  font-size: 1.8rem;
  font-weight: 500;
  line-height: 1.45;
  color: var(--theme-text);
  max-width: 80%;
}
.content :deep(h3) {
  font-size: 0.9rem;
  font-weight: 400;
  color: var(--theme-primary);
  margin-top: 1.5rem;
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
