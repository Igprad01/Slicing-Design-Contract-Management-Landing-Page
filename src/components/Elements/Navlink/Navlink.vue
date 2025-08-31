<script setup>
const ListNav = [
  {
    name: 'Solution',
    dropdown: [
      { name: "Marketing", href: "#" },
      { name: "Analytics", href: "#" },
      { name: "Commerce", href: "#" },
    ],
  },
  {
    name: 'Customers',
    dropdown: [
      { name: "Marketing", href: "#" },
      { name: "Analytics", href: "#" },
      { name: "Commerce", href: "#" },
    ],
  },
  {name: 'pricing' , href: "#"}
]
</script>


<template>
   <nav class="hidden md:flex items-center space-x-6">
    <div v-for="item in ListNav" :key="item.name" class="relative group">
      <a href="#" class="text-gray-700 hover:text-black">
        {{ item.name }}
      </a>
      <div class="absolute hidden group-hover:block bg-white shadow-md mt-2 rounded-lg">
        <ul class="py-2">
          <li v-for="sub in item.dropdown" :key="sub.name">
            <a :href="sub.href" class="block px-4 py-2 text-gray-600 hover:bg-gray-100 hover:text-black">
              {{ sub.name }}
            </a>
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>
