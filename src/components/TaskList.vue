<template>
  <ul>
    <TaskItem
      v-for="task in tasks"
      :key="task.id"
      :task="task"
      @delete-task="$emit('delete-task', $event)"
      @toggle-task="$emit('toggle-task', $event)"
    />
  </ul>
</template>

<script setup>
import TaskItem from './TaskItem.vue'
defineProps({ tasks: Array })
defineEmits(['delete-task', 'toggle-task'])
</script>

