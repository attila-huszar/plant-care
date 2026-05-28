<script setup lang="ts">
  import { useDark } from '@vueuse/core'
  import { RouterView } from 'vue-router'

  useDark({
    storageKey: 'plant-care-theme-dark',
  })
</script>

<template>
  <div
    class="paper-bg text-plant-900 selection:bg-plant-500 dark:text-plant-100 flex min-h-screen flex-col selection:text-white"
  >
    <RouterView v-slot="{ Component }">
      <Transition name="fade" mode="out-in">
        <component :is="Component" />
      </Transition>
    </RouterView>
  </div>
</template>

<style scoped>
  .fade-enter-active,
  .fade-leave-active {
    transition:
      opacity 0.4s ease,
      transform 0.4s ease;
  }

  .fade-enter-from,
  .fade-leave-to {
    opacity: 0;
    transform: translateY(10px);
  }
</style>
