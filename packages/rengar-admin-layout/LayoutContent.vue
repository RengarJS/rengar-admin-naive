<template>
  <main class="r-layout-content" :class="{ 'r-layout--absolute': position === 'absolute' }">
    <div :style="contentStyle"><slot /></div>
  </main>
</template>
<script setup lang="ts">
defineProps<{ position?: 'absolute' | 'static'; contentStyle?: string | Record<string, string> }>()
</script>
