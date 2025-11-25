<template>
  <div class="filter-bar">
    <select v-model="selectedGenre" @change="emitFilter">
      <option value="">Todos los géneros</option>
      <option v-for="genre in genres" :key="genre.id" :value="genre.id">
        {{ genre.name }}
      </option>
    </select>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const props = defineProps({
  apiKey: String
})
const emit = defineEmits(['filter'])
const genres = ref([])
const selectedGenre = ref('')

onMounted(async () => {
  const res = await fetch('https://api.themoviedb.org/3/genre/movie/list', {
    headers: {
      Authorization: `Bearer ${props.apiKey}`,
      'Content-Type': 'application/json;charset=utf-8'
    }
  })
  const data = await res.json()
  genres.value = data.genres
})

function emitFilter() {
  emit('filter', selectedGenre.value)
}
</script>

<style scoped>
.filter-bar {
  margin-bottom: 1rem;
}
select {
  padding: 0.5rem;
  border-radius: 4px;
  border: 1px solid #ccc;
}
</style>
