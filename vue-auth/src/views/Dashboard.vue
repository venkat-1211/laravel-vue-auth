<template>
  <div>
    <h2>Dashboard</h2>
    <p>{{ message }}</p>
    <button @click="logout">Logout</button>
  </div>
</template>

<script>
import api from "../api";

export default {
  data() {
    return { message: "" };
  },
  async mounted() {
    const res = await api.get("/dashboard");
    this.message = res.data.message;
  },
  methods: {
    async logout() {
      await api.post("/logout");
      localStorage.removeItem("token");
      this.$router.push("/");
    }
  }
};
</script>