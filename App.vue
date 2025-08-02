<script setup>
import { ref, onMounted } from 'vue'

const movie = ref(null)
const showCrew = ref(true)

const toggleCrew = () => {
  showCrew.value = !showCrew.value
}

onMounted(async () => {
  const res = await fetch('http://www.omdbapi.com/?i=tt3896198&apikey=d2132124')
  movie.value = await res.json()
})
const playTrailer = () => {
  alert('Play trailer clicked');
};

const likeMovie = () => {
  alert('You liked the movie!');
};

const bookmarkMovie = () => {
  alert('Bookmarked!');
};
</script>

<template>
   <div class="container">
    <div v-if="movie" class="movie-layout">
      <div class="poster">
        <img :src="movie.Poster" alt="Movie Poster" />
      </div>

      <div class="details">
        <h1 class="title">
          {{ movie.Title }} <span>({{ movie.Year }})</span>
        </h1>
        <p class="metadata">
          {{ movie.Genre }} | {{ movie.Runtime }} | Released: {{ movie.Released }}
        </p>

        <p class="plot">{{ movie.Plot }}</p>

        <div class="">
          <span class="score-circle">{{ parseInt(movie.imdbRating * 10) }}<sup>%</sup></span> User Score
        </div>

        <div class="buttons">
          <button>▶ Play Trailer</button>
          <button>👍 Like</button>
          <button>🔖 Bookmark</button>
          <button>⭐ Rate</button>
        </div>

        <p class="tagline">{{ movie.Tagline || 'Obviously' }}</p>
        <h3>Overview</h3>

        <div class="crew">
          <div class="crew-grid">
            <div><strong>{{ movie.Director }}</strong><br />Director</div>
            <div><strong>{{ movie.Writer }}</strong><br />Writer</div>
            <div><strong>{{ movie.Actors }}</strong><br />Actors</div>
          </div>
        </div>
      </div>
    </div>

    <div v-else class="loading">Loading...</div>
  </div>

</template>

<style scoped>

</style>
