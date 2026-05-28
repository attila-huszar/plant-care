<script setup lang="ts">
  import {
    Menu,
    MenuButton,
    MenuItem,
    MenuItems,
    Switch,
  } from '@headlessui/vue'
  import {
    ChevronIcon,
    LogoutIcon,
    MoonIcon,
    PlantIcon,
    SettingsIcon,
    SunIcon,
  } from '@/assets/svg'

  defineProps<{
    userLabel: string
  }>()

  const isDark = defineModel<boolean>('isDark', { required: true })

  const emit = defineEmits<{
    settings: []
    logout: []
  }>()

  const toggleTheme = () => {
    isDark.value = !isDark.value
  }
</script>

<template>
  <header
    class="border-plant-200 dark:border-plant-800 dark:bg-plant-900/15 sticky top-0 z-30 flex h-15 items-center justify-between gap-4 border-b bg-white/85 px-6 shadow-sm backdrop-blur-lg"
  >
    <div class="flex min-w-0 flex-1 items-center gap-3">
      <span
        class="text-plant-500/60 inline-flex h-10 w-10 shrink-0 filter-[drop-shadow(0_0_0px_currentColor)] transition-[filter] duration-300 hover:filter-[drop-shadow(0_0_20px_currentColor)]"
      >
        <PlantIcon class="size-10" aria-hidden="true" />
      </span>
      <h1
        class="text-plant-900 dark:text-plant-50 line-clamp-2 min-w-0 text-xl leading-tight font-bold"
      >
        Plant Care Diary
      </h1>
    </div>

    <div class="flex shrink-0 items-center gap-3 min-[500px]:gap-4">
      <Switch
        v-model="isDark"
        class="focus:ring-plant-500 dark:focus:ring-offset-plant-900 relative hidden h-8 w-14 items-center rounded-full transition focus:ring-2 focus:ring-offset-2 focus:outline-none min-[500px]:inline-flex"
        :class="isDark ? 'bg-plant-600' : 'bg-soil-200 dark:bg-plant-700'"
      >
        <span class="sr-only">Toggle dark mode</span>
        <span
          class="inline-flex h-6 w-6 transform items-center justify-center rounded-full bg-white transition"
          :class="isDark ? 'translate-x-7' : 'translate-x-1'"
        >
          <component
            :is="isDark ? MoonIcon : SunIcon"
            class="h-4 w-4"
            aria-hidden="true"
          />
        </span>
      </Switch>

      <Menu as="div" class="relative inline-block text-left">
        <MenuButton
          class="ui-btn-secondary-sm text-plant-700 hover:text-plant-900 focus-visible:ring-plant-500 dark:text-plant-200 dark:hover:text-plant-50 dark:focus-visible:ring-offset-plant-900 inline-flex max-w-64 items-center gap-2 truncate font-semibold whitespace-nowrap shadow-sm focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:outline-none active:scale-95"
        >
          <span class="min-w-0 truncate">Hello, {{ userLabel }}</span>
          <ChevronIcon
            class="text-soil-500 size-4 shrink-0"
            aria-hidden="true"
          />
        </MenuButton>

        <Transition
          enter-active-class="transition ease-out duration-100"
          enter-from-class="transform opacity-0 scale-95"
          enter-to-class="transform opacity-100 scale-100"
          leave-active-class="transition ease-in duration-75"
          leave-from-class="transform opacity-100 scale-100"
          leave-to-class="transform opacity-0 scale-95"
        >
          <MenuItems
            class="border-paper-light/60 bg-paper-light/95 dark:border-plant-700/60 dark:bg-plant-900/95 absolute right-0 z-50 mt-1.5 w-56 origin-top-right rounded-xl border p-1 shadow-xl ring-1 ring-black/10 focus:outline-none dark:ring-white/10"
          >
            <div class="space-y-1">
              <MenuItem v-slot="{ active }">
                <button
                  type="button"
                  @click="emit('settings')"
                  class="flex w-full items-center gap-2 rounded-lg px-3 py-2 text-sm font-medium"
                  :class="
                    active
                      ? 'bg-plant-100 text-plant-900 dark:bg-plant-800 dark:text-plant-50'
                      : 'text-plant-700 dark:text-plant-200'
                  "
                >
                  <SettingsIcon class="size-4 shrink-0" aria-hidden="true" />
                  <span>Settings</span>
                </button>
              </MenuItem>

              <MenuItem v-slot="{ active }">
                <button
                  type="button"
                  @click="toggleTheme"
                  class="flex w-full items-center gap-2 rounded-lg px-3 py-2 text-sm font-medium min-[500px]:hidden"
                  :class="
                    active
                      ? 'bg-soil-100 text-soil-900 dark:bg-plant-800 dark:text-plant-50'
                      : 'text-soil-600 dark:text-plant-200'
                  "
                >
                  <component
                    :is="isDark ? SunIcon : MoonIcon"
                    class="size-4 shrink-0"
                    aria-hidden="true"
                  />
                  <span>{{ isDark ? 'Light mode' : 'Dark mode' }}</span>
                </button>
              </MenuItem>

              <div
                class="bg-soil-200/80 dark:bg-plant-700/70 mx-auto my-1 h-px w-[95%]"
              />

              <MenuItem v-slot="{ active }">
                <button
                  type="button"
                  @click="emit('logout')"
                  class="flex w-full items-center gap-2 rounded-lg px-3 py-2 text-sm font-medium"
                  :class="
                    active
                      ? 'bg-danger-50 text-danger-700 dark:bg-danger-950/30 dark:text-danger-200'
                      : 'text-soil-700 dark:text-soil-200'
                  "
                >
                  <LogoutIcon class="size-4 shrink-0" aria-hidden="true" />
                  <span>Log out</span>
                </button>
              </MenuItem>
            </div>
          </MenuItems>
        </Transition>
      </Menu>
    </div>
  </header>
</template>
