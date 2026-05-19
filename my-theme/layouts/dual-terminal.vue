<template>
  <div class="layout-dual-terminal">
    <header class="header" v-if="$slots.header"><slot name="header" /></header>
    <main class="content">
      <div class="window">
        <div class="window-bar">
          <span class="dot dot-red"/><span class="dot dot-yellow"/><span class="dot dot-green"/>
          <span class="window-title">{{ titleLeft }}</span>
        </div>
        <div class="window-body"><slot /></div>
      </div>
      <div class="window">
        <div class="window-bar">
          <span class="dot dot-red"/><span class="dot dot-yellow"/><span class="dot dot-green"/>
          <span class="window-title">{{ titleRight }}</span>
        </div>
        <div class="window-body"><slot name="right" /></div>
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
  titleLeft:  { type: String, default: 'terminal 1' },
  titleRight: { type: String, default: 'terminal 2' }
})
</script>

<style scoped>
.layout-dual-terminal { display:flex; flex-direction:column; height:100%; background:var(--theme-bg); color:var(--theme-text); font-family:var(--theme-font-sans); }
.header { padding:1.25rem 2.5rem 0.5rem; }
.content { flex:1; display:flex; gap:0.75rem; padding:0.5rem 2.5rem 0.5rem; overflow:hidden; }
.window { flex:1; display:flex; flex-direction:column; border-radius:10px; overflow:hidden; border:1px solid var(--theme-border); }
.window-bar { display:flex; align-items:center; gap:6px; padding:0.6rem 1rem; background:#2a2a3a; border-bottom:1px solid var(--theme-border); flex-shrink:0; }
.dot { width:11px; height:11px; border-radius:50%; }
.dot-red    { background:#ff5f57; }
.dot-yellow { background:#febc2e; }
.dot-green  { background:#28c840; }
.window-title { flex:1; text-align:center; font-size:0.65rem; color:var(--theme-text-muted); font-family:var(--theme-font-mono); }
.window-body { flex:1; background:#0d0d0d; padding:1rem 1.25rem; font-family:var(--theme-font-mono); font-size:0.78rem; color:#a8ff78; overflow:auto; }
.window-body :deep(pre), .window-body :deep(code) { background:transparent!important; border:none!important; padding:0!important; color:inherit; font-family:inherit; }
.footer { display:flex; justify-content:space-between; align-items:center; padding:0 2.5rem 0.6rem; }
.logo { font-size:0.65rem; font-weight:600; letter-spacing:0.1em; text-transform:uppercase; color:var(--theme-primary); opacity:0.7; }
.page { font-size:0.65rem; color:var(--theme-text-muted); }
.accent-bar { height:3px; background:linear-gradient(90deg,var(--theme-primary),var(--theme-secondary),var(--theme-accent)); }
</style>
