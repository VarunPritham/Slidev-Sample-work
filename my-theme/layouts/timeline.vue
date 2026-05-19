<template>
  <div class="layout-timeline">
    <header class="header">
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
.layout-timeline {
  display: flex;
  flex-direction: column;
  height: 100%;
  background: var(--theme-bg);
  color: var(--theme-text);
  font-family: var(--theme-font-sans);
}
.header { padding: 1.75rem 3rem 0.5rem; }
.content {
  flex: 1;
  padding: 1rem 3rem;
  display: flex;
  align-items: center;
  overflow: hidden;
}
/*
  Timeline items: users put <div class="tl-item"> blocks inside
  Each item has a .tl-dot, .tl-date, .tl-title
*/
.content :deep(.tl-items) {
  display: flex;
  flex-direction: row;
  align-items: flex-start;
  width: 100%;
  position: relative;
  padding-top: 2rem;
}
/* the spine line */
.content :deep(.tl-items)::before {
  content: '';
  position: absolute;
  top: 1rem;
  left: 0; right: 0;
  height: 2px;
  background: linear-gradient(90deg, var(--theme-primary), var(--theme-secondary));
  transform: translateY(-50%);
}
.content :deep(.tl-item) {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  position: relative;
}
.content :deep(.tl-dot) {
  width: 12px; height: 12px;
  border-radius: 50%;
  background: var(--theme-primary);
  border: 2px solid var(--theme-bg);
  box-shadow: 0 0 0 2px var(--theme-primary);
  margin-bottom: 0.75rem;
  flex-shrink: 0;
}
.content :deep(.tl-date) {
  font-size: 0.65rem;
  color: var(--theme-primary);
  font-weight: 600;
  letter-spacing: 0.05em;
  margin-bottom: 0.25rem;
}
.content :deep(.tl-title) {
  font-size: 0.8rem;
  color: var(--theme-text);
  font-weight: 600;
  text-align: center;
}
.content :deep(.tl-desc) {
  font-size: 0.7rem;
  color: var(--theme-text-muted);
  text-align: center;
  margin-top: 0.2rem;
  line-height: 1.4;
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
