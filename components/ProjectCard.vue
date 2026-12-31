<template>
  <div class="flex flex-col overflow-hidden rounded-lg border border-gray-800 bg-slate-600/40 drop-shadow-md">
    <img v-if="imageSrc" :src="imageSrc" :alt="title" loading="lazy" class="aspect-video w-full object-cover">
    <div v-else class="aspect-video flex items-center justify-center bg-slate-800 text-slate-300">
      Photo coming soon
    </div>
    <div class="p-4">
      <h2 class="text-2xl font-semibold">{{ title }}</h2>
      <p v-if="description" class="mt-2 text-gray-300">{{ description }}</p>
    </div>
  </div>
</template>

<script setup>
defineProps([
  'title',
  'description',
  'imageSrc'
])
</script>
