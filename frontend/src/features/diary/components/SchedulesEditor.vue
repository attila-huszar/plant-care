<script setup lang="ts">
  import {
    Listbox,
    ListboxButton,
    ListboxOption,
    ListboxOptions,
  } from '@headlessui/vue'
  import type { ScheduleActionId } from '@plant-care/shared'
  import { ChevronIcon, TrashIcon } from '@/assets/svg'
  import ScheduleActionListbox from './ScheduleActionListbox.vue'

  type DraftScheduleRow = {
    id: string
    type: 'recurring' | 'date'
    actionId: ScheduleActionId
    days: string
    date: string
    notes: string
  }

  type SchedulesEditorProps = {
    scheduleRows: DraftScheduleRow[]
    actionOptions: { id: ScheduleActionId; label: string }[]
    addScheduleRow: () => void
    removeScheduleRow(_id: string): void
    setRowType(_row: DraftScheduleRow, _type: DraftScheduleRow['type']): void
  }

  defineProps<SchedulesEditorProps>()
</script>

<template>
  <div class="space-y-3">
    <div v-if="scheduleRows.length === 0" class="ui-card-muted p-4">
      <p class="text-soil-600 dark:text-soil-300 text-sm">
        No care reminders yet. Add one to get started.
      </p>
    </div>

    <div v-else class="space-y-3">
      <div
        v-for="row in scheduleRows"
        :key="row.id"
        class="ui-card flex flex-col gap-3 p-4"
      >
        <div
          class="grid grid-cols-[minmax(0,1fr)_auto] gap-3 sm:flex sm:items-end"
        >
          <div class="min-w-0 flex-1 shrink-0 sm:w-32 sm:flex-none">
            <label
              class="text-soil-600 dark:text-soil-300 mb-1 block text-xs font-medium"
            >
              Reminder
            </label>
            <Listbox
              v-model="row.type"
              as="div"
              class="relative"
              @update:model-value="setRowType(row, $event)"
            >
              <ListboxButton
                class="ui-input-compact flex items-center justify-between text-left"
              >
                <span class="truncate">
                  {{ row.type === 'recurring' ? 'Repeats' : 'One-time' }}
                </span>
                <ChevronIcon class="text-soil-400 size-4" aria-hidden="true" />
              </ListboxButton>

              <ListboxOptions
                class="border-soil-200 bg-paper-light dark:border-plant-700 dark:bg-paper absolute z-30 mt-1 w-full overflow-hidden rounded-xl border p-1 text-sm shadow-lg focus:outline-none"
              >
                <ListboxOption
                  value="recurring"
                  as="template"
                  v-slot="{ active, selected }"
                >
                  <li
                    class="flex cursor-pointer items-center justify-between rounded-lg px-3 py-2"
                    :class="
                      active
                        ? 'bg-plant-50 text-plant-900 dark:bg-plant-900/40 dark:text-plant-100'
                        : 'text-soil-700 dark:text-soil-200'
                    "
                  >
                    <span :class="selected ? 'font-semibold' : 'font-medium'">
                      Repeats
                    </span>
                    <span v-if="selected" class="text-plant-600"> ✓ </span>
                  </li>
                </ListboxOption>

                <ListboxOption
                  value="date"
                  as="template"
                  v-slot="{ active, selected }"
                >
                  <li
                    class="flex cursor-pointer items-center justify-between rounded-lg px-3 py-2"
                    :class="
                      active
                        ? 'bg-plant-50 text-plant-900 dark:bg-plant-900/40 dark:text-plant-100'
                        : 'text-soil-700 dark:text-soil-200'
                    "
                  >
                    <span :class="selected ? 'font-semibold' : 'font-medium'">
                      One-time
                    </span>
                    <span v-if="selected" class="text-plant-600"> ✓ </span>
                  </li>
                </ListboxOption>
              </ListboxOptions>
            </Listbox>
          </div>

          <button
            type="button"
            class="ui-btn-icon-danger size-9.5 self-end sm:order-3"
            @click="removeScheduleRow(row.id)"
            aria-label="Remove reminder"
            title="Remove"
          >
            <TrashIcon class="size-4" aria-hidden="true" />
          </button>

          <div
            class="col-span-2 flex min-w-0 flex-1 flex-col gap-3 sm:order-2 sm:col-span-1 sm:flex-row sm:items-end"
          >
            <div
              class="min-w-0"
              :class="row.type === 'date' ? 'flex-3' : 'flex-1'"
            >
              <ScheduleActionListbox
                v-model="row.actionId"
                :options="actionOptions"
                label="Care action"
              />
            </div>

            <div
              v-if="row.type === 'recurring'"
              class="w-full shrink-0 sm:w-24"
            >
              <label
                class="text-soil-600 dark:text-soil-300 mb-1 block text-xs font-medium"
              >
                Every (days)
              </label>
              <input
                v-model="row.days"
                type="number"
                min="1"
                inputmode="numeric"
                class="ui-input-compact"
              />
            </div>

            <div v-else class="min-w-0 flex-2">
              <label
                class="text-soil-600 dark:text-soil-300 mb-1 block text-xs font-medium"
              >
                Due date
              </label>
              <input v-model="row.date" type="date" class="ui-input-compact" />
            </div>
          </div>
        </div>

        <div class="min-w-0">
          <label
            class="text-soil-600 dark:text-soil-300 mb-1 block text-xs font-medium"
          >
            Notes (optional)
          </label>
          <textarea
            v-model="row.notes"
            rows="2"
            maxlength="1000"
            placeholder="Optional note for this reminder"
            class="ui-textarea"
          />
        </div>
      </div>
    </div>

    <button
      type="button"
      @click="addScheduleRow"
      class="ui-btn-elevated-sm mt-2 inline-flex w-fit items-center gap-2"
    >
      <span aria-hidden="true">+</span>
      Add care reminder
    </button>
  </div>
</template>
