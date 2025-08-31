<script setup>
defineProps({
  teks: String,
  Styling: String
})
</script>

<template>
  <div>
    <p :class="Styling">{{ teks }}</p>
  </div>
</template>