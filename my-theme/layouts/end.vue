<template>
  <div class="layout-end">
    <div class="orb orb-1" />
    <div class="orb orb-2" />
    <div class="content">
      <div class="thankyou">Thank you</div>
      <slot />
    </div>
    <footer class="footer">
      <span class="logo">● my.deck</span>
    </footer>
    <div class="accent-bar" />
  </div>
</template>

<style scoped>
.layout-end {
  position: relative;
  display: flex;
  flex-direction: column;
  height: 100%;
  background: var(--theme-bg);
  color: var(--theme-text);
  font-family: var(--theme-font-sans);
  overflow: hidden;
}
.orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(90px);
  opacity: 0.15;
  pointer-events: none;
}
.orb-1 {
  width: 400px; height: 400px;
  background: var(--theme-accent);
  bottom: -100px; right: -60px;
}
.orb-2 {
  width: 300px; height: 300px;
  background: var(--theme-primary);
  top: -80px; left: -60px;
}
.content {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 3rem;
  position: relative;
  z-index: 1;
}
.thankyou {
  font-size: 4rem;
  font-weight: 800;
  background: linear-gradient(135deg, var(--theme-primary), var(--theme-accent));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  margin-bottom: 1.5rem;
}
.content :deep(p) {
  color: var(--theme-text-muted);
  font-size: 0.95rem;
  margin: 0.25rem 0;
}
.content :deep(a) {
  color: var(--theme-secondary);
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
