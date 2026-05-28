<script setup lang="ts">
  import { computed, ref, watch } from 'vue'
  import { scheduleActionsMeta } from '@/constants'
  import {
    Dialog,
    DialogPanel,
    DialogTitle,
    Popover,
    PopoverButton,
    PopoverPanel,
    Switch,
    TransitionChild,
    TransitionRoot,
  } from '@headlessui/vue'
  import { useUserStore } from '@/features/auth/stores'
  import { usePlantsStore } from '@/features/diary/stores'
  import { EditIcon, TrashIcon } from '@/assets/svg'

  const props = defineProps<{
    isOpen: boolean
    showHistoryCard: boolean
  }>()

  const emit = defineEmits<{
    close: []
    'update:showHistoryCard': [value: boolean]
  }>()

  const userStore = useUserStore()
  const plantsStore = usePlantsStore()

  const isSaving = ref(false)
  const apiError = ref<string | null>(null)
  const apiSuccess = ref<string | null>(null)

  const currentEnabled = computed(() => Boolean(userStore.profile?.mfaEnabled))
  const draftEnabled = ref(false)

  const customEvents = computed(() => {
    return [...userStore.customEvents].sort((a, b) =>
      a.name.localeCompare(b.name),
    )
  })

  const customEventUsageById = computed(() => {
    const counts = new Map<string, number>()

    for (const plant of plantsStore.plants) {
      for (const schedule of plant.schedules) {
        counts.set(schedule.actionId, (counts.get(schedule.actionId) ?? 0) + 1)
      }

      for (const event of plant.history) {
        counts.set(event.actionId, (counts.get(event.actionId) ?? 0) + 1)
      }
    }

    return counts
  })

  const canRemoveCustomEvent = (id: string) => {
    return (customEventUsageById.value.get(id) ?? 0) === 0
  }

  const newCustomEventName = ref('')
  const editingCustomEventId = ref<string | null>(null)
  const editingCustomEventName = ref('')

  const reservedActionIdsLower = new Set(
    scheduleActionsMeta.map((a) => a.id.toLowerCase()),
  )

  const createReserved = computed(() => {
    const nextName = newCustomEventName.value.trim().toLowerCase()
    if (!nextName) return false
    return reservedActionIdsLower.has(nextName)
  })

  const createDuplicate = computed(() => {
    const nextName = newCustomEventName.value.trim().toLowerCase()
    if (!nextName) return false
    return userStore.customEvents.some(
      (evt) => evt.name.trim().toLowerCase() === nextName,
    )
  })

  const createInvalid = computed(
    () => createReserved.value || createDuplicate.value,
  )

  const renameConflict = computed(() => {
    const id = editingCustomEventId.value
    if (!id) return false

    const nextName = editingCustomEventName.value.trim().toLowerCase()
    if (!nextName) return false

    return userStore.customEvents.some(
      (evt) => evt.id !== id && evt.name.trim().toLowerCase() === nextName,
    )
  })

  const renameReserved = computed(() => {
    const id = editingCustomEventId.value
    if (!id) return false

    const nextName = editingCustomEventName.value.trim().toLowerCase()
    if (!nextName) return false
    return reservedActionIdsLower.has(nextName)
  })

  const renameInvalid = computed(
    () => renameConflict.value || renameReserved.value,
  )

  watch(
    () => props.isOpen,
    (open) => {
      if (!open) return
      apiError.value = null
      apiSuccess.value = null
      draftEnabled.value = currentEnabled.value
      newCustomEventName.value = ''
      editingCustomEventId.value = null
      editingCustomEventName.value = ''
    },
  )

  const setMfaEnabled = async (next: boolean) => {
    if (!userStore.profile) return
    if (isSaving.value) return

    apiError.value = null
    apiSuccess.value = null

    const prev = draftEnabled.value
    draftEnabled.value = next

    isSaving.value = true
    try {
      const result = await userStore.toggleMfa(next)
      if (!result.ok) {
        draftEnabled.value = prev
        apiError.value = result.error
        return
      }

      apiSuccess.value = next ? 'MFA enabled' : 'MFA disabled'
    } finally {
      isSaving.value = false
    }
  }

  const addCustomEvent = async () => {
    if (!userStore.profile) return
    if (userStore.customEventsLoading) return

    apiError.value = null
    apiSuccess.value = null

    if (createReserved.value) {
      apiError.value = 'That name is reserved for built-in care actions'
      return
    }

    if (createDuplicate.value) {
      apiError.value = 'You already have a care action with that name'
      return
    }

    const result = await userStore.createCustomEvent(newCustomEventName.value)
    if (!result.ok) {
      apiError.value = result.error
      return
    }

    newCustomEventName.value = ''
    apiSuccess.value = 'Custom care action added'
  }

  const startRename = (id: string, currentName: string) => {
    editingCustomEventId.value = id
    editingCustomEventName.value = currentName
    apiError.value = null
    apiSuccess.value = null
  }

  const cancelRename = () => {
    editingCustomEventId.value = null
    editingCustomEventName.value = ''
  }

  const saveRename = async () => {
    if (!userStore.profile) return
    if (userStore.customEventsLoading) return
    if (!editingCustomEventId.value) return

    apiError.value = null
    apiSuccess.value = null

    const nextName = editingCustomEventName.value.trim()
    if (!nextName) return
    if (renameReserved.value) {
      apiError.value = 'That name is reserved for built-in care actions'
      return
    }
    if (renameConflict.value) {
      apiError.value = 'That care action name already exists'
      return
    }

    const result = await userStore.renameCustomEvent(
      editingCustomEventId.value,
      nextName,
    )

    if (!result.ok) {
      apiError.value = result.error
      return
    }

    apiSuccess.value = 'Custom care action updated'
    cancelRename()
  }

  const removeCustomEvent = async (id: string) => {
    if (!userStore.profile) return
    if (userStore.customEventsLoading) return
    if (!canRemoveCustomEvent(id)) return

    apiError.value = null
    apiSuccess.value = null

    const result = await userStore.removeCustomEvent(id)
    if (!result.ok) {
      apiError.value = result.error
      return
    }

    if (editingCustomEventId.value === id) cancelRename()
    apiSuccess.value = 'Custom care action removed'
  }

  const removeCustomEventAndClose = async (id: string, close: () => void) => {
    await removeCustomEvent(id)
    close()
  }

  const handleClose = () => emit('close')

  const setShowHistoryCard = (value: boolean) => {
    emit('update:showHistoryCard', value)
  }
</script>

<template>
  <TransitionRoot as="template" :show="props.isOpen">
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

      <div class="fixed inset-0 flex items-center justify-center p-4 sm:p-6">
        <TransitionChild
          as="template"
          enter="ease-out duration-200"
          enter-from="opacity-0 scale-85"
          enter-to="opacity-100 scale-100"
          leave="ease-in duration-150"
          leave-from="opacity-100"
          leave-to="opacity-0"
        >
          <DialogPanel class="ui-modal-panel max-w-lg">
            <div class="px-6 py-6 sm:p-8">
              <div class="ui-modal-header">
                <div>
                  <DialogTitle class="ui-modal-title"> Settings </DialogTitle>
                  <p class="ui-modal-subtitle">
                    Manage account security and diary preferences.
                  </p>
                </div>
                <button
                  type="button"
                  class="ui-modal-close"
                  @click="handleClose"
                  aria-label="Close"
                  title="Close"
                >
                  ✕
                </button>
              </div>

              <p v-if="apiError" class="ui-alert-error mb-4">
                {{ apiError }}
              </p>
              <p v-if="apiSuccess" class="ui-alert-success mb-4">
                {{ apiSuccess }}
              </p>

              <div class="ui-card-muted">
                <div class="flex items-center justify-between gap-4">
                  <div class="min-w-0">
                    <p
                      class="text-plant-900 dark:text-plant-50 flex flex-wrap items-center gap-2 text-sm font-semibold"
                    >
                      <span>Email-based MFA</span>
                      <span
                        v-if="userStore.profile?.email"
                        class="bg-soil-100 text-soil-700 dark:bg-plant-700/60 dark:text-plant-100 max-w-full rounded-lg px-2 py-1 text-xs font-medium shadow-sm"
                        :title="userStore.profile.email"
                      >
                        {{ userStore.profile.email }}
                      </span>
                    </p>
                    <p class="text-soil-600 dark:text-soil-300 mt-1 text-sm">
                      Receive a 6-digit code by email on login.
                    </p>
                  </div>

                  <Switch
                    :model-value="draftEnabled"
                    :disabled="isSaving || !userStore.profile"
                    @update:model-value="setMfaEnabled"
                    class="focus:ring-plant-500 dark:focus:ring-offset-plant-900 relative inline-flex h-8 w-14 shrink-0 items-center rounded-full transition focus:ring-2 focus:ring-offset-2 focus:outline-none disabled:opacity-60"
                    :class="
                      draftEnabled
                        ? 'bg-plant-600'
                        : 'bg-soil-200 dark:bg-plant-700'
                    "
                  >
                    <span class="sr-only">Toggle MFA</span>
                    <span
                      class="inline-flex h-6 w-6 transform items-center justify-center rounded-full bg-white transition"
                      :class="draftEnabled ? 'translate-x-7' : 'translate-x-1'"
                    />
                  </Switch>
                </div>
              </div>

              <div class="ui-card-muted mt-5">
                <div class="flex items-center justify-between gap-4">
                  <div class="min-w-0">
                    <p
                      class="text-plant-900 dark:text-plant-50 text-sm font-semibold"
                    >
                      Show history card
                    </p>
                    <p class="text-soil-600 dark:text-soil-300 mt-1 text-sm">
                      Show or hide the History card in Activity.
                    </p>
                  </div>

                  <Switch
                    :model-value="props.showHistoryCard"
                    @update:model-value="setShowHistoryCard"
                    class="focus:ring-plant-500 dark:focus:ring-offset-plant-900 relative inline-flex h-8 w-14 shrink-0 items-center rounded-full transition focus:ring-2 focus:ring-offset-2 focus:outline-none"
                    :class="
                      props.showHistoryCard
                        ? 'bg-plant-600'
                        : 'bg-soil-200 dark:bg-plant-700'
                    "
                  >
                    <span class="sr-only">Toggle history card visibility</span>
                    <span
                      class="inline-flex h-6 w-6 transform items-center justify-center rounded-full bg-white transition"
                      :class="
                        props.showHistoryCard
                          ? 'translate-x-7'
                          : 'translate-x-1'
                      "
                    />
                  </Switch>
                </div>
              </div>

              <div class="ui-card-muted mt-5">
                <div class="mb-4 flex items-start justify-between gap-4">
                  <div class="min-w-0">
                    <p
                      class="text-plant-900 dark:text-plant-50 text-sm font-semibold"
                    >
                      Custom care actions
                    </p>
                    <p class="text-soil-600 dark:text-soil-300 mt-1 text-sm">
                      Add, rename, or remove your personal care actions.
                    </p>
                  </div>
                </div>

                <div class="flex flex-col gap-3">
                  <div class="flex gap-2">
                    <input
                      v-model="newCustomEventName"
                      type="text"
                      autocomplete="off"
                      placeholder="New care action name"
                      class="ui-input-compact text-plant-900 ring-plant-500/30 outline-none focus:ring-4"
                      :class="
                        createInvalid
                          ? 'border-danger-300 ring-danger-500/30'
                          : ''
                      "
                      :disabled="
                        !userStore.profile || userStore.customEventsLoading
                      "
                      @keyup.enter="addCustomEvent"
                    />
                    <button
                      type="button"
                      class="ui-btn-elevated-sm shrink-0"
                      :disabled="
                        !userStore.profile ||
                        userStore.customEventsLoading ||
                        !newCustomEventName.trim() ||
                        createInvalid
                      "
                      @click="addCustomEvent"
                      :title="
                        createReserved
                          ? 'That name is reserved'
                          : createDuplicate
                            ? 'Name already exists'
                            : 'Add'
                      "
                    >
                      Add
                    </button>
                  </div>

                  <div
                    v-if="customEvents.length === 0"
                    class="border-soil-200 text-soil-500 dark:border-plant-700 dark:text-soil-400 rounded-xl border border-dashed px-4 py-3 text-sm"
                  >
                    No custom care actions yet.
                  </div>

                  <ul v-else class="space-y-2">
                    <li
                      v-for="evt in customEvents"
                      :key="evt.id"
                      class="border-soil-200 bg-paper-light dark:border-plant-700 dark:bg-plant-900/30 flex items-center justify-between gap-3 rounded-xl border px-3 py-2"
                    >
                      <div class="min-w-0 flex-1">
                        <div
                          v-if="editingCustomEventId === evt.id"
                          class="flex gap-2"
                        >
                          <input
                            v-model="editingCustomEventName"
                            type="text"
                            autocomplete="off"
                            class="ui-input-compact text-plant-900 ring-plant-500/30 rounded-lg outline-none focus:ring-4"
                            :class="
                              renameInvalid
                                ? 'border-danger-300 ring-danger-500/30'
                                : ''
                            "
                            :disabled="userStore.customEventsLoading"
                            @keyup.enter="saveRename"
                            @keyup.esc="cancelRename"
                          />
                          <button
                            type="button"
                            class="ui-btn-elevated-sm rounded-lg px-3"
                            :disabled="
                              userStore.customEventsLoading ||
                              !editingCustomEventName.trim() ||
                              renameInvalid
                            "
                            @click="saveRename"
                            :title="
                              renameReserved
                                ? 'That name is reserved'
                                : renameConflict
                                  ? 'Name already exists'
                                  : 'Save'
                            "
                          >
                            Save
                          </button>
                          <button
                            type="button"
                            class="text-soil-600 hover:bg-soil-100 hover:text-soil-900 dark:text-soil-300 dark:hover:bg-plant-700 dark:hover:text-plant-50 rounded-lg px-3 py-2 text-sm font-semibold transition-colors disabled:opacity-60"
                            :disabled="userStore.customEventsLoading"
                            @click="cancelRename"
                          >
                            Cancel
                          </button>
                        </div>

                        <div v-else class="flex items-center gap-2">
                          <p
                            class="text-plant-900 dark:text-plant-50 truncate text-sm font-medium"
                          >
                            {{ evt.name }}
                          </p>
                          <span
                            v-if="(customEventUsageById.get(evt.id) ?? 0) > 0"
                            class="ui-badge-neutral shrink-0"
                            :title="`Used ${customEventUsageById.get(evt.id)} times`"
                          >
                            In use
                          </span>
                        </div>
                      </div>

                      <div
                        v-if="editingCustomEventId !== evt.id"
                        class="flex shrink-0 items-center gap-2"
                      >
                        <button
                          type="button"
                          class="ui-btn-icon size-9.5"
                          :disabled="userStore.customEventsLoading"
                          @click="startRename(evt.id, evt.name)"
                          title="Rename"
                          aria-label="Rename"
                        >
                          <EditIcon class="size-4" aria-hidden="true" />
                        </button>
                        <Popover v-slot="{ open, close }" class="relative">
                          <PopoverButton
                            as="template"
                            :disabled="
                              userStore.customEventsLoading ||
                              !canRemoveCustomEvent(evt.id)
                            "
                          >
                            <button
                              type="button"
                              class="ui-btn-icon-danger size-9.5"
                              :disabled="
                                userStore.customEventsLoading ||
                                !canRemoveCustomEvent(evt.id)
                              "
                              :title="
                                canRemoveCustomEvent(evt.id)
                                  ? 'Remove'
                                  : 'Cannot remove while used in reminders or history'
                              "
                              aria-label="Remove"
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
                                class="border-soil-200 bg-paper-light text-plant-700 dark:border-plant-700 dark:bg-plant-800 dark:text-plant-200 absolute right-0 bottom-full z-20 mb-1 w-72 origin-bottom-right rounded-2xl border p-4 text-sm shadow-xl focus:outline-none"
                              >
                                <p
                                  class="text-plant-900 dark:text-plant-50 font-semibold"
                                >
                                  Remove custom care action?
                                </p>
                                <p
                                  class="text-soil-600 dark:text-soil-300 mt-1"
                                >
                                  This will permanently remove
                                  <span class="font-medium">{{ evt.name }}</span
                                  >.
                                </p>

                                <div
                                  class="mt-4 flex items-center justify-end gap-2"
                                >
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
                                    :disabled="
                                      userStore.customEventsLoading ||
                                      !canRemoveCustomEvent(evt.id)
                                    "
                                    @click="
                                      removeCustomEventAndClose(evt.id, close)
                                    "
                                  >
                                    Remove
                                  </button>
                                </div>
                              </PopoverPanel>
                            </TransitionChild>
                          </TransitionRoot>
                        </Popover>
                      </div>
                    </li>
                  </ul>

                  <p
                    v-if="userStore.customEventsError"
                    class="text-danger-600 dark:text-danger-300 text-sm"
                  >
                    {{ userStore.customEventsError }}
                  </p>
                </div>
              </div>
            </div>
          </DialogPanel>
        </TransitionChild>
      </div>
    </Dialog>
  </TransitionRoot>
</template>
