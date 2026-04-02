<script setup lang="ts">
  import { computed, ref, watch } from 'vue'
  import {
    Dialog,
    DialogPanel,
    DialogTitle,
    TransitionChild,
    TransitionRoot,
  } from '@headlessui/vue'
  import type { CustomEvent, Event, Plant } from '@plant-care/shared'
  import {
    buildCustomEventsMap,
    buildUpcomingSchedules,
    formatDueLabel,
    formatRelativeDay,
    getEventIcon,
    getEventLabel,
  } from '@/features/diary/utils'
  import type { ScheduleCompletionPayload, ScheduleItem } from '@/types'
  import { CalendarIcon, CheckIcon } from '@/assets/svg'

  const props = withDefaults(
    defineProps<{
      plants: Plant[]
      events: Event[]
      customEvents?: CustomEvent[]
      showHistoryCard?: boolean
    }>(),
    {
      customEvents: () => [],
      showHistoryCard: true,
    },
  )

  const emit = defineEmits<{
    'complete-schedule': [payload: ScheduleCompletionPayload]
  }>()

  const customActionNameById = computed(() => {
    return buildCustomEventsMap(props.customEvents)
  })

  const upcomingSchedulesAll = computed(() => {
    return buildUpcomingSchedules(props.plants, props.events)
  })

  const upcomingSchedules = computed(() => {
    return upcomingSchedulesAll.value.slice(0, 6)
  })

  const getUpcomingItemClasses = (item: ScheduleItem) => {
    if (item.diffDays < 0) {
      return 'border border-soil-300/80 bg-soil-100/75 dark:border-soil-500/30 dark:bg-soil-800/30'
    }

    if (item.diffDays === 0) {
      return 'border border-plant-200/80 bg-plant-50/70 dark:border-plant-500/30 dark:bg-plant-900/30'
    }

    return 'border border-transparent'
  }

  const enrichedEvents = computed(() => {
    return [...props.events]
      .sort((a, b) => new Date(b.date).getTime() - new Date(a.date).getTime())
      .map((e) => {
        const plant = props.plants.find((p) => p.id === e.plantId)
        return { ...e, plantName: plant?.name || 'Unknown Plant' }
      })
  })

  const HISTORY_PAGE_SIZE = 6
  const historyPage = ref(1)

  const historyTotalPages = computed(() => {
    return Math.max(
      1,
      Math.ceil(enrichedEvents.value.length / HISTORY_PAGE_SIZE),
    )
  })

  const historyPageSafe = computed(() => {
    return Math.min(Math.max(1, historyPage.value), historyTotalPages.value)
  })

  const historySliceStart = computed(() => {
    return (historyPageSafe.value - 1) * HISTORY_PAGE_SIZE
  })

  const pagedHistoryEvents = computed(() => {
    return enrichedEvents.value.slice(
      historySliceStart.value,
      historySliceStart.value + HISTORY_PAGE_SIZE,
    )
  })

  const canHistoryPrev = computed(() => historyPageSafe.value > 1)
  const canHistoryNext = computed(
    () => historyPageSafe.value < historyTotalPages.value,
  )

  const historyPrev = () => {
    if (!canHistoryPrev.value) return
    historyPage.value = historyPageSafe.value - 1
  }

  const historyNext = () => {
    if (!canHistoryNext.value) return
    historyPage.value = historyPageSafe.value + 1
  }

  watch(
    () => enrichedEvents.value.length,
    () => {
      if (historyPage.value > historyTotalPages.value) {
        historyPage.value = historyTotalPages.value
      }
    },
  )

  const completingKeys = ref<Set<string>>(new Set())
  const isCompleteDialogOpen = ref(false)
  const pendingCompleteItem = ref<ScheduleItem | null>(null)
  const pendingNotes = ref('')

  const isCompleting = (key: string) => {
    return completingKeys.value.has(key)
  }

  const markCompleting = (key: string) => {
    const next = new Set(completingKeys.value)
    next.add(key)
    completingKeys.value = next
  }

  const unmarkCompleting = (key: string) => {
    const next = new Set(completingKeys.value)
    next.delete(key)
    completingKeys.value = next
  }

  const canCompleteItem = (item: ScheduleItem) => {
    return item.diffDays <= 0
  }

  const closeCompleteDialog = () => {
    isCompleteDialogOpen.value = false
    pendingCompleteItem.value = null
    pendingNotes.value = ''
  }

  const openCompleteDialog = (item: ScheduleItem) => {
    pendingCompleteItem.value = item
    pendingNotes.value = item.notes?.trim() ?? ''
    isCompleteDialogOpen.value = true
  }

  const emitScheduleCompletion = (item: ScheduleItem, notes?: string) => {
    emit('complete-schedule', {
      plantId: item.plantId,
      actionId: item.actionId,
      type: item.type,
      scheduleId: item.scheduleId,
      ...(notes ? { notes } : {}),
    })
  }

  const clearCompletingLater = (key: string) => {
    window.setTimeout(() => {
      unmarkCompleting(key)
    }, 700)
  }

  const confirmComplete = () => {
    const item = pendingCompleteItem.value
    if (!item) return
    if (!canCompleteItem(item)) return
    if (isCompleting(item.key)) return

    const notes = pendingNotes.value.trim()
    markCompleting(item.key)

    emitScheduleCompletion(item, notes || undefined)

    closeCompleteDialog()

    clearCompletingLater(item.key)
  }

  const completeItemQuick = (item: ScheduleItem) => {
    if (!canCompleteItem(item)) return
    if (isCompleting(item.key)) return

    const notes = item.notes?.trim()
    markCompleting(item.key)

    emitScheduleCompletion(item, notes || undefined)

    clearCompletingLater(item.key)
  }
</script>

<template>
  <section class="flex h-full flex-col gap-6">
    <TransitionRoot as="template" :show="isCompleteDialogOpen">
      <Dialog as="div" class="relative z-50" @close="closeCompleteDialog">
        <TransitionChild
          as="template"
          enter="ease-out duration-200"
          enter-from="opacity-0"
          enter-to="opacity-100"
          leave="ease-in duration-150"
          leave-from="opacity-100"
          leave-to="opacity-0"
        >
          <div
            class="bg-plant-950/35 fixed inset-0 backdrop-blur-sm"
            aria-hidden="true"
          />
        </TransitionChild>

        <div class="fixed inset-0 overflow-y-auto">
          <div class="flex min-h-full items-center justify-center p-4 sm:p-6">
            <TransitionChild
              as="template"
              enter="ease-out duration-200"
              enter-from="opacity-0 scale-90"
              enter-to="opacity-100 scale-100"
              leave="ease-in duration-150"
              leave-from="opacity-100 scale-100"
              leave-to="opacity-0 scale-90"
            >
              <DialogPanel class="ui-modal-panel max-w-lg overflow-hidden">
                <div class="p-5 sm:p-6">
                  <DialogTitle class="ui-modal-title">
                    Record Care
                  </DialogTitle>

                  <p class="ui-modal-subtitle">
                    Add an optional note about what you did.
                  </p>

                  <div class="mt-4">
                    <label
                      class="text-soil-700 dark:text-soil-200 mb-1.5 block text-sm font-medium"
                    >
                      Notes (optional)
                    </label>
                    <textarea
                      v-model="pendingNotes"
                      rows="3"
                      maxlength="1000"
                      placeholder="e.g. watered thoroughly until runoff"
                      class="ui-input-soft"
                    />
                  </div>

                  <div class="mt-5 flex flex-col gap-3 sm:flex-row">
                    <button
                      type="button"
                      class="ui-btn-secondary flex-1"
                      @click="closeCompleteDialog"
                    >
                      Cancel
                    </button>
                    <button
                      type="button"
                      class="ui-btn-primary flex-1"
                      @click="confirmComplete"
                    >
                      Record Care
                    </button>
                  </div>
                </div>
              </DialogPanel>
            </TransitionChild>
          </div>
        </div>
      </Dialog>
    </TransitionRoot>

    <div class="flex items-center justify-between">
      <h2 class="text-plant-900 dark:text-plant-50 text-2xl font-bold">
        Activity
      </h2>
    </div>

    <div
      class="grid min-h-0 gap-4"
      :class="
        props.showHistoryCard
          ? 'flex-1 grid-rows-[auto_minmax(0,1fr)]'
          : 'grid-rows-[auto]'
      "
    >
      <div class="ui-card flex min-h-0 flex-col overflow-hidden">
        <div class="border-soil-200 dark:border-plant-700 border-b px-4 py-3">
          <h3 class="text-soil-700 dark:text-soil-200 text-sm font-semibold">
            Coming Up
          </h3>
        </div>

        <div v-if="upcomingSchedulesAll.length === 0" class="px-4 py-4">
          <p class="text-soil-500 dark:text-soil-400 text-sm">
            No care reminders yet. Add one when creating or editing a plant.
          </p>
        </div>

        <div v-else class="min-h-0 flex-1 overflow-y-auto px-2 pt-2 pb-2">
          <div class="space-y-2">
            <div
              v-for="item in upcomingSchedules"
              :key="item.key"
              class="flex items-start gap-3 rounded-xl px-3 py-3"
              :class="getUpcomingItemClasses(item)"
            >
              <div class="flex min-w-0 flex-1 items-start gap-3 text-left">
                <div
                  class="border-soil-200 bg-paper-light dark:border-plant-700 dark:bg-plant-900/40 flex h-9 w-9 shrink-0 items-center justify-center rounded-full border text-lg shadow-sm"
                >
                  {{ getEventIcon(item.actionId) }}
                </div>
                <div class="min-w-0 flex-1">
                  <p
                    class="text-plant-900 dark:text-plant-50 text-sm font-medium"
                  >
                    <span>{{
                      getEventLabel(item.actionId, customActionNameById)
                    }}</span>
                    for
                    <span
                      class="text-plant-700 dark:text-plant-300 font-bold"
                      >{{ item.plantName }}</span
                    >
                  </p>
                  <p
                    class="mt-0.5 text-xs"
                    :class="
                      item.diffDays < 0
                        ? 'text-soil-700 dark:text-soil-200'
                        : item.diffDays <= 2
                          ? 'text-soil-600 dark:text-soil-200'
                          : 'text-soil-500 dark:text-soil-400'
                    "
                  >
                    {{ formatDueLabel(item.diffDays) }} •
                    <span v-if="item.type === 'recurring'">
                      every {{ item.days }} days
                    </span>
                    <span v-else>one-time</span>
                  </p>
                  <div v-if="item.notes" class="mt-1">
                    <p
                      class="border-soil-200 bg-paper-light text-soil-700 dark:border-plant-700 dark:bg-plant-900/40 dark:text-soil-200 inline-flex max-w-full items-start gap-1 rounded-lg border px-2 py-1 text-xs shadow-sm"
                      :title="item.notes"
                    >
                      <span class="min-w-0 wrap-break-word">{{
                        item.notes
                      }}</span>
                    </p>
                  </div>
                </div>
              </div>

              <button
                v-if="canCompleteItem(item)"
                type="button"
                class="ui-btn-icon ml-2"
                @click.stop="openCompleteDialog(item)"
                :disabled="isCompleting(item.key)"
                aria-label="Add note"
                title="Add note"
              >
                <span aria-hidden="true">⋯</span>
              </button>

              <button
                v-if="canCompleteItem(item)"
                type="button"
                class="ui-btn-icon flex border shadow-sm transition-all"
                :class="
                  isCompleting(item.key)
                    ? 'border-plant-600 bg-plant-600 shadow-plant-500/20 text-white'
                    : 'border-plant-300 bg-paper-light text-plant-600 hover:bg-plant-50 dark:border-plant-500/60 dark:bg-plant-950 dark:text-plant-300 dark:hover:bg-plant-900'
                "
                @click.stop="completeItemQuick(item)"
                :disabled="isCompleting(item.key)"
                aria-label="Mark as done"
                title="Mark as done"
              >
                <CheckIcon class="size-5" aria-hidden="true" />
              </button>
            </div>
          </div>
        </div>
      </div>

      <div
        v-if="props.showHistoryCard"
        class="ui-card flex min-h-0 flex-col overflow-hidden"
      >
        <div class="border-soil-200 dark:border-plant-700 border-b px-4 py-3">
          <div class="flex items-center justify-between gap-3">
            <h3 class="text-soil-700 dark:text-soil-200 text-sm font-semibold">
              History
            </h3>

            <div
              v-if="enrichedEvents.length > HISTORY_PAGE_SIZE"
              class="flex items-center gap-2"
            >
              <span class="text-soil-500 dark:text-soil-400 text-xs">
                {{ historyPageSafe }} / {{ historyTotalPages }}
              </span>
              <button
                type="button"
                class="ui-btn-icon"
                :disabled="!canHistoryPrev"
                @click="historyPrev"
                aria-label="Previous history page"
                title="Previous"
              >
                <span aria-hidden="true">←</span>
              </button>
              <button
                type="button"
                class="ui-btn-icon"
                :disabled="!canHistoryNext"
                @click="historyNext"
                aria-label="Next history page"
                title="Next"
              >
                <span aria-hidden="true">→</span>
              </button>
            </div>
          </div>
        </div>

        <div
          v-if="enrichedEvents.length === 0"
          class="flex min-h-60 flex-1 flex-col items-center justify-center gap-4 px-4 pb-6 text-center opacity-60"
        >
          <CalendarIcon class="text-soil-400 size-12" aria-hidden="true" />
          <p class="text-sm">No care entries yet.</p>
        </div>

        <div v-else class="min-h-0 flex-1 overflow-y-auto px-2 pt-2 pb-2">
          <div class="space-y-1">
            <div
              v-for="event in pagedHistoryEvents"
              :key="event.id"
              class="flex items-start gap-3 rounded-xl px-3 py-3"
            >
              <div
                class="border-soil-200 bg-paper-light dark:border-plant-700 dark:bg-plant-900/40 flex h-9 w-9 shrink-0 items-center justify-center rounded-full border text-lg shadow-sm"
              >
                {{ getEventIcon(event.actionId) }}
              </div>
              <div class="min-w-0 flex-1">
                <p
                  class="text-plant-900 dark:text-plant-50 text-sm font-medium"
                >
                  <span>{{
                    getEventLabel(event.actionId, customActionNameById)
                  }}</span>
                  for
                  <span class="text-plant-700 dark:text-plant-300 font-bold">{{
                    event.plantName
                  }}</span>
                </p>
                <p class="text-soil-500 dark:text-soil-400 mt-0.5 text-xs">
                  {{ formatRelativeDay(event.date) }}
                </p>
                <div v-if="event.notes" class="mt-1">
                  <p
                    class="border-soil-200 bg-paper-light text-soil-700 dark:border-plant-700 dark:bg-plant-900/40 dark:text-soil-200 inline-flex max-w-full items-start gap-1 rounded-lg border px-2 py-1 text-xs shadow-sm"
                    :title="event.notes"
                  >
                    <span class="min-w-0 wrap-break-word">{{
                      event.notes
                    }}</span>
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
