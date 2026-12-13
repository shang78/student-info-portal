<script setup>
defineProps({
  name: String,
  age: Number,
  course: String,
  year: String,
  email: String
})
</script>

<template>
  <div class="bg-pink-50 p-6 rounded-xl shadow-md border-t-4 border-rose-400 hover:shadow-lg transition">
    <h3 class="text-xl font-bold text-rose-900 mb-2">{{ name }}</h3>
    <div class="space-y-1 text-gray-700">
      <p><strong>Age:</strong> {{ age }}</p>
      <p><strong>Course:</strong> {{ course }}</p>
      <p><strong>Year:</strong> {{ year }}</p>
      <p class="text-sm text-rose-600 mt-3">{{ email }}</p>
    </div>
  </div>
</template>