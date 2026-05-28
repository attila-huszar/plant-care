<script setup lang="ts">
  import { computed, nextTick, ref, watch } from 'vue'
  import { scheduleActionsMeta } from '@/constants'
  import {
    Dialog,
    DialogPanel,
    DialogTitle,
    Tab,
    TabGroup,
    TabList,
    TabPanel,
    TabPanels,
    TransitionChild,
    TransitionRoot,
  } from '@headlessui/vue'
  import { safeValidate, uuidSchema } from '@plant-care/shared'
  import type { Event, Schedule, ScheduleActionId } from '@plant-care/shared'
  import { useUserStore } from '@/features/auth/stores'
  import {
    buildCustomEventsMap,
    formatRelativeDay,
    getEventIcon,
    getEventLabel,
  } from '@/features/diary/utils'
  import { toDateInputValue, toIsoFromDateInput } from '@/utils'
  import { EditIcon } from '@/assets/svg'
  import { usePlantsStore } from '../stores'
  import SchedulesEditor from './SchedulesEditor.vue'

  const props = defineProps<{
    isOpen: boolean
    plantId: number | null
  }>()

  const emit = defineEmits<{
    close: []
  }>()

  const plantsStore = usePlantsStore()
  const userStore = useUserStore()

  const stablePlantId = ref<number | null>(null)
  const stableIsAdd = ref(false)
  const draftName = ref('')
  const isNameEditing = ref(false)
  const originalName = ref('')
  const plantNameInput = ref<HTMLInputElement | null>(null)
  const selectedTabIndex = ref(0)
  const saveError = ref<string | null>(null)

  const plant = computed(() => {
    const plantId = stablePlantId.value
    if (!plantId) return null
    return plantsStore.plants.find((p) => p.id === plantId) ?? null
  })

  const isAddMode = computed(() => stableIsAdd.value)

  const builtinActionIds = new Set<string>(scheduleActionsMeta.map((a) => a.id))

  const actionOptions = computed(() => {
    const options: { id: string; label: string }[] = []

    for (const a of scheduleActionsMeta) {
      options.push({ id: a.id, label: a.label })
    }

    for (const a of userStore.customEvents) {
      options.push({ id: a.id, label: a.name })
    }

    if (plant.value) {
      for (const schedule of plant.value.schedules) {
        const exists = options.some((o) => o.id === schedule.actionId)
        if (!exists) {
          options.push({ id: schedule.actionId, label: schedule.actionId })
        }
      }
    }

    return options
  })

  const customActionNameById = computed(() => {
    return buildCustomEventsMap(userStore.customEvents)
  })

  const sortedHistory = computed<Event[]>(() => {
    if (!plant.value) return []
    return [...plant.value.history].sort(
      (a, b) => new Date(b.date).getTime() - new Date(a.date).getTime(),
    )
  })

  const latestNotesByActionId = computed(() => {
    const map = new Map<string, string>()

    for (const event of sortedHistory.value) {
      const notes = event.notes?.trim()
      if (!notes) continue
      if (!map.has(event.actionId)) map.set(event.actionId, notes)
    }

    return map
  })

  type DraftScheduleRow = {
    id: string
    type: 'recurring' | 'date'
    actionId: ScheduleActionId
    days: string
    date: string
    notes: string
  }

  const scheduleRows = ref<DraftScheduleRow[]>([])

  const toDays = (value: string) => {
    const parsed = Number.parseInt(value, 10)
    if (!Number.isFinite(parsed) || parsed <= 0) return null
    return parsed
  }

  const initializeRows = () => {
    if (!plant.value) {
      scheduleRows.value = []
      return
    }

    scheduleRows.value = plant.value.schedules.map((schedule) => ({
      id: schedule.id,
      type: schedule.type,
      actionId: schedule.actionId,
      days: schedule.type === 'recurring' ? String(schedule.days) : '7',
      date:
        schedule.type === 'date'
          ? toDateInputValue(new Date(schedule.date))
          : '',
      notes:
        schedule.notes ??
        latestNotesByActionId.value.get(schedule.actionId) ??
        '',
    }))
  }

  watch(
    () => props.isOpen,
    (isOpen) => {
      if (!isOpen) return
      selectedTabIndex.value = 0
      stablePlantId.value = props.plantId
      stableIsAdd.value = props.plantId === null

      if (props.plantId === null) {
        draftName.value = ''
        originalName.value = ''
        isNameEditing.value = false
      } else if (plant.value) {
        originalName.value = plant.value.name
        draftName.value = plant.value.name
        isNameEditing.value = false
      }

      initializeRows()
    },
  )

  watch(
    () => props.plantId,
    (plantId) => {
      if (!props.isOpen) return
      selectedTabIndex.value = 0
      stablePlantId.value = plantId
      stableIsAdd.value = plantId === null
      isNameEditing.value = false
      initializeRows()
    },
  )

  watch(
    plant,
    (p) => {
      if (!props.isOpen) return
      if (isAddMode.value) return
      if (!p) return
      if (isNameEditing.value) return
      originalName.value = p.name
      draftName.value = p.name
    },
    { immediate: true },
  )

  const toggleNameEdit = async () => {
    if (isAddMode.value) return
    if (!plant.value) return

    if (isNameEditing.value) {
      draftName.value = originalName.value
      isNameEditing.value = false
      return
    }

    originalName.value = plant.value.name
    draftName.value = plant.value.name
    isNameEditing.value = true

    await nextTick()
    plantNameInput.value?.focus()
    plantNameInput.value?.select()
  }

  const addScheduleRow = () => {
    scheduleRows.value.push({
      id: crypto.randomUUID(),
      type: 'recurring',
      actionId: 'water',
      days: '7',
      date: '',
      notes: '',
    })
  }

  const removeScheduleRow = (id: string) => {
    scheduleRows.value = scheduleRows.value.filter((r) => r.id !== id)
  }

  const ensureDateDefault = (row: DraftScheduleRow) => {
    if (row.type !== 'date') return
    if (row.date) return
    row.date = toDateInputValue(new Date())
  }

  const setRowType = (
    row: DraftScheduleRow,
    type: DraftScheduleRow['type'],
  ) => {
    row.type = type
    ensureDateDefault(row)
  }

  const save = async () => {
    saveError.value = null

    const trimmedDraftName = draftName.value.trim()
    if (isAddMode.value && !trimmedDraftName) {
      saveError.value = 'Plant name is required.'
      return
    }

    scheduleRows.value = scheduleRows.value.map((row) => ({
      ...row,
      actionId: row.actionId.trim(),
    }))

    const customActionIds = new Set(userStore.customEvents.map((t) => t.id))
    const idByLabelLower = new Map<string, string>()
    for (const opt of actionOptions.value) {
      idByLabelLower.set(opt.label.toLowerCase(), opt.id)
    }

    const resolvedActionIdByInput = new Map<string, string>()

    const resolvedRows: DraftScheduleRow[] = []
    for (const row of scheduleRows.value) {
      if (!row.actionId) {
        resolvedRows.push(row)
        continue
      }

      const input = row.actionId
      const inputKey = input.toLowerCase()
      const cached = resolvedActionIdByInput.get(inputKey)
      if (cached) {
        resolvedRows.push({ ...row, actionId: cached })
        continue
      }

      const normalized = idByLabelLower.get(input.toLowerCase()) ?? input

      if (builtinActionIds.has(normalized) || customActionIds.has(normalized)) {
        resolvedActionIdByInput.set(inputKey, normalized)
        resolvedRows.push({ ...row, actionId: normalized })
        continue
      }

      if (safeValidate(uuidSchema, normalized)) {
        saveError.value =
          'One reminder uses a custom care action that no longer exists. Please pick an existing one or create a new one.'
        return
      }

      if (normalized.length > 60) {
        saveError.value = 'Care action names must be 60 characters or less.'
        return
      }

      const created = await userStore.createCustomEvent(normalized)
      if (!created.ok) {
        saveError.value = created.error
        return
      }

      resolvedActionIdByInput.set(inputKey, created.data.id)
      resolvedRows.push({ ...row, actionId: created.data.id })
    }

    scheduleRows.value = resolvedRows

    const lastCadenceIndexByActionId = new Map<string, number>()
    for (let i = 0; i < scheduleRows.value.length; i += 1) {
      const row = scheduleRows.value[i]
      if (row.type !== 'recurring') continue
      if (!row.actionId) continue
      lastCadenceIndexByActionId.set(row.actionId, i)
    }

    const schedules: Schedule[] = []

    for (let i = 0; i < scheduleRows.value.length; i += 1) {
      const row = scheduleRows.value[i]
      if (!row.actionId) continue
      const notes = row.notes.trim()

      if (row.type === 'recurring') {
        const lastIndex = lastCadenceIndexByActionId.get(row.actionId)
        if (lastIndex !== i) continue

        const days = toDays(row.days)
        if (!days) continue

        schedules.push({
          type: 'recurring',
          id: row.id,
          actionId: row.actionId,
          days,
          notes,
        })
        continue
      }

      const iso = toIsoFromDateInput(row.date)
      if (!iso) continue

      schedules.push({
        type: 'date',
        id: row.id,
        actionId: row.actionId,
        date: iso,
        notes,
      })
    }

    if (isAddMode.value) {
      const result = await plantsStore.addPlant({
        name: trimmedDraftName,
        schedules,
      })
      if (result) emit('close')
      return
    }

    if (!plant.value) return

    const nextName = draftName.value.trim()
    const result = await plantsStore.updatePlant(plant.value.id, {
      ...(nextName && nextName !== plant.value.name ? { name: nextName } : {}),
      schedules,
    })
    if (result) emit('close')
  }

  const handleClose = () => {
    emit('close')
  }
</script>

<template>
  <TransitionRoot as="template" :show="isOpen">
    <Dialog as="div" class="relative z-50" @close="handleClose">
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
          class="bg-plant-900/40 fixed inset-0 backdrop-blur-sm"
          aria-hidden="true"
        />
      </TransitionChild>

      <div class="fixed inset-0 overflow-y-auto">
        <div class="flex min-h-full items-center justify-center p-4 sm:p-6">
          <TransitionChild
            as="template"
            enter="ease-out duration-200"
            enter-from="opacity-0 scale-85"
            enter-to="opacity-100 scale-100"
            leave="ease-in duration-150"
            leave-from="opacity-100"
            leave-to="opacity-0"
          >
            <DialogPanel class="ui-modal-panel max-w-3xl">
              <div class="p-4 sm:p-8">
                <div class="ui-modal-header items-center">
                  <div>
                    <DialogTitle class="ui-modal-title-lg">
                      <div class="flex items-center gap-3">
                        <template v-if="isAddMode">Add Plant</template>
                        <template v-else-if="plant">
                          <template v-if="isNameEditing">
                            <input
                              ref="plantNameInput"
                              v-model="draftName"
                              type="text"
                              maxlength="60"
                              class="ui-input-compact w-64 max-w-[70vw] text-base font-semibold"
                            />
                          </template>
                          <template v-else>
                            <span class="truncate">{{ plant.name }}</span>
                          </template>

                          <button
                            type="button"
                            class="ui-btn-icon"
                            @click="toggleNameEdit"
                            :title="
                              isNameEditing
                                ? 'Cancel name edit'
                                : 'Edit plant name'
                            "
                            :aria-label="
                              isNameEditing
                                ? 'Cancel name edit'
                                : 'Edit plant name'
                            "
                          >
                            <span
                              v-if="isNameEditing"
                              class="text-sm"
                              aria-hidden="true"
                            >
                              ✕
                            </span>
                            <EditIcon
                              v-else
                              class="size-4"
                              aria-hidden="true"
                            />
                          </button>
                        </template>
                        <template v-else>Edit Plant</template>
                      </div>
                    </DialogTitle>
                    <p v-if="isAddMode" class="ui-modal-subtitle">
                      Set up your plant and add care reminders if you want.
                    </p>
                  </div>
                  <button
                    type="button"
                    @click="handleClose"
                    class="ui-modal-close"
                    aria-label="Close modal"
                    title="Close"
                  >
                    ✕
                  </button>
                </div>

                <div
                  v-if="!isAddMode && !plant"
                  class="border-soil-200 dark:border-plant-700 rounded-2xl border p-4"
                >
                  <p class="text-soil-600 dark:text-soil-300 text-sm">
                    No plant selected.
                  </p>
                </div>

                <form
                  v-else-if="isAddMode"
                  @submit.prevent="save"
                  class="space-y-5"
                >
                  <div v-if="saveError" class="ui-alert-danger-soft">
                    {{ saveError }}
                  </div>

                  <div class="space-y-4">
                    <div>
                      <label
                        for="plantName"
                        class="text-plant-700 dark:text-plant-200 mb-1.5 block text-sm font-medium"
                        >Plant name
                        <span class="text-danger-500">*</span></label
                      >
                      <input
                        id="plantName"
                        v-model="draftName"
                        type="text"
                        required
                        placeholder="e.g. Barnaby"
                        class="ui-input-soft"
                      />
                    </div>
                  </div>

                  <SchedulesEditor
                    :schedule-rows="scheduleRows"
                    :action-options="actionOptions"
                    :add-schedule-row="addScheduleRow"
                    :remove-schedule-row="removeScheduleRow"
                    :set-row-type="setRowType"
                  />

                  <div class="flex flex-col gap-3 pt-2 sm:flex-row">
                    <button
                      type="button"
                      @click="handleClose"
                      class="ui-btn-secondary flex-1"
                    >
                      Cancel
                    </button>
                    <button type="submit" class="ui-btn-primary flex-1">
                      {{ isAddMode ? 'Add Plant' : 'Save' }}
                    </button>
                  </div>
                </form>

                <TabGroup
                  v-else
                  :selected-index="selectedTabIndex"
                  @change="selectedTabIndex = $event"
                  as="div"
                  class="space-y-5"
                >
                  <TabList
                    class="border-soil-200 dark:border-plant-700 flex items-center gap-6 border-b"
                  >
                    <Tab v-slot="{ selected }" as="template">
                      <button
                        type="button"
                        class="focus-visible:ring-plant-500 -mb-px border-b-2 px-1 py-2 text-sm font-semibold transition-colors focus:outline-none focus-visible:ring-2"
                        :class="
                          selected
                            ? 'border-plant-600 text-plant-700 dark:text-plant-300'
                            : 'text-soil-600 hover:text-soil-900 dark:text-soil-300 dark:hover:text-plant-50 border-transparent'
                        "
                      >
                        Care plan
                      </button>
                    </Tab>

                    <Tab v-slot="{ selected }" as="template">
                      <button
                        type="button"
                        class="focus-visible:ring-plant-500 -mb-px border-b-2 px-1 py-2 text-sm font-semibold transition-colors focus:outline-none focus-visible:ring-2"
                        :class="
                          selected
                            ? 'border-plant-600 text-plant-700 dark:text-plant-300'
                            : 'text-soil-600 hover:text-soil-900 dark:text-soil-300 dark:hover:text-plant-50 border-transparent'
                        "
                      >
                        History
                      </button>
                    </Tab>
                  </TabList>

                  <TabPanels>
                    <TabPanel class="focus:outline-none">
                      <form @submit.prevent="save" class="space-y-5">
                        <SchedulesEditor
                          :schedule-rows="scheduleRows"
                          :action-options="actionOptions"
                          :add-schedule-row="addScheduleRow"
                          :remove-schedule-row="removeScheduleRow"
                          :set-row-type="setRowType"
                        />

                        <div v-if="saveError" class="ui-alert-danger-soft">
                          {{ saveError }}
                        </div>

                        <div class="flex flex-col gap-3 pt-2 sm:flex-row">
                          <button
                            type="button"
                            @click="handleClose"
                            class="ui-btn-secondary flex-1"
                          >
                            Cancel
                          </button>
                          <button type="submit" class="ui-btn-primary flex-1">
                            Save
                          </button>
                        </div>
                      </form>
                    </TabPanel>

                    <TabPanel class="focus:outline-none">
                      <div class="space-y-4">
                        <div
                          v-if="sortedHistory.length === 0"
                          class="ui-card-muted bg-paper text-soil-600 dark:bg-plant-900/30 dark:text-soil-300 p-4 text-sm"
                        >
                          No care entries yet.
                        </div>

                        <div
                          v-else
                          class="max-h-[55vh] space-y-3 overflow-y-auto pr-1"
                        >
                          <div
                            v-for="event in sortedHistory"
                            :key="event.id"
                            class="ui-card dark:bg-plant-900/30 flex items-start gap-4 p-4"
                          >
                            <div
                              class="border-soil-200 bg-soil-100 dark:border-plant-700 dark:bg-plant-700/30 flex h-10 w-10 shrink-0 items-center justify-center rounded-full border text-xl shadow-sm"
                            >
                              {{ getEventIcon(event.actionId) }}
                            </div>

                            <div class="min-w-0 flex-1">
                              <div
                                class="flex items-start justify-between gap-3"
                              >
                                <p
                                  class="text-plant-900 dark:text-plant-50 text-sm font-semibold"
                                >
                                  {{
                                    getEventLabel(
                                      event.actionId,
                                      customActionNameById,
                                    )
                                  }}
                                </p>
                                <p
                                  class="text-soil-500 dark:text-soil-500 shrink-0 text-xs"
                                >
                                  {{ formatRelativeDay(event.date) }}
                                </p>
                              </div>

                              <p
                                v-if="event.notes"
                                class="text-soil-600 dark:text-soil-300 mt-1 text-sm"
                              >
                                {{ event.notes }}
                              </p>
                            </div>
                          </div>
                        </div>

                        <div class="flex pt-2">
                          <button
                            type="button"
                            @click="handleClose"
                            class="ui-btn-secondary ml-auto"
                          >
                            Close
                          </button>
                        </div>
                      </div>
                    </TabPanel>
                  </TabPanels>
                </TabGroup>
              </div>
            </DialogPanel>
          </TransitionChild>
        </div>
      </div>
    </Dialog>
  </TransitionRoot>
</template>
