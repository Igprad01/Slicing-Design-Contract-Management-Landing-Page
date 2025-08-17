<script setup>
defineProps({
  Teks: {
    type: String,
    required: true,
  },
  styling: {
    type:String,
    required: true,
  }

})
</script>

<template>
  <div>
    <button :class="styling">
      <a :href="Link">{{ Teks }}</a>
    </button>
  </div>
</template>
