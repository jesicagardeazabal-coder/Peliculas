
<script setup>
import { ref } from 'vue'
import Swal from 'sweetalert2'
import MovieList from './components/MovieList.vue'
import SearchBar from './components/SearchBar.vue'
import MovieDetails from './components/MovieDetails.vue'
import GenreFilter from './components/GenreFilter.vue'
import CertificationFilter from './components/CertificationFilter.vue'

const API_KEY = 'AQUÍ_TU_ACCESS_TOKEN_TMDB'
const movies = ref([])
const selectedMovie = ref(null)
const favorites = ref(JSON.parse(localStorage.getItem('favorites') || '[]'))
const genre = ref('')
const certification = ref('')
async function filterByCertification(cert) {
  certification.value = cert
  if (!cert) {
    fetchPopular()
    return
  }
  const res = await fetch(`https://api.themoviedb.org/3/discover/movie?certification_country=AR&certification=${cert}`, {
    headers: {
      Authorization: `Bearer ${API_KEY}`,
      'Content-Type': 'application/json;charset=utf-8'
    }
  })
  const data = await res.json()
  movies.value = data.results
}

async function fetchPopular() {
  const res = await fetch('https://api.themoviedb.org/3/movie/popular', {
    headers: {
      Authorization: `Bearer ${API_KEY}`,
      'Content-Type': 'application/json;charset=utf-8'
    }
  })
  const data = await res.json()
  movies.value = data.results
}

async function searchMovies(query) {
  const res = await fetch(`https://api.themoviedb.org/3/search/movie?query=${encodeURIComponent(query)}`, {
    headers: {
      Authorization: `Bearer ${API_KEY}`,
      'Content-Type': 'application/json;charset=utf-8'
    }
  })
  const data = await res.json()
  movies.value = data.results
}

async function filterByGenre(genreId) {
  genre.value = genreId
  if (!genreId) {
    fetchPopular()
    return
  }
  const res = await fetch(`https://api.themoviedb.org/3/discover/movie?with_genres=${genreId}`, {
    headers: {
      Authorization: `Bearer ${API_KEY}`,
      'Content-Type': 'application/json;charset=utf-8'
    }
  })
  const data = await res.json()
  movies.value = data.results
}

function selectMovie(movie) {
  selectedMovie.value = movie
}

function addFavorite(movie) {
  if (!favorites.value.find(f => f.id === movie.id)) {
    favorites.value.push(movie)
    localStorage.setItem('favorites', JSON.stringify(favorites.value))
    Swal.fire({
      icon: 'success',
      title: 'Agregado a favoritos',
      text: movie.title,
      timer: 1200,
      showConfirmButton: false
    })
  } else {
    Swal.fire({
      icon: 'info',
      title: 'Ya está en favoritos',
      text: movie.title,
      timer: 1200,
      showConfirmButton: false
    })
  }
}

fetchPopular()
</script>

<template>
  <main style="max-width: 900px; margin: auto; padding: 1rem;">
    <h1>Buscador de Películas</h1>
    <SearchBar :onSearch="searchMovies" />
    <GenreFilter :apiKey="API_KEY" @filter="filterByGenre" />
    <CertificationFilter :apiKey="API_KEY" @filter="filterByCertification" />
    <MovieList :apiKey="API_KEY" v-if="!genre" @select="selectMovie" v-show="!selectedMovie" />
    <div v-else>
      <div class="movies">
        <div v-for="movie in movies" :key="movie.id" class="movie-card" @click="selectMovie(movie)">
          <img :src="'https://image.tmdb.org/t/p/w200' + movie.poster_path" alt="Poster" />
          <h3>{{ movie.title }}</h3>
          <p>{{ movie.release_date }}</p>
        </div>
      </div>
    </div>
    <MovieDetails v-if="selectedMovie" :movie="selectedMovie" @add-favorite="addFavorite" />
    <section style="margin-top:2rem;">
      <h2>Favoritos</h2>
      <div class="movies">
        <div v-for="movie in favorites" :key="movie.id" class="movie-card" @click="selectMovie(movie)">
          <img :src="'https://image.tmdb.org/t/p/w200' + movie.poster_path" alt="Poster" />
          <h3>{{ movie.title }}</h3>
          <p>{{ movie.release_date }}</p>
        </div>
      </div>
    </section>
  </main>
</template>

<style scoped>
main {
  font-family: system-ui, sans-serif;
}
.movies {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}
.movie-card {
  width: 140px;
  cursor: pointer;
}
.movie-card img {
  width: 100%;
  border-radius: 8px;
}
@media (max-width: 600px) {
  main { padding: 0.5rem; }
  .movies { gap: 0.5rem; }
  .movie-card { width: 100px; }
}
</style>
