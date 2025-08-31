<script setup>
import Navlink from '@/components/Elements/Navlink/Navlink.vue';
import Button from '@/components/Elements/Button/Button.vue';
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
         <Navlink />
        <!-- Buttons -->
        <div class="flex items-center space-x-3">
          <Button Teks = 'Log in' styling="px-4 py-2 border border-gray-300 rounded-lg text-gray-700 hover:bg-gray-100"/>
          <Button Teks = 'start Now' styling="px-4 py-2 bg-green-900 text-white rounded-lg outline-none hover:bg-green-800"/>
        </div>
      </div>
      <!-- mobile -->
    </header>
  </template>
  
