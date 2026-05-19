<template>
  <div class="layout-image-cols">
    <div class="img-panel"><slot name="image" /></div>
    <div class="cols-panel">
      <div class="col"><slot /></div>
      <div class="divider" />
      <div class="col"><slot name="col2" /></div>
    </div>
    <footer class="footer">
      <span class="logo">● my.deck</span>
      <span class="page">{{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}</span>
    </footer>
    <div class="accent-bar" />
  </div>
</template>

<style scoped>
.layout-image-cols { display:flex; flex-direction:column; height:100%; background:var(--theme-bg); color:var(--theme-text); font-family:var(--theme-font-sans); }
.img-panel { height:42%; overflow:hidden; }
.img-panel :deep(img) { width:100%; height:100%; object-fit:cover; display:block; }
.cols-panel { flex:1; display:flex; padding:1rem 2.5rem 0.5rem; overflow:hidden; }
.col { flex:1; padding:0 1rem; overflow:hidden; }
.col:first-child { padding-left:0; }
.col:last-child  { padding-right:0; }
.divider { width:1px; background:var(--theme-border); flex-shrink:0; margin:0.25rem 0; }
.footer { display:flex; justify-content:space-between; align-items:center; padding:0 2.5rem 0.6rem; }
.logo { font-size:0.65rem; font-weight:600; letter-spacing:0.1em; text-transform:uppercase; color:var(--theme-primary); opacity:0.7; }
.page { font-size:0.65rem; color:var(--theme-text-muted); }
.accent-bar { height:3px; background:linear-gradient(90deg,var(--theme-primary),var(--theme-secondary),var(--theme-accent)); }
</style>
