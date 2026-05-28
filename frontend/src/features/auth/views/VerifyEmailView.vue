<script setup lang="ts">
  import { computed, onMounted, ref } from 'vue'
  import { RouterLink, useRoute } from 'vue-router'
  import { tokenSchema } from '@plant-care/shared'
  import { PlantIcon } from '@/assets/svg'
  import { useAuthStore } from '../stores/auth'

  const authStore = useAuthStore()
  const route = useRoute()

  const state = ref<
    | { status: 'idle' }
    | { status: 'loading' }
    | { status: 'success'; email: string }
    | { status: 'error'; message: string }
  >({ status: 'idle' })

  const token = computed(() =>
    typeof route.query.token === 'string' ? route.query.token : null,
  )

  onMounted(async () => {
    const parsed = tokenSchema.safeParse({ token: token.value })
    if (!parsed.success) {
      state.value = {
        status: 'error',
        message: 'Invalid verification token',
      }
      return
    }

    state.value = { status: 'loading' }
    const result = await authStore.verifyEmail(parsed.data)

    if (!result.ok) {
      state.value = { status: 'error', message: result.error }
      return
    }

    state.value = { status: 'success', email: result.data.email }
  })
</script>

<template>
  <div class="ui-auth-shell auth-aurora auth-vignette">
    <div class="ui-auth-card ui-auth-card-compact text-center">
      <span class="ui-brand-icon">
        <PlantIcon class="size-14" aria-hidden="true" />
      </span>

      <h1 class="ui-auth-title">Email Verification</h1>

      <p v-if="state.status === 'loading'" class="ui-auth-subtitle">
        Verifying your email...
      </p>

      <div
        v-else-if="state.status === 'success'"
        class="ui-auth-alert-success mt-6"
      >
        <p class="font-medium">Verified!</p>
        <p class="mt-1 opacity-90">
          You can now sign in with
          <span class="font-semibold">{{ state.email }}</span
          >.
        </p>
      </div>

      <div
        v-else-if="state.status === 'error'"
        class="ui-auth-alert-error mt-6 py-4"
      >
        {{ state.message }}
      </div>

      <RouterLink
        to="/login"
        class="ui-btn-elevated mt-8 inline-flex w-full justify-center text-sm"
      >
        Go to login
      </RouterLink>
    </div>
  </div>
</template>
