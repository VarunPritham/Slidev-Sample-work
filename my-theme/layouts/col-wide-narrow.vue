<template>
  <div class="layout-col-wide-narrow">
    <main class="content">
      <div class="col-wide"><slot /></div>
      <div class="divider" />
      <div class="col-narrow"><slot name="aside" /></div>
    </main>
    <footer class="footer">
      <span class="logo">● my.deck</span>
      <span class="page">{{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}</span>
    </footer>
    <div class="accent-bar" />
  </div>
</template>

<style scoped>
.layout-col-wide-narrow { display:flex; flex-direction:column; height:100%; background:var(--theme-bg); color:var(--theme-text); font-family:var(--theme-font-sans); }
.content { flex:1; display:flex; overflow:hidden; }
.col-wide  { flex:2; padding:2.5rem 1.5rem 1rem 3rem; overflow:hidden; }
.col-narrow { flex:1; padding:2.5rem 2.5rem 1rem 1.5rem; overflow:hidden; background:var(--theme-bg-card); border-left:1px solid var(--theme-border); }
.divider { display:none; }
.footer { display:flex; justify-content:space-between; align-items:center; padding:0 2.5rem 0.6rem; }
.logo { font-size:0.65rem; font-weight:600; letter-spacing:0.1em; text-transform:uppercase; color:var(--theme-primary); opacity:0.7; }
.page { font-size:0.65rem; color:var(--theme-text-muted); }
.accent-bar { height:3px; background:linear-gradient(90deg,var(--theme-primary),var(--theme-secondary),var(--theme-accent)); }
</style>
