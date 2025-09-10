
<template>
  <div>
    <h1> les tâches</h1>
    <TaskForm @add-task="addTask" />
    <TaskList
      :tasks="tasks"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import TaskForm from './components/TaskForm.vue'
import TaskList from './components/TaskList.vue'

const tasks = ref([])

function addTask(title) {
  tasks.value.push({
    id: Date.now(),
    title,
    completed: false
  })
}

function deleteTask(id) {
  tasks.value = tasks.value.filter(task => task.id !== id)
}

function toggleTask(id) {
  const task = tasks.value.find(t => t.id === id)
  if (task) task.completed = !task.completed
}
</script>


<style scoped>
li {
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  gap: 10px;
}

button {
  background-color: transparent;
  border: none;
  cursor: pointer;
}

</style>
