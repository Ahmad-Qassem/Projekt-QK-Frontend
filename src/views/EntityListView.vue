<script setup lang="ts">
import { ref, onMounted } from 'vue'
import EntityList from '../components/EntityList.vue'
import EntityForm from '../components/EntityForm.vue'
import type { NewBodyMassTrack } from '../components/EntityForm.vue'

interface BodyMassTrack {
  id: number
  alter: number
  größe: number
  gewicht: number
  datum: string
  bmi: number
}

const bodyMassTrackList = ref<BodyMassTrack[]>([])
const errorMessage = ref('')
const formRef = ref<InstanceType<typeof EntityForm> | null>(null)

const baseUrl = import.meta.env.VITE_BACKEND_BASE_URL
const endpoint = `${baseUrl}/bmi`

function loadEntities() {
  fetch(endpoint)
    .then((response) => response.json())
    .then((result: BodyMassTrack[]) => {
      bodyMassTrackList.value = result
    })
    .catch((error) => console.log('Fehler beim Laden:', error))
}

function createEntity(data: NewBodyMassTrack) {
  errorMessage.value = ''

  fetch(endpoint, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data),
  })
    .then(async (response) => {
      if (!response.ok) {
        // Spring liefert bei Fehlern JSON mit dem Feld "message"
        const body = await response.json().catch(() => null)
        throw new Error(body?.message ?? `Fehler ${response.status}`)
      }
      return response.json()
    })
    .then((created: BodyMassTrack) => {
      bodyMassTrackList.value.push(created)
      formRef.value?.reset()
    })
    .catch((error: Error) => {
      console.log('Fehler beim Speichern:', error)
      errorMessage.value = `Speichern fehlgeschlagen: ${error.message}`
    })
}

onMounted(() => {
  loadEntities()
})
</script>

<template>
  <div class="container">
    <h1>Body Mass Track</h1>
    <EntityForm ref="formRef" :error-message="errorMessage" @submit="createEntity" />
    <EntityList :entities="bodyMassTrackList" />
  </div>
</template>

<style scoped>
.container {
  max-width: 960px;
  margin: 0 auto;
  padding: 2rem;
}

h1 {
  text-align: center;
  margin-bottom: 1.5rem;
}
</style>
