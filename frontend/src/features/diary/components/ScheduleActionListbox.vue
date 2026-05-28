<script setup lang="ts">
  import { computed, ref } from 'vue'
  import {
    Combobox,
    ComboboxButton,
    ComboboxInput,
    ComboboxLabel,
    ComboboxOption,
    ComboboxOptions,
  } from '@headlessui/vue'
  import type { ScheduleActionId } from '@plant-care/shared'
  import { ChevronIcon } from '@/assets/svg'

  type ActionOption = {
    id: ScheduleActionId
    label: string
  }

  const props = defineProps<{
    modelValue: ScheduleActionId
    options: ActionOption[]
    label?: string
  }>()

  const emit = defineEmits<{
    'update:modelValue': [ScheduleActionId]
  }>()

  const query = ref('')

  const selected = computed<ActionOption | null>(
    () => props.options.find((o) => o.id === props.modelValue) ?? null,
  )

  const filtered = computed<ActionOption[]>(() => {
    const q = query.value.trim().toLowerCase()
    return q
      ? props.options.filter((o) => o.label.toLowerCase().includes(q))
      : props.options
  })

  const update = (opt: ActionOption | null) => {
    if (!opt) return
    emit('update:modelValue', opt.id)
    query.value = ''
  }

  const onInput = (event: Event) => {
    query.value = (event.target as HTMLInputElement | null)?.value ?? ''
  }

  const onBlur = () => {
    query.value = ''
  }

  const openOnInputClick = (isOpen: boolean, event: MouseEvent) => {
    if (isOpen) return
    const input = event.currentTarget as HTMLInputElement | null
    if (!input) return

    input.dispatchEvent(
      new KeyboardEvent('keydown', {
        key: 'ArrowDown',
        bubbles: true,
      }),
    )
  }

  const displayValue = (o: unknown): string =>
    (o as ActionOption | null)?.label ?? ''
</script>

<template>
  <Combobox
    :model-value="selected"
    @update:model-value="update"
    v-slot="{ open }"
  >
    <div class="relative">
      <ComboboxLabel
        v-if="label"
        class="text-soil-600 dark:text-soil-300 mb-1 block text-xs font-medium"
      >
        {{ label }}
      </ComboboxLabel>

      <div class="relative">
        <ComboboxInput as="template" :display-value="displayValue">
          <input
            class="ui-input-compact pr-9"
            @input="onInput"
            @click="openOnInputClick(open, $event)"
            @blur="onBlur"
          />
        </ComboboxInput>

        <ComboboxButton
          class="text-soil-400 absolute inset-y-0 right-0 flex items-center pr-3"
        >
          <ChevronIcon class="size-4" />
        </ComboboxButton>
      </div>

      <ComboboxOptions
        v-if="filtered.length"
        class="border-soil-200 bg-paper-light dark:border-plant-700 dark:bg-paper absolute z-20 mt-1 max-h-56 w-full overflow-auto rounded-xl border p-1 text-sm shadow-lg"
      >
        <ComboboxOption
          as="template"
          v-for="opt in filtered"
          :key="opt.id"
          :value="opt"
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
            <span
              class="truncate"
              :class="selected ? 'font-semibold' : 'font-medium'"
            >
              {{ opt.label }}
            </span>

            <span v-if="selected" class="text-plant-600">✓</span>
          </li>
        </ComboboxOption>
      </ComboboxOptions>
    </div>
  </Combobox>
</template>
