<script setup>
import Span from '@/components/Elements/Span/span.vue'
import Heading from '@/components/Elements/Heading/Heading.vue'
import Button from '@/components/Elements/Button/Button.vue'
import Paragraph from '@/components/Elements/Paragraf/Paragrafh.vue'
</script>

<template>
    <section class="bg-[#f5f7f3] py-16">
      <div class="max-w-5xl mx-auto text-center px-6">
        <!-- Tagline -->
        <Span styling="px-4 py-1 text-sm font-medium border rounded-full border-gray-300 bg-white" Teks="CREATE FOR PAST"/>
  
        <!-- Heading -->
        <h1 class="mt-6 text-4xl md:text-5xl font-bold text-gray-900 leading-tight">
          One tool to <span class="bg-yellow-200 px-1">manage</span> <br />
          contracts and your team
        </h1>
  
        <!-- Subheading -->
        <Paragraph teks="Clause helps legal teams work faster, smarter and more efficiently,
          delivering the visibility and data-driven insights to mitigate risk
          and ensure compliance." Styling="mt-4 text-gray-600 max-w-2xl mx-auto"/>
  
        <!-- Buttons -->
        <div class="mt-8 flex flex-col sm:flex-row justify-center gap-4">
          <Button Teks="Start For Free" styling="px-6 py-3 bg-green-900 text-white font-medium rounded-lg hover:bg-green-800"/>
        <Button Teks="Get a Demo" styling="px-6 py-3 bg-white border border-gray-300 text-gray-700 font-medium rounded-lg hover:bg-gray-100"/>
        </div>
  
        <!-- Partner Logos -->
        <div class="mt-12">
          <Paragraph teks="CMore than 100+ companies partner" Styling="text-gray-700 mb-6 font-medium"/>
          <!-- <div class="flex flex-wrap justify-center gap-8 grayscale opacity-80">
            <img src="/hubspot.svg" alt="HubSpot" class="h-6" />
            <img src="/dropbox.svg" alt="Dropbox" class="h-6" />
            <img src="/square.svg" alt="Square" class="h-6" />
            <img src="/intercom.svg" alt="Intercom" class="h-6" />
            <img src="/grammarly.svg" alt="Grammarly" class="h-6" />
          </div> -->
        </div>
      </div>
    </section>
  </template>
  