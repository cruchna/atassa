<template>
  <li>
    <input type="checkbox" :checked="task.completed" @change="toggle" />
    <span :style="{ textDecoration: task.completed ? 'line-through' : 'none' }">
      {{ task.title }}
    </span>
    <button @click="remove">🗑</button>
  </li>
</template>

<script setup>
defineProps({ task: Object })
const emit = defineEmits(['delete-task', 'toggle-task'])

function remove() {
  emit('delete-task', task.id)
}

function toggle() {
  emit('toggle-task', task.id)
}
</script>

