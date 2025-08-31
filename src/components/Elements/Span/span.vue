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
      <span :class="styling">{{ Teks }}</span>
    </div>
</template>

