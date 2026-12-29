<script setup lang="ts">
const version = 'v3: GitHub webhook · Auto deploy on push'
const count = ref(0)
</script>

<template>
  <main class="card">
    <h1>Nuxt Editor Test</h1>
    <p>Phiên bản: <strong>{{ version }}</strong></p>
    <button @click="count++">Đã bấm {{ count }} lần</button>
  </main>
</template>
