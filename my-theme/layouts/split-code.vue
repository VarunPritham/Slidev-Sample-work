<template>
  <div class="layout-split-code">
    <header class="header" v-if="$slots.header"><slot name="header" /></header>
    <main class="content">
      <div class="code-panel"><slot /></div>
      <div class="notes-panel">
        <div class="notes-label">Notes</div>
        <slot name="notes" />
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
.layout-split-code { display:flex; flex-direction:column; height:100%; background:var(--theme-bg-code); color:var(--theme-text); font-family:var(--theme-font-sans); }
.header { padding:1.25rem 2.5rem 0.5rem; border-bottom:1px solid var(--theme-border); }
.content { flex:1; display:flex; overflow:hidden; }
.code-panel { flex:3; padding:1.25rem 1.5rem 0.5rem 2.5rem; overflow:hidden; display:flex; flex-direction:column; }
.code-panel :deep(pre) { flex:1; margin:0; border-radius:8px; border:1px solid var(--theme-border); }
.notes-panel {
  flex:2; padding:1.25rem 2.5rem 0.5rem 1.5rem;
  border-left:1px solid var(--theme-border);
  background:var(--theme-bg); overflow:auto;
}
.notes-label {
  font-size:0.65rem; font-weight:700; letter-spacing:0.1em;
  text-transform:uppercase; color:var(--theme-primary);
  margin-bottom:0.75rem; opacity:0.7;
}
/* numbered annotation items */
.notes-panel :deep(ol) { padding-left:1.25rem; }
.notes-panel :deep(li) {
  font-size:0.82rem; color:var(--theme-text);
  margin-bottom:0.6rem; line-height:1.5;
}
.notes-panel :deep(code) {
  font-family:var(--theme-font-mono); font-size:0.78rem;
  background:var(--theme-bg-code); color:var(--theme-secondary);
  padding:0.1rem 0.35rem; border-radius:3px;
}
.footer { display:flex; justify-content:space-between; align-items:center; padding:0 2.5rem 0.6rem; background:var(--theme-bg); }
.logo { font-size:0.65rem; font-weight:600; letter-spacing:0.1em; text-transform:uppercase; color:var(--theme-primary); opacity:0.7; }
.page { font-size:0.65rem; color:var(--theme-text-muted); }
.accent-bar { height:3px; background:linear-gradient(90deg,var(--theme-primary),var(--theme-secondary),var(--theme-accent)); }
</style>
