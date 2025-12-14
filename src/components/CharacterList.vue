<template>
  <div class="character-list">
    <div v-for="char in characters" :key="char.id" class="card">
      <img :src="char.image" :alt="char.name" />
      <h3>{{ char.name }}</h3>
      <p>{{ char.species }} - {{ char.status }}</p>
    </div>
  </div>
</template>

<script>
export default {
  props: { characters: Array }
};
</script>

<style>
.character-list {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 20px;
}
.card {
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 10px;
  width: 150px;
  text-align: center;
}
.card img {
  width: 100%;
  border-radius: 8px;
}
</style>
