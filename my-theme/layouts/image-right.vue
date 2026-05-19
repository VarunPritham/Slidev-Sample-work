<template>
  <div class="layout-image-right">
    <main class="content">
      <div class="text-panel">
        <slot />
      </div>
      <div class="image-panel">
        <slot name="image" />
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
.layout-image-right {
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
.text-panel {
  flex: 1;
  padding: 2.5rem 2rem 1rem 3rem;
  overflow: hidden;
}
.image-panel {
  width: 45%;
  overflow: hidden;
  flex-shrink: 0;
}
.image-panel :deep(img) {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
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
