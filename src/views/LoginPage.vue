<script setup>
import axios from 'axios'
import { reactive, ref } from 'vue'
import { useRouter } from 'vue-router'

const LOGIN_URL = 'http://127.0.0.1:7911/api/login'
const TOKEN_KEY = 'auth_token'

const router = useRouter()

const form = reactive({
  email: '',
  password: '',
})

const isSubmitting = ref(false)
const errorMessage = ref('')

const resolveToken = (payload) => {
  if (!payload) return ''
  if (typeof payload === 'string') return payload
  return payload.token || payload.access_token || payload.data?.token || ''
}

const handleLogin = async () => {
  errorMessage.value = ''
  isSubmitting.value = true

  try {
    const response = await axios.post(LOGIN_URL, {
      email: form.email,
      password: form.password,
    })

    const token = resolveToken(response.data)
    if (!token) {
      throw new Error('Token tidak ditemukan pada response login.')
    }

    localStorage.setItem(TOKEN_KEY, token)
    await router.push('/tasks')
  } catch (error) {
    errorMessage.value =
      error?.response?.data?.message ||
      error?.message ||
      'Login gagal. Cek kembali email dan password Anda.'
  } finally {
    isSubmitting.value = false
  }
}
</script>

<template>
  <main class="auth-layout">
    <section class="auth-card">
      <p class="eyebrow">HSS Workspace</p>
      <h1>Login</h1>
      <p class="subtitle">Masuk untuk mengakses halaman tasks.</p>

      <form class="auth-form" @submit.prevent="handleLogin">
        <label for="email">Email</label>
        <input
          id="email"
          v-model="form.email"
          type="email"
          autocomplete="email"
          placeholder="nama@domain.com"
          required
        />

        <label for="password">Password</label>
        <input
          id="password"
          v-model="form.password"
          type="password"
          autocomplete="current-password"
          placeholder="Masukkan password"
          required
        />

        <p v-if="errorMessage" class="error-text">{{ errorMessage }}</p>

        <button type="submit" :disabled="isSubmitting">
          {{ isSubmitting ? 'Memproses...' : 'Login' }}
        </button>
      </form>
    </section>
  </main>
</template>
