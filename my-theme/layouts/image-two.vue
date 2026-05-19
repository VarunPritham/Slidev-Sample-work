<template>
  <div class="layout-image-two">
    <main class="content">
      <div class="panel">
        <div class="img-wrap"><slot name="left" /></div>
        <div class="label" v-if="labelLeft">{{ labelLeft }}</div>
      </div>
      <div class="panel">
        <div class="img-wrap"><slot name="right" /></div>
        <div class="label" v-if="labelRight">{{ labelRight }}</div>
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
  labelLeft:  { type: String, default: '' },
  labelRight: { type: String, default: '' }
})
</script>

<style scoped>
.layout-image-two { display:flex; flex-direction:column; height:100%; background:var(--theme-bg); color:var(--theme-text); font-family:var(--theme-font-sans); }
.content { flex:1; display:flex; gap:0.5rem; padding:1rem 2.5rem 0.5rem; overflow:hidden; }
.panel { flex:1; display:flex; flex-direction:column; overflow:hidden; }
.img-wrap { flex:1; overflow:hidden; border-radius:8px; }
.img-wrap :deep(img) { width:100%; height:100%; object-fit:cover; display:block; }
.label { text-align:center; font-size:0.7rem; color:var(--theme-text-muted); padding:0.4rem 0; }
.footer { display:flex; justify-content:space-between; align-items:center; padding:0 2.5rem 0.6rem; }
.logo { font-size:0.65rem; font-weight:600; letter-spacing:0.1em; text-transform:uppercase; color:var(--theme-primary); opacity:0.7; }
.page { font-size:0.65rem; color:var(--theme-text-muted); }
.accent-bar { height:3px; background:linear-gradient(90deg,var(--theme-primary),var(--theme-secondary),var(--theme-accent)); }
</style>
