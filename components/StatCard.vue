<template>
  <div class="flex flex-col items-center justify-center bg-gray-800 rounded-xl p-6 border border-gray-700">
    <div class="text-4xl font-bold" :style="{ color: color }">{{ value }}</div>
    <div class="text-sm text-gray-400 mt-2 text-center">{{ label }}</div>
    <div
      v-if="delta !== null"
      class="text-xs mt-1"
      :class="delta > 0 ? 'text-green-400' : 'text-red-400'"
    >
      {{ delta > 0 ? '▲' : '▼' }} {{ Math.abs(delta) }}% vs baseline
    </div>
  </div>
</template>

<script setup>
defineProps({
  value: { type: String,  required: true },
  label: { type: String,  required: true },
  color: { type: String,  default: '#4EC5D4' },
  delta: { type: Number,  default: null }
})
</script>
