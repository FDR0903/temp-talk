<script setup lang="ts">
withDefaults(defineProps<{ label: string; x?: number; y?: number }>(), { x: 0, y: 0 })
</script>

<template>
  <g class="block-frame" :transform="`translate(${x} ${y})`">
    <rect class="block-frame-outline" width="266" height="99" rx="4" fill="#eef2f6" stroke="#475569" stroke-width="1.5" />
    <text x="133" y="23" text-anchor="middle" class="block-frame-title">{{ label }}</text>
    <line x1="14" y1="32" x2="252" y2="32" stroke="#cbd5e1" />
    <slot />
  </g>
</template>

<style scoped>
.block-frame-title { fill: #334155; font-family: inherit; font-size: 18px; font-weight: 600; }
</style>
