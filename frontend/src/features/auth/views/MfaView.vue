<script setup lang="ts">
  import { computed, ref, watch } from 'vue'
  import { useForm, useIsFieldTouched } from 'vee-validate'
  import { RouterLink, useRoute, useRouter } from 'vue-router'
  import { mfaCodeSchema } from '@plant-care/shared'
  import { PlantIcon } from '@/assets/svg'
  import { useAuthStore } from '../stores/auth'

  const authStore = useAuthStore()
  const router = useRouter()
  const route = useRoute()

  const emailFromQuery = computed(() =>
    typeof route.query.email === 'string' ? route.query.email : '',
  )
  const redirect = computed(() =>
    typeof route.query.redirect === 'string' ? route.query.redirect : '/',
  )

  const apiError = ref<string | null>(null)

  const {
    handleSubmit,
    defineField,
    errors,
    submitCount,
    isSubmitting,
    setFieldError,
    setFieldValue,
  } = useForm({
    validationSchema: mfaCodeSchema,
    initialValues: {
      email: emailFromQuery.value,
      code: '',
    },
    validateOnMount: false,
  })

  watch(emailFromQuery, (email) => {
    setFieldValue('email', email, false)
  })

  const [code, codeAttrs] = defineField('code', {
    validateOnBlur: true,
    validateOnInput: false,
    validateOnChange: false,
    validateOnModelUpdate: false,
  })

  const isCodeTouched = useIsFieldTouched('code')

  const showFieldError = (name: 'code') =>
    (isCodeTouched.value || submitCount.value > 0) &&
    Boolean(errors.value[name])

  const onSubmit = handleSubmit(async (values) => {
    apiError.value = null

    const result = await authStore.mfaVerify(values)

    if (!result.ok) {
      if (result.validation?.fieldErrors) {
        const codeMessage = result.validation.fieldErrors.code?.[0]
        if (codeMessage) setFieldError('code', codeMessage)
      }

      apiError.value = result.error
      return
    }

    await router.push(redirect.value)
  })
</script>

<template>
  <div class="ui-auth-shell auth-aurora auth-vignette">
    <div class="ui-auth-card ui-auth-card-compact">
      <span class="ui-brand-icon">
        <PlantIcon class="size-14" aria-hidden="true" />
      </span>

      <div class="mb-8 text-center sm:mb-10">
        <h1 class="ui-auth-title">Check your email</h1>
        <p class="ui-auth-subtitle">
          Enter the 6-digit code we sent to
          <span class="font-medium">{{ emailFromQuery || 'your email' }}</span>
        </p>
      </div>

      <div v-if="!emailFromQuery" class="ui-auth-panel">
        Missing email parameter. Please sign in again.
        <RouterLink to="/login" class="ui-auth-link font-medium underline"
          >Go to login</RouterLink
        >
      </div>

      <form v-else @submit.prevent="onSubmit" class="space-y-5 sm:space-y-6">
        <p v-if="apiError" class="ui-auth-alert-error">
          {{ apiError }}
        </p>

        <div>
          <label for="code" class="ui-auth-label">Code</label>
          <input
            v-model="code"
            v-bind="codeAttrs"
            id="code"
            type="text"
            inputmode="numeric"
            autocomplete="one-time-code"
            maxlength="6"
            placeholder="123456"
            class="ui-auth-input text-center text-lg tracking-[0.35em]"
          />
          <p v-if="showFieldError('code')" class="ui-auth-field-error">
            {{ errors.code }}
          </p>
        </div>

        <button
          type="submit"
          :disabled="isSubmitting"
          class="ui-btn-elevated flex w-full justify-center py-3.5 text-sm"
        >
          {{ isSubmitting ? 'Verifying...' : 'Verify & Continue' }}
        </button>

        <RouterLink to="/login" class="ui-auth-link block text-center">
          Back to login
        </RouterLink>
      </form>
    </div>
  </div>
</template>
