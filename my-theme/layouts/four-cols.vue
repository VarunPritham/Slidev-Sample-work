<template>
  <div class="layout-four-cols">
    <header class="header"><slot name="header" /></header>
    <main class="content">
      <div class="col"><slot /></div>
      <div class="divider" />
      <div class="col"><slot name="col2" /></div>
      <div class="divider" />
      <div class="col"><slot name="col3" /></div>
      <div class="divider" />
      <div class="col"><slot name="col4" /></div>
    </main>
    <footer class="footer">
      <span class="logo">● my.deck</span>
      <span class="page">{{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}</span>
    </footer>
    <div class="accent-bar" />
  </div>
</template>

<style scoped>
.layout-four-cols { display:flex; flex-direction:column; height:100%; background:var(--theme-bg); color:var(--theme-text); font-family:var(--theme-font-sans); }
.header { padding:1.5rem 2.5rem 0.5rem; }
.content { flex:1; display:flex; padding:0.75rem 2.5rem 0.5rem; overflow:hidden; }
.col { flex:1; padding:0 1rem; overflow:hidden; }
.col:first-child { padding-left:0; }
.col:last-child  { padding-right:0; }
.divider { width:1px; background:var(--theme-border); flex-shrink:0; }
.footer { display:flex; justify-content:space-between; align-items:center; padding:0 2.5rem 0.6rem; }
.logo { font-size:0.65rem; font-weight:600; letter-spacing:0.1em; text-transform:uppercase; color:var(--theme-primary); opacity:0.7; }
.page { font-size:0.65rem; color:var(--theme-text-muted); }
.accent-bar { height:3px; background:linear-gradient(90deg,var(--theme-primary),var(--theme-secondary),var(--theme-accent)); }
</style>
