<script setup>
import Span from '@/components/Elements/Span/span.vue'
import Heading from '@/components/Elements/Heading/Heading.vue'
import Button from '@/components/Elements/Button/Button.vue'
import Paragraph from '@/components/Elements/Paragraf/Paragrafh.vue'

</script>
<template>
    <section class="bg-white py-20">
      <div class="max-w-6xl mx-auto px-6 text-center">
        <!-- Section Header -->
        <Span Teks ="FEATURES" styling="px-4 py-1 text-sm font-medium border rounded-full border-gray-300 bg-[#f5f7f3]" />
        <h2 class="mt-6 text-3xl md:text-4xl font-bold text-gray-900">
          Latest advanced technologies to <br /> ensure everything you needs
        </h2>
        <Paragraph teks="Maximize your team's productivity and security with our affordable, 
          user-friendly contract management system." Styling="mt-4 text-gray-600 max-w-2xl mx-auto"/>
  
        <!-- Feature Grid -->
        <div class="mt-12 grid grid-cols-1 md:grid-cols-2 gap-6">
          <!-- Dynamic Dashboard -->  
          <div class="bg-[#f5f7f3] p-8 rounded-xl flex flex-col md:flex-row items-center md:items-start gap-6">
            <div class="flex-1 text-left">
              <h3 class="text-xl font-semibold text-gray-900">Dynamic dashboard</h3>
              <p class="mt-2 text-gray-600">
                Clause helps legal teams work faster, smarter and more efficiently, delivering the visibility 
                and data-driven insights to mitigate risk and ensure compliance.
              </p>
              <button class="mt-4 px-5 py-2 bg-green-900 text-white rounded-lg hover:bg-green-800">
                Explore all
              </button>
            </div>
            <div class="flex-1">
              <!-- <img src="/dashboard-chart.png" alt="Dashboard chart" class="rounded-lg shadow" /> -->
            </div>
          </div>
  
          <!-- Smart Notifications -->
          <div class="bg-[#f5f7f3] p-8 rounded-xl text-left">
            <h3 class="text-xl font-semibold text-gray-900">Smart notifications</h3>
            <p class="mt-2 text-gray-600">
              Easily accessible from the notifications center, calendar or email with the relevant activities.
            </p>
            <div class="mt-4 bg-white p-4 rounded-lg border">
              <p class="text-sm font-medium text-gray-800">Email notification</p>
              <ul class="mt-2 space-y-2 text-sm text-gray-600">
                <li class="flex justify-between">New messages, comments or replies <span>✅</span></li>
                <li class="flex justify-between">Social emails <span>✅</span></li>
                <li class="flex justify-between">Announcement and Update <span>✅</span></li>
                <li class="flex justify-between">Reminders <span>❌</span></li>
              </ul>
            </div>
          </div>
  
          <!-- Task Management -->
          <div class="bg-[#f5f7f3] p-8 rounded-xl text-left">
            <h3 class="text-xl font-semibold text-gray-900">Task management</h3>
            <p class="mt-2 text-gray-600">
              Discuss contract queries, manage tasks, secure approvals, track progress in the workspace.
            </p>
            <div class="mt-4 bg-white p-4 rounded-lg border space-y-4">
              <div class="flex items-start gap-3">
                <!-- <img src="/avatar1.png" alt="User" class="w-8 h-8 rounded-full" /> -->
                <p class="text-sm text-gray-700">
                  <span class="font-medium">Bill Sanders</span> <br />
                  Hello @Regip Dillar, Could you sign the contract before March 12th?
                </p>
              </div>
              <div class="flex items-start gap-3">
                <!-- <img src="/avatar2.png" alt="User" class="w-8 h-8 rounded-full" /> -->
                <p class="text-sm text-gray-700">
                  <span class="font-medium">Jane Cooper</span> <br />
                  Uploaded new contract
                </p>
              </div>
            </div>
          </div>
          <div class="bg-[#f5f7f3] p-8 rounded-xl text-left">
            <h3 class="text-xl font-semibold text-gray-900">Task management</h3>
            <p class="mt-2 text-gray-600">
              Discuss contract queries, manage tasks, secure approvals, track progress in the workspace.
            </p>
            <div class="mt-4 bg-white p-4 rounded-lg border space-y-4">
              <div class="flex items-start gap-3">
                <!-- <img src="/avatar1.png" alt="User" class="w-8 h-8 rounded-full" /> -->
                <p class="text-sm text-gray-700">
                  <span class="font-medium">Bill Sanders</span> <br />
                  Hello @Regip Dillar, Could you sign the contract before March 12th?
                </p>
              </div>
              <div class="flex items-start gap-3">
                <!-- <img src="/avatar2.png" alt="User" class="w-8 h-8 rounded-full" /> -->
                <p class="text-sm text-gray-700">
                  <span class="font-medium">Jane Cooper</span> <br />
                  Uploaded new contract
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </template>
  
