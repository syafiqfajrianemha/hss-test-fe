<script setup>
import { useRouter } from 'vue-router'

const TOKEN_KEY = 'auth_token'
const router = useRouter()

const logout = async () => {
  localStorage.removeItem(TOKEN_KEY)
  await router.push('/login')
}
</script>

<template>
  <main class="tasks-layout">
    <section class="tasks-card">
      <div>
        <p class="eyebrow">Authenticated Area</p>
        <h1>Tasks Page</h1>
        <p class="subtitle">Login berhasil. Token sudah tersimpan di localStorage.</p>
      </div>

      <button class="secondary" type="button" @click="logout">Logout</button>
    </section>
  </main>
</template>
