<template>
  <div class="layout-image-mosaic">
    <header class="header" v-if="$slots.header"><slot name="header" /></header>
    <main class="mosaic">
      <div class="cell-big"><slot name="main" /></div>
      <div class="cell-stack">
        <div class="cell-sm"><slot name="img2" /></div>
        <div class="cell-sm"><slot name="img3" /></div>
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
.layout-image-mosaic { display:flex; flex-direction:column; height:100%; background:var(--theme-bg); color:var(--theme-text); font-family:var(--theme-font-sans); }
.header { padding:1.25rem 2.5rem 0.25rem; }
.mosaic { flex:1; display:flex; gap:0.5rem; padding:0.5rem 2.5rem 0.5rem; overflow:hidden; }
.cell-big { flex:3; overflow:hidden; border-radius:8px; }
.cell-big :deep(img) { width:100%; height:100%; object-fit:cover; display:block; }
.cell-stack { flex:2; display:flex; flex-direction:column; gap:0.5rem; }
.cell-sm { flex:1; overflow:hidden; border-radius:8px; }
.cell-sm :deep(img) { width:100%; height:100%; object-fit:cover; display:block; }
.footer { display:flex; justify-content:space-between; align-items:center; padding:0 2.5rem 0.6rem; }
.logo { font-size:0.65rem; font-weight:600; letter-spacing:0.1em; text-transform:uppercase; color:var(--theme-primary); opacity:0.7; }
.page { font-size:0.65rem; color:var(--theme-text-muted); }
.accent-bar { height:3px; background:linear-gradient(90deg,var(--theme-primary),var(--theme-secondary),var(--theme-accent)); }
</style>
