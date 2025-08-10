<template>
  <form @submit.prevent="handleSubmit">
    <input v-model="title" placeholder="Title" required />
    <input v-model="description" placeholder="Description" />
    <select v-model="status">
      <option>Pending</option>
      <option>Completed</option>
    </select>
    <button type="submit">Add Task</button>
  </form>
</template>

<script>
import { addTask } from "../services/api";

export default {
  data() {
    return { title: "", description: "", status: "Pending" };
  },
  methods: {
    async handleSubmit() {
      await addTask({ title: this.title, description: this.description, status: this.status });
      this.$emit("task-added");
      this.title = "";
      this.description = "";
      this.status = "Pending";
    }
  }
};
</script>
