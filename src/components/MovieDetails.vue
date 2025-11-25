<template>
  <div v-if="movie" class="movie-details">
    <img :src="getPosterUrl(movie.poster_path)" alt="Poster" />
    <div>
      <h2>{{ movie.title }}</h2>
      <p><strong>Año:</strong> {{ movie.release_date?.slice(0, 4) }}</p>
      <p><strong>Descripción:</strong> {{ movie.overview }}</p>
      <p><strong>Popularidad:</strong> {{ movie.popularity }}</p>
      <button @click="$emit('add-favorite', movie)">Agregar a favoritos</button>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  movie: Object
})
const emit = defineEmits(['add-favorite'])
const getPosterUrl = (path) =>
  path ? `https://image.tmdb.org/t/p/w300${path}` : ''
</script>

<style scoped>
.movie-details {
  display: flex;
  gap: 1rem;
  margin-top: 1rem;
}
.movie-details img {
  width: 200px;
  border-radius: 8px;
}
button {
  margin-top: 1rem;
  background: #42b983;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  cursor: pointer;
}
</style>
