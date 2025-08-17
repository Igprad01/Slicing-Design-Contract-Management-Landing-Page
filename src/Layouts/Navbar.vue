<script setup>
    import Paragrafh from '@/components/Elements/Paragraf/Paragrafh.vue';
    import Heading from '@/components/Elements/Heading/Heading.vue';
</script>

<template>
    <header class="w-full bg-[#f5f7f3] shadow-sm">
      <div class="max-w-7xl mx-auto flex items-center justify-between px-6 py-3">
        <!-- Logo -->
        <!-- <div class="flex items-center space-x-2">
          <img src="/logo.svg" alt="Logo" class="w-7 h-7" />
          <span class="text-lg font-semibold">Clause</span>
        </div> -->
  
        <!-- Navigation -->
        <nav class="hidden md:flex items-center space-x-6">
          <a href="#" class="text-gray-700 hover:text-black">Solutions</a>
          <a href="#" class="text-gray-700 hover:text-black">Customers</a>
          <a href="#" class="text-gray-700 hover:text-black">Pricing</a>
        </nav>
  
        <!-- Buttons -->
        <div class="flex items-center space-x-3">
          <button class="px-4 py-2 border border-gray-300 rounded-lg text-gray-700 hover:bg-gray-100">
            Log In
          </button>
          <button class="px-4 py-2 bg-green-900 text-white rounded-lg hover:bg-green-800">
            Start Now
          </button>
        </div>
      </div>
    </header>
  </template>
  
