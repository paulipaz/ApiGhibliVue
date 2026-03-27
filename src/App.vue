<template>
  <div class="main-wrapper">
    <h1 class="fw-bold mb-4 text-center">Studio Ghibli</h1>
    
    <div class="main-card shadow-lg p-4 text-center">
      <p class="text-muted mb-4">¿Qué vemos hoy?</p>
      
      <MovieSearch @movie-found="updateMovie" />
    </div>

    <div v-if="selectedMovie" id="display-area" class="animate-fade-in">
      <div class="movie-item">
        <img :src="selectedMovie.image" class="poster-img" @error="handleImageError">
        <div class="mt-3 text-center">
          <h4 class="fw-bold mb-1">{{ selectedMovie.title }}</h4>
          <p class="text-muted small">{{ selectedMovie.director }} | {{ selectedMovie.release_date }}</p>
          <p class="mt-2 text-secondary" style="font-size:0.9rem">{{ selectedMovie.description }}</p>
          <span class="score-badge">⭐ Score: {{ selectedMovie.rt_score }}</span>
        </div>
      </div>
    </div>

    <div v-if="isLoading" class="mt-4 text-center">
      <div class="spinner-border text-info"></div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import MovieSearch from './components/MovieSearch.vue';

const selectedMovie = ref(null);
const isLoading = ref(false);

const updateMovie = (movie) => {
  selectedMovie.value = movie;
};

const handleImageError = (e) => {
  e.target.src = 'https://via.placeholder.com';
};
</script>

<style>
body {
    font-family: 'Poppins', sans-serif;
    background-color: #f0f4f8;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    margin: 0;
}
.main-wrapper { width: 100%; max-width: 450px; }
.main-card { background: white; border-radius: 24px; }
#display-area {
    margin-top: 20px;
    background: white;
    border-radius: 20px;
    padding: 20px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.08);
}
.movie-item { display: flex; flex-direction: column; align-items: center; gap: 15px; }
.poster-img { width: 180px; height: 260px; object-fit: cover; border-radius: 15px; }
.score-badge { background: #fff3cd; color: #856404; padding: 5px 15px; border-radius: 20px; font-weight: bold; }
.animate-fade-in { animation: fadeIn 0.5s ease-in; }
@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
</style>
