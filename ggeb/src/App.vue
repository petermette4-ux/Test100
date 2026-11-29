<script setup lang="ts">
import { ref } from 'vue'

const sidebarOpen = ref(true)
</script>

<template>
  <div class="app-shell" :class="{ 'sidebar-open': sidebarOpen, 'sidebar-closed': !sidebarOpen }">
    <button
      v-if="sidebarOpen"
      class="sidebar-backdrop"
      type="button"
      aria-label="Menü schließen"
      @click="sidebarOpen = false"
    />
    <aside id="sidebar" class="sidebar" aria-label="Seitenleiste"></aside>
    <main class="content-area">
      <button
        class="menu-toggle"
        type="button"
        :aria-expanded="sidebarOpen"
        aria-controls="sidebar"
        :aria-label="sidebarOpen ? 'Menü schließen' : 'Menü öffnen'"
        @click="sidebarOpen = !sidebarOpen"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>
    </main>
  </div>
</template>
