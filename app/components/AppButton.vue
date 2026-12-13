<script setup>
import { computed } from 'vue'

const props = defineProps({
  label: {
    type: String,
    default: 'Click Me'
  },
  color: {
    type: String,
    default: 'rose'
  }
})

const buttonClass = computed(() => {
  const colors = {
    rose: 'bg-rose-600 hover:bg-rose-700',
    pink: 'bg-pink-600 hover:bg-pink-700',
    red: 'bg-red-600 hover:bg-red-700',
    gray: 'bg-gray-600 hover:bg-gray-700'
  }
  return colors[props.color] || colors.rose
})
</script>

<template>
  <button :class="['px-5 py-2 text-white font-semibold rounded-lg shadow transition', buttonClass]">
    {{ label }}
  </button>
</template>