<template>
  <div>
    <div v-for="task in tasks" :key="task._id">
      <h3>{{ task.title }} ({{ task.status }})</h3>
      <p>{{ task.description }}</p>
      <button @click="editTask(task)">Edit</button>
      <button @click="deleteTaskItem(task._id)">Delete</button>
    </div>
  </div>
</template>

<script>
import { getTasks, deleteTask } from "../services/api";

export default {
  data() {
    return { tasks: [] };
  },
  async mounted() {
    await this.fetchTasks();
  },
  methods: {
    async fetchTasks() {
      const { data } = await getTasks();
      this.tasks = data;
    },
    async deleteTaskItem(id) {
      await deleteTask(id);
      this.fetchTasks();
    },
    editTask(task) {
      // You can implement an edit modal or inline editing here
    }
  }
};
</script>
