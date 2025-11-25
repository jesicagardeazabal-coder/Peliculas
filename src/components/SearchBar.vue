<template>
  <div class="search-bar">
    <input v-model="query" @keyup.enter="search" placeholder="Buscar películas..." />
    <button @click="search">Buscar</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
  onSearch: Function
})
const query = ref('')

function search() {
  if (query.value.trim()) {
    props.onSearch(query.value)
  }
}
</script>

<style scoped>
.search-bar {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}
input {
  flex: 1;
  padding: 0.5rem;
  border-radius: 4px;
  border: 1px solid #ccc;
}
button {
  padding: 0.5rem 1rem;
  border-radius: 4px;
  border: none;
  background: #42b983;
  color: white;
  cursor: pointer;
}
</style>
