<template>
    <div class="d-flex flex-column gap-3">
        <select v-model="selectedId" class="form-select custom-select">
            <option value="" disabled selected>Selecciona una película...</option>
            <option v-for="movie in movieCache" :key="movie.id" :value="movie.id">
        {{ movie.title }}
        </option>
    </select>

    <button 
        @click="handleSearch" 
        class="btn-ghibli-large"
        :disabled="!selectedId || isError"
    >
        🔍 Buscar Película
    </button>

    <div v-if="isError" class="alert alert-danger mt-2 small">
        No se pudo conectar con el mundo Ghibli.
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted, defineEmits } from 'vue';

const emit = defineEmits(['movie-found']);
const movieCache = ref([]);
const selectedId = ref('');
const isError = ref(false);

onMounted(async () => {
    try {
        const res = await fetch("https://ghibliapi.vercel.app/films");
        if (!res.ok) throw new Error();
        movieCache.value = await res.json();
    } catch (e) {
        isError.value = true;
        console.error("Error de conexión:", e);
    }
});

const handleSearch = () => {
    const movie = movieCache.value.find(m => m.id === selectedId.value);
    if (movie) {
        emit('movie-found', movie);
    }
};
</script>

<style scoped>
.custom-select {
    border-radius: 12px;
    padding: 10px;
    border: 2px solid #f0f4f8;
}

.btn-ghibli-large {
    background-color: #55badb;
    color: white;
    border: none;
    padding: 18px;
    border-radius: 50px;
    font-weight: 600;
    font-size: 1.1rem;
    width: 100%;
    transition: 0.3s;
    box-shadow: 0 4px 15px rgba(85, 186, 219, 0.3);
    cursor: pointer;
}

.btn-ghibli-large:hover:not(:disabled) {
    background-color: #3e9cb8;
    transform: translateY(-3px);
    box-shadow: 0 6px 20px rgba(85, 186, 219, 0.4);
}

.btn-ghibli-large:disabled {
    background-color: #ccc;
    cursor: not-allowed;
    box-shadow: none;
}
</style>
