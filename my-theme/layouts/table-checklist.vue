<template>
  <div class="layout-table-checklist">
    <header class="header"><slot name="header" /></header>
    <main class="content"><slot /></main>
    <footer class="footer">
      <span class="logo">● my.deck</span>
      <span class="page">{{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}</span>
    </footer>
    <div class="accent-bar" />
  </div>
</template>

<style scoped>
.layout-table-checklist { display:flex; flex-direction:column; height:100%; background:var(--theme-bg); color:var(--theme-text); font-family:var(--theme-font-sans); }
.header { padding:1.5rem 2.5rem 1rem; flex-shrink:0; }
.content { flex:1; padding:0 2rem 0.75rem; overflow:hidden; }
.footer { display:flex; justify-content:space-between; align-items:center; padding:0.4rem 2.5rem 0.6rem; flex-shrink:0; }
.logo { font-size:0.65rem; font-weight:600; letter-spacing:0.1em; text-transform:uppercase; color:var(--theme-primary); opacity:0.7; }
.page { font-size:0.65rem; color:var(--theme-text-muted); }
.accent-bar { height:3px; flex-shrink:0; background:linear-gradient(90deg,var(--theme-primary),var(--theme-secondary),var(--theme-accent)); }
</style>
