<script setup lang="ts">
const { data } = await useFetch('/api/hello')
</script>

<template>
  <main style="font-family: system-ui, sans-serif; max-width: 640px; margin: 40px auto; padding: 0 16px">
    <NuxtRouteAnnouncer />
    <h1>Nuxt on Figala</h1>
    <p>{{ data?.message }}</p>
    <p>Edit <code>app/app.vue</code> and push: every push deploys.</p>
  </main>
</template>
