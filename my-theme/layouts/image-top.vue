<template>
  <div class="layout-image-top">
    <div class="img-panel"><slot name="image" /></div>
    <div class="text-panel"><slot /></div>
    <footer class="footer">
      <span class="logo">● my.deck</span>
      <span class="page">{{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}</span>
    </footer>
    <div class="accent-bar" />
  </div>
</template>

<style scoped>
.layout-image-top { display:flex; flex-direction:column; height:100%; background:var(--theme-bg); color:var(--theme-text); font-family:var(--theme-font-sans); }
.img-panel { height:45%; overflow:hidden; }
.img-panel :deep(img) { width:100%; height:100%; object-fit:cover; display:block; }
.text-panel { flex:1; padding:1.25rem 3rem 0.5rem; overflow:hidden; }
.footer { display:flex; justify-content:space-between; align-items:center; padding:0 3rem 0.6rem; }
.logo { font-size:0.65rem; font-weight:600; letter-spacing:0.1em; text-transform:uppercase; color:var(--theme-primary); opacity:0.7; }
.page { font-size:0.65rem; color:var(--theme-text-muted); }
.accent-bar { height:3px; background:linear-gradient(90deg,var(--theme-primary),var(--theme-secondary),var(--theme-accent)); }
</style>
