<template>
  <form @submit.prevent="submitTask">
    <input v-model="newTask" placeholder="Nouvelle tâche" />
    <button type="submit">Ajouter</button>
  </form>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add-task'])

const newTask = ref('')

function submitTask() {
  if (newTask.value.trim()) {
    emit('add-task', newTask.value)
    newTask.value = ''
  }
}
</script>
