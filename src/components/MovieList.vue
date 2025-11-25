<template>
  <div class="movie-list">
    <h2>Películas Populares</h2>
    <div class="movies">
      <div v-for="movie in movies" :key="movie.id" class="movie-card" @click="$emit('select', movie)">
        <img :src="getPosterUrl(movie.poster_path)" alt="Poster" />
        <h3>{{ movie.title }}</h3>
        <p>{{ movie.release_date }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const props = defineProps({
  apiKey: String
})
const emit = defineEmits(['select'])
const movies = ref([])

const getPosterUrl = (path) =>
  path ? `https://image.tmdb.org/t/p/w200${path}` : ''

onMounted(async () => {
  const res = await fetch('https://api.themoviedb.org/3/movie/popular', {
    headers: {
      Authorization: `Bearer ${props.apiKey}`,
      'Content-Type': 'application/json;charset=utf-8'
    }
  })
  const data = await res.json()
  movies.value = data.results
})
</script>

<style scoped>
.movie-list { padding: 1rem; }
.movies { display: flex; flex-wrap: wrap; gap: 1rem; }
.movie-card { width: 140px; cursor: pointer; }
.movie-card img { width: 100%; border-radius: 8px; }
</style>
