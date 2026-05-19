<template>
  <div class="layout-image-full">
    <slot name="image" />
    <div class="overlay" v-if="$slots.default">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.layout-image-full {
  position:relative; height:100%; width:100%; overflow:hidden;
  background:var(--theme-bg);
}
.layout-image-full :deep(img) {
  width:100%; height:100%; object-fit:cover; display:block;
}
.overlay {
  position:absolute; bottom:0; left:0; right:0;
  padding:2rem 3rem;
  background:linear-gradient(to top, rgba(0,0,0,0.85) 0%, transparent 100%);
  color:#fff;
}
.overlay :deep(h1),
.overlay :deep(h2),
.overlay :deep(p) { color:#fff; margin:0 0 0.4rem; }
</style>
