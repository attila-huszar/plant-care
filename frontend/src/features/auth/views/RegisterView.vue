<script setup lang="ts">
  import { computed, ref, unref } from 'vue'
  import type { MaybeRef } from 'vue'
  import { useForm, useIsFieldTouched } from 'vee-validate'
  import { RouterLink } from 'vue-router'
  import {
    registerFormSchema,
    type RegisterFormValues,
  } from '@plant-care/shared'
  import { getEmailProviderInbox } from '@/utils'
  import { PlantIcon } from '@/assets/svg'
  import { useAuthStore } from '../stores/auth'

  const authStore = useAuthStore()

  const apiError = ref<string | null>(null)
  const createdEmail = ref<string | null>(null)

  const inboxLink = computed(() =>
    createdEmail.value ? getEmailProviderInbox(createdEmail.value) : null,
  )

  const inboxUrl = computed(() => inboxLink.value?.url ?? '/login')
  const inboxLabel = computed(() =>
    inboxLink.value?.name ? `Open ${inboxLink.value.name}` : 'Back to login',
  )

  const {
    handleSubmit,
    defineField,
    errors,
    submitCount,
    isSubmitting,
    setFieldError,
  } = useForm<RegisterFormValues>({
    validationSchema: registerFormSchema,
    initialValues: {
      firstName: '',
      lastName: '',
      email: '',
      password: '',
      confirmPassword: '',
    },
    validateOnMount: false,
  })

  const [firstName, firstNameAttrs] = defineField('firstName', {
    validateOnBlur: true,
    validateOnInput: false,
    validateOnChange: false,
    validateOnModelUpdate: false,
  })

  const [lastName, lastNameAttrs] = defineField('lastName', {
    validateOnBlur: true,
    validateOnInput: false,
    validateOnChange: false,
    validateOnModelUpdate: false,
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

  const [confirmPassword, confirmPasswordAttrs] = defineField(
    'confirmPassword',
    {
      validateOnBlur: true,
      validateOnInput: false,
      validateOnChange: false,
      validateOnModelUpdate: false,
    },
  )

  const isFirstNameTouched = useIsFieldTouched('firstName')
  const isLastNameTouched = useIsFieldTouched('lastName')
  const isEmailTouched = useIsFieldTouched('email')
  const isPasswordTouched = useIsFieldTouched('password')
  const isConfirmPasswordTouched = useIsFieldTouched('confirmPassword')

  const showFieldError = (
    touched: MaybeRef<boolean>,
    name: 'firstName' | 'lastName' | 'email' | 'password' | 'confirmPassword',
  ) => (unref(touched) || submitCount.value > 0) && Boolean(errors.value[name])

  const onSubmit = handleSubmit(async (values) => {
    apiError.value = null
    createdEmail.value = null

    const result = await authStore.register(values)

    if (!result.ok) {
      if (result.validation?.fieldErrors) {
        const firstNameMessage = result.validation.fieldErrors.firstName?.[0]
        if (firstNameMessage) setFieldError('firstName', firstNameMessage)

        const lastNameMessage = result.validation.fieldErrors.lastName?.[0]
        if (lastNameMessage) setFieldError('lastName', lastNameMessage)

        const emailMessage = result.validation.fieldErrors.email?.[0]
        if (emailMessage) setFieldError('email', emailMessage)

        const passwordMessage = result.validation.fieldErrors.password?.[0]
        if (passwordMessage) setFieldError('password', passwordMessage)
      }

      apiError.value = result.error
      return
    }

    createdEmail.value = result.data.email
  })
</script>

<template>
  <div class="ui-auth-shell auth-aurora auth-vignette">
    <div class="ui-auth-card ui-auth-card-wide">
      <span class="ui-brand-icon">
        <PlantIcon class="size-14" aria-hidden="true" />
      </span>

      <div class="mb-7 text-center sm:mb-8">
        <h1 class="ui-auth-title">Create Account</h1>
        <p class="ui-auth-subtitle">We will send a verification email</p>
      </div>

      <div v-if="createdEmail" class="ui-auth-alert-success">
        <p class="font-medium">Check your email</p>
        <p class="mt-1 opacity-90">
          We sent a verification link to
          <span class="font-semibold">{{ createdEmail }}</span
          >.
        </p>
        <a :href="inboxUrl" class="ui-auth-action mt-4 inline-flex">
          {{ inboxLabel }}
        </a>
      </div>

      <form v-else @submit.prevent="onSubmit" class="space-y-4 sm:space-y-5">
        <p v-if="apiError" class="ui-auth-alert-error">
          {{ apiError }}
        </p>

        <div class="grid grid-cols-1 gap-4 sm:grid-cols-2">
          <div>
            <label for="firstName" class="ui-auth-label">First name</label>
            <input
              v-model="firstName"
              v-bind="firstNameAttrs"
              id="firstName"
              type="text"
              required
              placeholder="Ava"
              class="ui-auth-input"
            />
            <p
              v-if="showFieldError(isFirstNameTouched, 'firstName')"
              class="ui-auth-field-error"
            >
              {{ errors.firstName }}
            </p>
          </div>

          <div>
            <label for="lastName" class="ui-auth-label">Last name</label>
            <input
              v-model="lastName"
              v-bind="lastNameAttrs"
              id="lastName"
              type="text"
              required
              placeholder="Green"
              class="ui-auth-input"
            />
            <p
              v-if="showFieldError(isLastNameTouched, 'lastName')"
              class="ui-auth-field-error"
            >
              {{ errors.lastName }}
            </p>
          </div>
        </div>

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
            placeholder="At least 6 chars, letters + numbers"
            class="ui-auth-input"
          />
          <p
            v-if="showFieldError(isPasswordTouched, 'password')"
            class="ui-auth-field-error"
          >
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
            placeholder="Re-enter your password"
            class="ui-auth-input"
          />
          <p
            v-if="showFieldError(isConfirmPasswordTouched, 'confirmPassword')"
            class="ui-auth-field-error"
          >
            {{ errors.confirmPassword }}
          </p>
        </div>

        <button
          type="submit"
          :disabled="isSubmitting"
          class="ui-btn-elevated flex w-full justify-center py-3.5 text-sm"
        >
          {{ isSubmitting ? 'Creating...' : 'Create account' }}
        </button>

        <div class="text-center text-sm">
          <RouterLink to="/login" class="ui-auth-link font-medium">
            Already have an account? Sign in
          </RouterLink>
        </div>
      </form>
    </div>
  </div>
</template>
