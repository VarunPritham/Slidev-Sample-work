<template>
  <div class="layout-comparison">
    <main class="content">
      <div class="panel before">
        <div class="panel-label">{{ labelLeft }}</div>
        <div class="panel-body">
          <slot />
        </div>
      </div>
      <div class="panel after">
        <div class="panel-label">{{ labelRight }}</div>
        <div class="panel-body">
          <slot name="right" />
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
  labelLeft:  { type: String, default: 'Before' },
  labelRight: { type: String, default: 'After'  }
})
</script>

<style scoped>
.layout-comparison {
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
  overflow: hidden;
}
.panel {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}
.panel.before { border-right: 1px solid var(--theme-border); }
.panel-label {
  padding: 0.75rem 2rem;
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}
.panel.before .panel-label { color: #f87171; background: rgba(248,113,113,0.06); }
.panel.after  .panel-label { color: #4ade80; background: rgba(74,222,128,0.06); }
.panel-body { flex: 1; padding: 1.5rem 2rem; overflow: hidden; }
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
