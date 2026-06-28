<template>
  <div class="min-h-screen flex flex-col bg-gray-50 text-gray-800">
    <Header />

    <div class="flex flex-1 max-w-7xl w-full mx-auto p-6 gap-6">
      
      <Sidebar />

      <main class="flex-1 bg-white p-8 rounded-xl shadow-sm border border-gray-100 min-h-[500px]">
        <slot />
      </main>

    </div>
  </div>
</template>

<script setup>
import Header from './Header.vue'
import Sidebar from './Sidebar.vue'
</script>