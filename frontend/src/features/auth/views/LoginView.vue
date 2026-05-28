<script setup lang="ts">
  import { ref, unref } from 'vue'
  import type { MaybeRef } from 'vue'
  import { useForm, useIsFieldTouched } from 'vee-validate'
  import { RouterLink, useRoute, useRouter } from 'vue-router'
  import { loginSchema } from '@plant-care/shared'
  import { PlantIcon } from '@/assets/svg'
  import { useAuthStore } from '../stores/auth'

  const authStore = useAuthStore()
  const router = useRouter()
  const route = useRoute()

  const apiError = ref<string | null>(null)

  const {
    handleSubmit,
    defineField,
    errors,
    submitCount,
    isSubmitting,
    setFieldError,
  } = useForm({
    validationSchema: loginSchema,
    initialValues: {
      email: '',
      password: '',
    },
    validateOnMount: false,
  })

  const [email, emailAttrs] = defineField('email', {
    validateOnBlur: true,
    validateOnInput: false,
    validateOnChange: false,
    validateOnModelUpdate: false,
  })

  const [password, passwordAttrs] = defineField('password', {
    validateOnBlur: true,
    validateOnInput: false,
    validateOnChange: false,
    validateOnModelUpdate: false,
  })

  const isEmailTouched = useIsFieldTouched('email')
  const isPasswordTouched = useIsFieldTouched('password')

  const showFieldError = (
    touched: MaybeRef<boolean>,
    name: 'email' | 'password',
  ) => (unref(touched) || submitCount.value > 0) && Boolean(errors.value[name])

  const onSubmit = handleSubmit(async (values) => {
    apiError.value = null

    const result = await authStore.login(values)

    if (!result.ok) {
      if (result.validation?.fieldErrors) {
        const emailMessage = result.validation.fieldErrors.email?.[0]
        if (emailMessage) setFieldError('email', emailMessage)

        const passwordMessage = result.validation.fieldErrors.password?.[0]
        if (passwordMessage) setFieldError('password', passwordMessage)
      }

      apiError.value = result.error
      return
    }

    const redirect =
      typeof route.query.redirect === 'string' ? route.query.redirect : '/'

    if ('mfaPending' in result.data) {
      await router.push({
        name: 'mfa',
        query: { email: result.data.email, redirect },
      })
      return
    }

    await router.push(redirect)
  })
</script>

<template>
  <div class="ui-auth-shell auth-aurora auth-vignette">
    <div class="ui-auth-card ui-auth-card-compact">
      <span class="ui-brand-icon">
        <PlantIcon class="size-14" aria-hidden="true" />
      </span>

      <div class="mb-8 text-center sm:mb-10">
        <h1 class="ui-auth-title">Plant Care Diary</h1>
        <p class="ui-auth-subtitle">Sign in to track your green friends</p>
      </div>

      <form @submit.prevent="onSubmit" class="space-y-5 sm:space-y-6">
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
          <p
            v-if="showFieldError(isEmailTouched, 'email')"
            class="ui-auth-field-error"
          >
            {{ errors.email }}
          </p>
        </div>

        <div>
          <label for="password" class="ui-auth-label">Password</label>
          <input
            v-model="password"
            v-bind="passwordAttrs"
            id="password"
            type="password"
            required
            placeholder="Your password"
            class="ui-auth-input"
          />
          <p
            v-if="showFieldError(isPasswordTouched, 'password')"
            class="ui-auth-field-error"
          >
            {{ errors.password }}
          </p>
        </div>

        <button
          type="submit"
          :disabled="isSubmitting"
          class="ui-btn-elevated flex w-full justify-center py-3.5 text-sm"
        >
          {{ isSubmitting ? 'Signing in...' : 'Sign In' }}
        </button>

        <div class="flex items-center justify-between text-sm">
          <RouterLink to="/forgot-password" class="ui-auth-link">
            Forgot password?
          </RouterLink>
          <RouterLink to="/register" class="ui-auth-link font-medium">
            Create account
          </RouterLink>
        </div>
      </form>
    </div>
  </div>
</template>
