<script setup>
defineProps({
  title: String,
  description: String
})
</script>

<template>
  <div class="bg-pink-50 border border-pink-200 p-6 rounded-xl shadow-sm">
    <h2 class="text-2xl font-bold text-rose-900 mb-2">{{ title }}</h2>
    <p class="text-gray-700">{{ description }}</p>
  </div>
</template>