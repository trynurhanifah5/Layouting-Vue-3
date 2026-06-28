<template>
  <aside class="w-64 bg-white p-4 rounded-xl shadow-sm border border-gray-100 h-fit">
    <p class="text-xs font-semibold text-gray-400 uppercase tracking-wider px-3 mb-3">Menu Navigasi</p>
    <nav class="space-y-2">
      <RouterLink 
        to="/" 
        class="flex items-center gap-3 px-4 py-2.5 rounded-lg font-medium text-gray-600 hover:bg-blue-50 hover:text-blue-600 transition-all"
        active-class="bg-blue-600 text-white hover:bg-blue-600 hover:text-white"
      >
        <span>🏠</span> Home
      </RouterLink>
      
      <RouterLink 
        to="/about" 
        class="flex items-center gap-3 px-4 py-2.5 rounded-lg font-medium text-gray-600 hover:bg-blue-50 hover:text-blue-600 transition-all"
        active-class="bg-blue-600 text-white hover:bg-blue-600 hover:text-white"
      >
        <span>ℹ️</span> About
      </RouterLink>
      
      <RouterLink 
        to="/contact" 
        class="flex items-center gap-3 px-4 py-2.5 rounded-lg font-medium text-gray-600 hover:bg-blue-50 hover:text-blue-600 transition-all"
        active-class="bg-blue-600 text-white hover:bg-blue-600 hover:text-white"
      >
        <span>📞</span> Contact
      </RouterLink>
    </nav>
  </aside>
</template>

<script setup>
import { RouterLink } from 'vue-router'
</script>