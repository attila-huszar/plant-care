<script setup lang="ts">
  import { computed } from 'vue'
  import {
    Popover,
    PopoverButton,
    PopoverPanel,
    TransitionChild,
    TransitionRoot,
  } from '@headlessui/vue'
  import type { CustomEvent, Event, Plant } from '@plant-care/shared'
  import {
    buildCustomEventsMap,
    formatMediumDate as formatCalendarDate,
    formatRelativeDay,
    getEventIcon,
    getEventLabel,
  } from '@/features/diary/utils'
  import { PlantIcon, PlusIcon, TrashIcon } from '@/assets/svg'

  const props = defineProps<{
    plants: Plant[]
    events: Event[]
    customEvents: CustomEvent[]
  }>()

  const emit = defineEmits<{
    'add-plant': []
    'edit-plant': [payload: { plantId: number }]
    'remove-plant': [payload: { plantId: number }]
  }>()

  const customActionNameById = computed(() => {
    return buildCustomEventsMap(props.customEvents)
  })

  const lastEventByPlantId = computed(() => {
    const map = new Map<number, { iso: string; ms: number; actionId: string }>()

    for (const event of props.events) {
      const ms = new Date(event.date).getTime()
      if (!Number.isFinite(ms)) continue
      const current = map.get(event.plantId)
      if (!current || ms > current.ms) {
        map.set(event.plantId, {
          iso: event.date,
          ms,
          actionId: event.actionId,
        })
      }
    }

    return map
  })

  const plantCards = computed(() => {
    const lastByPlantId = lastEventByPlantId.value
    return props.plants.map((plant) => ({
      plant,
      lastEvent: lastByPlantId.get(plant.id) ?? null,
    }))
  })
</script>

<template>
  <section class="flex flex-col gap-6">
    <div class="flex items-center gap-4">
      <h2 class="text-plant-900 dark:text-plant-50 text-2xl font-bold">
        My Plants
      </h2>
      <button
        @click="emit('add-plant')"
        class="ui-btn-elevated-sm flex items-center gap-2"
      >
        <PlusIcon class="size-5" aria-hidden="true" />
        Add Plant
      </button>
    </div>

    <!-- Empty State -->
    <div
      v-if="plants.length === 0"
      class="ui-card border-plant-200 dark:bg-plant-900/40 bg-white/50 p-8 text-center"
    >
      <div
        class="bg-plant-100 text-plant-500 mb-4 inline-flex h-16 w-16 items-center justify-center rounded-full"
      >
        <PlantIcon class="size-8" aria-hidden="true" />
      </div>
      <h3 class="text-plant-900 dark:text-plant-50 mb-2 text-lg font-semibold">
        No plants yet
      </h3>
      <p class="text-plant-700/70 dark:text-plant-200">
        Click 'Add Plant' to start your indoor garden journey.
      </p>
    </div>

    <!-- Plant Grid -->
    <div v-else class="grid grid-cols-1 gap-4 sm:grid-cols-2">
      <div
        v-for="card in plantCards"
        :key="card.plant.id"
        role="button"
        tabindex="0"
        @click="emit('edit-plant', { plantId: card.plant.id })"
        @keydown.enter.prevent="emit('edit-plant', { plantId: card.plant.id })"
        @keydown.space.prevent="emit('edit-plant', { plantId: card.plant.id })"
        class="ui-card group hover:border-plant-400 focus-visible:ring-plant-500 dark:hover:border-plant-500 dark:focus-visible:ring-offset-plant-900 relative flex cursor-pointer flex-col items-center gap-4 p-6 text-center transition-all duration-300 hover:shadow-lg focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:outline-none"
      >
        <Popover v-slot="{ open, close }" class="absolute top-3 right-3">
          <PopoverButton as="template">
            <button
              type="button"
              class="ui-btn-icon-danger opacity-0 transition-all group-focus-within:opacity-100 group-hover:opacity-100"
              :class="open ? 'opacity-100' : ''"
              title="Remove plant"
              aria-label="Remove plant"
              @click.stop
              @keydown.enter.stop
              @keydown.space.stop
            >
              <TrashIcon class="size-4" aria-hidden="true" />
            </button>
          </PopoverButton>

          <TransitionRoot as="template" :show="open">
            <TransitionChild
              as="template"
              enter="ease-out duration-150"
              enter-from="opacity-0 scale-95"
              enter-to="opacity-100 scale-100"
              leave="ease-in duration-100"
              leave-from="opacity-100 scale-100"
              leave-to="opacity-0 scale-95"
            >
              <PopoverPanel
                class="border-soil-200 bg-paper-light text-plant-700 dark:border-plant-700 dark:bg-plant-800 dark:text-plant-200 absolute right-0 z-20 mt-2 w-72 origin-top-right rounded-2xl border p-4 text-left text-sm shadow-xl focus:outline-none"
              >
                <div @click.stop>
                  <p class="text-plant-900 dark:text-plant-50 font-semibold">
                    Remove plant?
                  </p>
                  <p class="text-soil-600 dark:text-soil-300 mt-1">
                    This will permanently remove
                    <span class="font-medium">{{ card.plant.name }}</span
                    >.
                  </p>

                  <div class="mt-4 flex items-center justify-end gap-2">
                    <button
                      type="button"
                      class="ui-btn-secondary-sm"
                      @click="close()"
                    >
                      Cancel
                    </button>
                    <button
                      type="button"
                      class="ui-btn-danger-sm"
                      @click="
                        (emit('remove-plant', { plantId: card.plant.id }),
                        close())
                      "
                    >
                      Remove
                    </button>
                  </div>
                </div>
              </PopoverPanel>
            </TransitionChild>
          </TransitionRoot>
        </Popover>

        <div
          class="from-plant-100 to-plant-50 text-plant-600 mb-2 flex h-24 w-24 items-center justify-center rounded-full bg-linear-to-br shadow-inner transition-transform duration-300 group-hover:scale-105"
        >
          <PlantIcon class="size-12" aria-hidden="true" />
        </div>
        <div>
          <h3 class="text-plant-900 dark:text-plant-50 text-lg font-bold">
            {{ card.plant.name }}
          </h3>

          <div
            v-if="card.lastEvent"
            class="mt-2 flex flex-wrap justify-center gap-2"
          >
            <span class="sr-only">Last care entry</span>
            <span
              class="text-soil-600 dark:text-soil-300 self-center text-sm font-semibold"
            >
              Done
            </span>
            <span
              class="ui-badge-success"
              :title="
                getEventLabel(card.lastEvent.actionId, customActionNameById)
              "
            >
              <span aria-hidden="true">{{
                getEventIcon(card.lastEvent.actionId)
              }}</span>
              <span class="truncate">{{
                getEventLabel(card.lastEvent.actionId, customActionNameById)
              }}</span>
            </span>
            <span
              class="text-soil-600 dark:text-soil-300 self-center text-sm font-semibold"
              :title="formatCalendarDate(card.lastEvent.iso)"
            >
              {{ formatRelativeDay(card.lastEvent.iso) }}
            </span>
          </div>

          <p v-else class="text-soil-400 dark:text-soil-500 mt-1 text-xs">
            No care entries yet
          </p>
        </div>
      </div>
    </div>
  </section>
</template>
