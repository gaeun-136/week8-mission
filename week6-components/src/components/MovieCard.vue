<script setup>
defineProps({
  movie: { type: Object, required: true }
});
</script>

<template>
  <div class="card">
    <div class="poster-area">
      <img :src="movie.poster" :alt="movie.title" class="poster" />

      <span v-if="movie.rating >= 9.5" class="recommend best">강력 추천</span>
      <span v-else-if="movie.rating >= 9.2" class="recommend soso">soso</span>
      <span v-else class="recommend poor">글쎄</span>
    </div>

    <div class="content-area">
      <div class="badge-area">
        <span v-if="movie.isHot" class="badge hot">HOT</span>
        <span v-if="movie.isNew" class="badge new">NEW</span>
      </div>

      <h3>{{ movie.title }}</h3>
      <p class="rating">평점: ⭐{{ movie.rating }}</p>

      <div class="tags">
        <span v-for="(tag, index) in movie.tags" :key="index" class="tag-item">
          #{{ tag }}
        </span>
      </div>
    </div>
  </div>
</template>