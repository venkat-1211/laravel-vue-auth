<template>
  <div>
    <h2>Register</h2>
    <input v-model="name" placeholder="Name" />
    <input v-model="email" placeholder="Email" />
    <input v-model="password" type="password" />
    <button @click="register">Register</button>
  </div>
</template>

<script>
import api from "../api";

export default {
  data() {
    return { name: "", email: "", password: "" };
  },
  methods: {
    async register() {
      const res = await api.post("/register", this.$data);
      localStorage.setItem("token", res.data.token);
      this.$router.push("/dashboard");
    }
  }
};
</script>