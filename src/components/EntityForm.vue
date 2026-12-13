<script setup lang="ts">
import { reactive } from 'vue'

export interface NewBodyMassTrack {
  alter: number | null
  größe: number | null
  gewicht: number | null
  datum: string
}

const emit = defineEmits<{
  (e: 'submit', data: NewBodyMassTrack): void
}>()

defineProps<{
  errorMessage?: string
}>()

function today(): string {
  return new Date().toISOString().slice(0, 10)
}

const form = reactive<NewBodyMassTrack>({
  alter: null,
  größe: null,
  gewicht: null,
  datum: today(),
})

function onSubmit() {
  emit('submit', { ...form })
}

function reset() {
  form.alter = null
  form.größe = null
  form.gewicht = null
  form.datum = today()
}

defineExpose({ reset })
</script>

<template>
  <form class="form" @submit.prevent="onSubmit">
    <label>
      Alter
      <input v-model.number="form.alter" type="number" min="1" step="1" required />
    </label>
    <label>
      Größe (m)
      <input v-model.number="form.größe" type="number" min="0.5" max="2.8" step="0.01" required />
    </label>
    <label>
      Gewicht (kg)
      <input v-model.number="form.gewicht" type="number" min="1" step="0.1" required />
    </label>
    <label>
      Datum
      <input v-model="form.datum" type="date" required />
    </label>
    <button type="submit">Speichern</button>
    <p v-if="errorMessage" class="error">{{ errorMessage }}</p>
  </form>
</template>

<style scoped>
.form {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  align-items: flex-end;
  margin-bottom: 1.5rem;
}

label {
  display: flex;
  flex-direction: column;
  font-size: 0.9rem;
  gap: 0.25rem;
}

input {
  padding: 0.4rem;
}

button {
  padding: 0.5rem 1rem;
  cursor: pointer;
}

.error {
  flex-basis: 100%;
  color: #c00;
  margin: 0;
}
</style>
