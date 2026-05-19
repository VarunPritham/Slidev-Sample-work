<template>
  <div class="layout-cover">
    <div class="orb orb-1" />
    <div class="orb orb-2" />
    <div class="content">
      <slot />
    </div>
    <div class="accent-bar" />
  </div>
</template>

<style scoped>
.layout-cover {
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
  opacity: 0.2;
  pointer-events: none;
}
.orb-1 {
  width: 520px; height: 520px;
  background: var(--theme-primary);
  top: -160px; right: -80px;
}
.orb-2 {
  width: 420px; height: 420px;
  background: var(--theme-secondary);
  bottom: -120px; left: -80px;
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
.accent-bar {
  height: 3px;
  background: linear-gradient(90deg, var(--theme-primary), var(--theme-secondary), var(--theme-accent));
}
</style>
