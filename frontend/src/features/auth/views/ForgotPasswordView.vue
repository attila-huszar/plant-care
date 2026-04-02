<script setup lang="ts">
  import { ref, unref } from 'vue'
  import type { MaybeRef } from 'vue'
  import { useForm, useIsFieldTouched } from 'vee-validate'
  import { RouterLink } from 'vue-router'
  import { emailSchema } from '@plant-care/shared'
  import { PlantIcon } from '@/assets/svg'
  import { useAuthStore } from '../stores/auth'

  const authStore = useAuthStore()

  const apiError = ref<string | null>(null)
  const successMessage = ref<string | null>(null)

  const {
    handleSubmit,
    defineField,
    errors,
    submitCount,
    isSubmitting,
    setFieldError,
  } = useForm({
    validationSchema: emailSchema,
    initialValues: {
      email: '',
    },
    validateOnMount: false,
  })

  const [email, emailAttrs] = defineField('email', {
    validateOnBlur: true,
    validateOnInput: false,
    validateOnChange: false,
    validateOnModelUpdate: false,
  })

  const isEmailTouched = useIsFieldTouched('email')

  const showFieldError = (touched: MaybeRef<boolean>) =>
    (unref(touched) || submitCount.value > 0) && Boolean(errors.value.email)

  const onSubmit = handleSubmit(async (values) => {
    apiError.value = null
    successMessage.value = null

    const result = await authStore.requestPasswordReset(values)

    if (!result.ok) {
      if (result.validation?.fieldErrors?.email?.[0]) {
        setFieldError('email', result.validation.fieldErrors.email[0])
      }
      apiError.value = result.error
      return
    }

    successMessage.value = result.data.message
  })
</script>

<template>
  <div class="ui-auth-shell auth-aurora auth-vignette">
    <div class="ui-auth-card ui-auth-card-compact">
      <span class="ui-brand-icon">
        <PlantIcon class="size-14" aria-hidden="true" />
      </span>

      <div class="mb-7 text-center sm:mb-8">
        <h1 class="ui-auth-title">Forgot Password</h1>
        <p class="ui-auth-subtitle">We will email you a reset link</p>
      </div>

      <div v-if="successMessage" class="ui-auth-alert-success">
        {{ successMessage }}
        <div class="mt-4">
          <RouterLink to="/login" class="ui-auth-action inline-flex">
            Back to login
          </RouterLink>
        </div>
      </div>

      <form v-else @submit.prevent="onSubmit" class="space-y-5 sm:space-y-6">
        <p v-if="apiError" class="ui-auth-alert-error">
          {{ apiError }}
        </p>

        <div>
          <label for="email" class="ui-auth-label">Email</label>
          <input
            v-model="email"
            v-bind="emailAttrs"
            id="email"
            type="email"
            required
            placeholder="you@example.com"
            class="ui-auth-input"
          />
          <p v-if="showFieldError(isEmailTouched)" class="ui-auth-field-error">
            {{ errors.email }}
          </p>
        </div>

        <button
          type="submit"
          :disabled="isSubmitting"
          class="ui-btn-elevated flex w-full justify-center py-3.5 text-sm"
        >
          {{ isSubmitting ? 'Sending...' : 'Send reset link' }}
        </button>

        <div class="text-center text-sm">
          <RouterLink to="/login" class="ui-auth-link font-medium">
            Back to login
          </RouterLink>
        </div>
      </form>
    </div>
  </div>
</template>
