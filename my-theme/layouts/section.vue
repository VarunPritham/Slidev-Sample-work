<template>
  <div class="layout-section">
    <div class="orb" />
    <div class="content">
      <div class="section-number">{{ $slidev.nav.currentPage }}</div>
      <slot />
    </div>
    <footer class="footer">
      <span class="logo">● my.deck</span>
    </footer>
    <div class="accent-bar" />
  </div>
</template>

<style scoped>
.layout-section {
  position: relative;
  display: flex;
  flex-direction: column;
  height: 100%;
  background: var(--theme-bg-card);
  color: var(--theme-text);
  font-family: var(--theme-font-sans);
  overflow: hidden;
}
.orb {
  position: absolute;
  width: 600px; height: 600px;
  border-radius: 50%;
  background: var(--theme-primary);
  filter: blur(120px);
  opacity: 0.08;
  top: 50%; left: 50%;
  transform: translate(-50%, -50%);
  pointer-events: none;
}
.content {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 3rem 4rem;
  position: relative;
  z-index: 1;
}
.section-number {
  font-size: 6rem;
  font-weight: 800;
  line-height: 1;
  color: var(--theme-primary);
  opacity: 0.25;
  margin-bottom: 0.5rem;
  font-variant-numeric: tabular-nums;
}
.footer {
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
.accent-bar {
  height: 3px;
  background: linear-gradient(90deg, var(--theme-primary), var(--theme-secondary), var(--theme-accent));
}
</style>
