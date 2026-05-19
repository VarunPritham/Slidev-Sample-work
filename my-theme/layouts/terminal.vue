<template>
  <div class="layout-terminal">
    <main class="content">
      <div class="window">
        <div class="window-bar">
          <span class="dot dot-red" />
          <span class="dot dot-yellow" />
          <span class="dot dot-green" />
          <span class="window-title">{{ title }}</span>
        </div>
        <div class="window-body">
          <slot />
        </div>
      </div>
    </main>
    <footer class="footer">
      <span class="logo">● my.deck</span>
      <span class="page">{{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}</span>
    </footer>
    <div class="accent-bar" />
  </div>
</template>

<script setup>
defineProps({
  title: { type: String, default: 'bash' }
})
</script>

<style scoped>
.layout-terminal {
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
  justify-content: center;
  padding: 1.5rem 3rem 1rem;
}
.window {
  width: 100%;
  border-radius: 10px;
  overflow: hidden;
  border: 1px solid var(--theme-border);
  box-shadow: 0 20px 60px rgba(0,0,0,0.5);
}
.window-bar {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 0.65rem 1rem;
  background: #2a2a3a;
  border-bottom: 1px solid var(--theme-border);
}
.dot {
  width: 12px; height: 12px;
  border-radius: 50%;
}
.dot-red    { background: #ff5f57; }
.dot-yellow { background: #febc2e; }
.dot-green  { background: #28c840; }
.window-title {
  flex: 1;
  text-align: center;
  font-size: 0.7rem;
  color: var(--theme-text-muted);
  font-family: var(--theme-font-mono);
}
.window-body {
  background: #0d0d0d;
  padding: 1.5rem;
  font-family: var(--theme-font-mono);
  font-size: 0.85rem;
  color: #e2e8f0;
  min-height: 200px;
}
.window-body :deep(pre),
.window-body :deep(code) {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  color: #a8ff78;
  font-family: var(--theme-font-mono);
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
