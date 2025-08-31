<script setup>
defineProps({
  level: {
    type: Number,
    default: 1,
  },

  text: {
    type: String,
    default: '',
  },
  Classname: {
    type: String,
    default: '',
  },
})
</script>

<template>
  <div>
    <component
      :is="`h${level}`"
      :class="[
        {
          1: 'text-5xl',
          2: 'text-4xl',
          3: 'text-3xl',
          4: 'text-2xl',
          5: 'text-lg',
          6: 'text-base',
          7: 'text-lg',
          8: 'text-base',
        }[level],
        Classname,
      ]"
      >{{ text }}</component
    >
  </div>
</template>