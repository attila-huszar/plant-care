<script setup lang="ts">
  import { computed, onMounted, ref } from 'vue'
  import { useForm, useIsFieldTouched } from 'vee-validate'
  import { RouterLink, useRoute } from 'vue-router'
  import {
    passwordResetFormSchema,
    type PasswordResetFormValues,
    tokenSchema,
  } from '@plant-care/shared'
  import { PlantIcon } from '@/assets/svg'
  import { useAuthStore } from '../stores/auth'

  const authStore = useAuthStore()
  const route = useRoute()

  const apiError = ref<string | null>(null)
  const successMessage = ref<string | null>(null)
  const tokenStatus = ref<'checking' | 'valid' | 'invalid'>('checking')

  const token = computed(() =>
    typeof route.query.token === 'string' ? route.query.token : null,
  )

  const {
    handleSubmit,
    defineField,
    errors,
    submitCount,
    isSubmitting,
    setFieldError,
    setFieldValue,
  } = useForm<PasswordResetFormValues>({
    validationSchema: passwordResetFormSchema,
    initialValues: {
      token: '',
      password: '',
      confirmPassword: '',
    },
    validateOnMount: false,
  })

  const [password, passwordAttrs] = defineField('password', {
    validateOnBlur: true,
    validateOnInput: false,
    validateOnChange: false,
    validateOnModelUpdate: false,
  })

  const [confirmPassword, confirmPasswordAttrs] = defineField(
    'confirmPassword',
    {
      validateOnBlur: true,
      validateOnInput: false,
      validateOnChange: false,
      validateOnModelUpdate: false,
    },
  )

  const isPasswordTouched = useIsFieldTouched('password')
  const isConfirmPasswordTouched = useIsFieldTouched('confirmPassword')

  const showPasswordError = computed(
    () =>
      (isPasswordTouched.value || submitCount.value > 0) &&
      Boolean(errors.value.password),
  )

  const showConfirmPasswordError = computed(
    () =>
      (isConfirmPasswordTouched.value || submitCount.value > 0) &&
      Boolean(errors.value.confirmPassword),
  )

  onMounted(async () => {
    const parsed = tokenSchema.safeParse({ token: token.value })
    if (!parsed.success) {
      tokenStatus.value = 'invalid'
      apiError.value = 'Invalid password reset token'
      return
    }

    setFieldValue('token', parsed.data.token, false)
    const result = await authStore.validatePasswordResetToken(parsed.data)

    if (!result.ok) {
      tokenStatus.value = 'invalid'
      apiError.value = result.error
      return
    }

    tokenStatus.value = 'valid'
  })

  const onSubmit = handleSubmit(async (values) => {
    apiError.value = null
    successMessage.value = null

    const result = await authStore.submitPasswordReset({
      token: values.token,
      password: values.password,
    })

    if (!result.ok) {
      if (result.validation?.fieldErrors) {
        const tokenMessage = result.validation.fieldErrors.token?.[0]
        if (tokenMessage) setFieldError('token', tokenMessage)

        const passwordMessage = result.validation.fieldErrors.password?.[0]
        if (passwordMessage) setFieldError('password', passwordMessage)
      }
      apiError.value = result.error
      return
    }

    await authStore.logout()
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
        <h1 class="ui-auth-title">Reset Password</h1>
        <p class="ui-auth-subtitle">Choose a new password</p>
      </div>

      <div v-if="tokenStatus === 'checking'" class="ui-auth-panel">
        Validating reset link...
      </div>

      <div v-else-if="successMessage" class="ui-auth-alert-success">
        {{ successMessage }}
        <div class="mt-4">
          <RouterLink to="/login" class="ui-auth-action inline-flex">
            Sign in
          </RouterLink>
        </div>
      </div>

      <div
        v-else-if="tokenStatus === 'invalid'"
        class="ui-auth-alert-error py-4"
      >
        {{ apiError }}
        <div class="mt-4">
          <RouterLink to="/forgot-password" class="ui-auth-action inline-flex">
            Request a new link
          </RouterLink>
        </div>
      </div>

      <form v-else @submit.prevent="onSubmit" class="space-y-5 sm:space-y-6">
        <p v-if="apiError" class="ui-auth-alert-error">
          {{ apiError }}
        </p>

        <div>
          <label for="password" class="ui-auth-label">New password</label>
          <input
            v-model="password"
            v-bind="passwordAttrs"
            id="password"
            type="password"
            required
            placeholder="At least 6 chars, letters + numbers"
            class="ui-auth-input"
          />
          <p v-if="showPasswordError" class="ui-auth-field-error">
            {{ errors.password }}
          </p>
        </div>

        <div>
          <label for="confirmPassword" class="ui-auth-label">
            Confirm password
          </label>
          <input
            v-model="confirmPassword"
            v-bind="confirmPasswordAttrs"
            id="confirmPassword"
            type="password"
            required
            placeholder="Re-enter your new password"
            class="ui-auth-input"
          />
          <p v-if="showConfirmPasswordError" class="ui-auth-field-error">
            {{ errors.confirmPassword }}
          </p>
        </div>

        <button
          type="submit"
          :disabled="isSubmitting"
          class="ui-btn-elevated flex w-full justify-center py-3.5 text-sm"
        >
          {{ isSubmitting ? 'Saving...' : 'Set new password' }}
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
