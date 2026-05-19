<template>
  <div class="layout-image-grid">
    <header class="header" v-if="$slots.header"><slot name="header" /></header>
    <main class="grid">
      <div class="cell"><slot name="img1" /></div>
      <div class="cell"><slot name="img2" /></div>
      <div class="cell"><slot name="img3" /></div>
      <div class="cell"><slot name="img4" /></div>
    </main>
    <footer class="footer">
      <span class="logo">● my.deck</span>
      <span class="page">{{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}</span>
    </footer>
    <div class="accent-bar" />
  </div>
</template>

<style scoped>
.layout-image-grid { display:flex; flex-direction:column; height:100%; background:var(--theme-bg); color:var(--theme-text); font-family:var(--theme-font-sans); }
.header { padding:1.25rem 2.5rem 0.25rem; }
.grid { flex:1; display:grid; grid-template-columns:1fr 1fr; grid-template-rows:1fr 1fr; gap:0.5rem; padding:0.5rem 2.5rem 0.5rem; overflow:hidden; }
.cell { overflow:hidden; border-radius:8px; }
.cell :deep(img) { width:100%; height:100%; object-fit:cover; display:block; }
.footer { display:flex; justify-content:space-between; align-items:center; padding:0 2.5rem 0.6rem; }
.logo { font-size:0.65rem; font-weight:600; letter-spacing:0.1em; text-transform:uppercase; color:var(--theme-primary); opacity:0.7; }
.page { font-size:0.65rem; color:var(--theme-text-muted); }
.accent-bar { height:3px; background:linear-gradient(90deg,var(--theme-primary),var(--theme-secondary),var(--theme-accent)); }
</style>
