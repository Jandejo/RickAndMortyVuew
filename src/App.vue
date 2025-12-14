<template>
  <div class="app">
    <h1>Rick & Morty Characters</h1>
    <Home />
  </div>
</template>

<script>
import Home from './views/Home.vue';

export default {
  components: { Home }
};
</script>

<style>
.app {
  text-align: center;
  padding: 20px;
  font-family: Arial, sans-serif;
}
</style>
