<script setup>
import axios from 'axios'
import { computed, onMounted, ref } from 'vue'
import { useRouter } from 'vue-router'

const TOKEN_KEY = 'auth_token'
const TASKS_URL = 'http://127.0.0.1:8000/api/tasks'

const router = useRouter()

const tasks = ref([])
const newTaskTitle = ref('')
const isLoading = ref(false)
const isSaving = ref(false)
const errorMessage = ref('')

const authHeaders = computed(() => {
  const token = localStorage.getItem(TOKEN_KEY)
  return token ? { Authorization: `Bearer ${token}` } : {}
})

const extractTasks = (payload) => {
  if (Array.isArray(payload)) return payload
  if (Array.isArray(payload?.data?.tasks)) return payload.data.tasks
  if (Array.isArray(payload?.data)) return payload.data
  return []
}

const loadTasks = async () => {
  isLoading.value = true
  errorMessage.value = ''

  try {
    const response = await axios.get(TASKS_URL, {
      headers: authHeaders.value,
    })

    tasks.value = extractTasks(response.data)
  } catch (error) {
    errorMessage.value =
      error?.response?.data?.message || error?.message || 'Gagal memuat tasks.'
  } finally {
    isLoading.value = false
  }
}

const addTask = async () => {
  const title = newTaskTitle.value.trim()
  if (!title) return

  isSaving.value = true
  errorMessage.value = ''

  try {
    await axios.post(
      TASKS_URL,
      {
        title,
        status: 'pending',
      },
      {
        headers: authHeaders.value,
      },
    )

    newTaskTitle.value = ''
    await loadTasks()
  } catch (error) {
    errorMessage.value =
      error?.response?.data?.message || error?.message || 'Gagal menambah task.'
  } finally {
    isSaving.value = false
  }
}

const toggleTaskStatus = async (task) => {
  if (!task?.id) return

  isSaving.value = true
  errorMessage.value = ''

  try {
    await axios.put(
      `${TASKS_URL}/${task.id}`,
      {
        title: task.title,
        status: task.status === 'done' ? 'pending' : 'done',
      },
      {
        headers: authHeaders.value,
      },
    )

    await loadTasks()
  } catch (error) {
    errorMessage.value =
      error?.response?.data?.message ||
      error?.message ||
      'Gagal mengubah status task.'
  } finally {
    isSaving.value = false
  }
}

const deleteTask = async (taskId) => {
  if (!taskId) return

  isSaving.value = true
  errorMessage.value = ''

  try {
    await axios.delete(`${TASKS_URL}/${taskId}`, {
      headers: authHeaders.value,
    })

    await loadTasks()
  } catch (error) {
    errorMessage.value =
      error?.response?.data?.message || error?.message || 'Gagal menghapus task.'
  } finally {
    isSaving.value = false
  }
}

const logout = async () => {
  localStorage.removeItem(TOKEN_KEY)
  await router.push('/login')
}

onMounted(() => {
  loadTasks()
})
</script>

<template>
  <main class="tasks-layout">
    <section class="tasks-card">
      <div class="tasks-header">
        <p class="eyebrow">Authenticated Area</p>
        <h1>Tasks Page</h1>
        <p class="subtitle">Kelola task Anda di sini.</p>
      </div>

      <div class="tasks-actions">
        <button class="secondary" type="button" @click="logout">Logout</button>
      </div>

      <form class="task-form" @submit.prevent="addTask">
        <label for="task-title">Task Baru</label>
        <div class="task-form-row">
          <input
            id="task-title"
            v-model="newTaskTitle"
            type="text"
            placeholder="Contoh: Kerjakan laporan"
            :disabled="isSaving"
            required
          />
          <button type="submit" :disabled="isSaving">
            {{ isSaving ? 'Proses...' : 'Tambah' }}
          </button>
        </div>
      </form>

      <p v-if="errorMessage" class="error-text">{{ errorMessage }}</p>
      <p v-if="isLoading" class="subtitle">Memuat task...</p>

      <ul v-else class="task-list">
        <li v-for="task in tasks" :key="task.id" class="task-item">
          <button
            class="status-button"
            type="button"
            :disabled="isSaving"
            @click="toggleTaskStatus(task)"
          >
            {{ task.status === 'done' ? 'Undo' : 'Mark as Done' }}
          </button>

          <span :class="['task-title', { done: task.status === 'done' }]">
            {{ task.title }}
          </span>

          <button
            class="danger-button"
            type="button"
            :disabled="isSaving"
            @click="deleteTask(task.id)"
          >
            Hapus
          </button>
        </li>

        <li v-if="tasks.length === 0" class="task-empty">Belum ada task.</li>
      </ul>
    </section>
  </main>
</template>
