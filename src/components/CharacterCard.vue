<template>
  <div>
    <div class="card" @click="open = true">
      <img :src="character.image" :alt="character.name" />
      <h3>{{ character.name }}</h3>
      <p>{{ character.species }} - {{ character.status }}</p>
    </div>

    <!-- Modal -->
    <div v-if="open" class="modal-overlay">
      <div class="modal">
        <button class="close" @click="open = false">✖</button>
        <img :src="character.image" />
        <h2>{{ character.name }}</h2>
        <p><strong>Status:</strong> {{ character.status }}</p>
        <p><strong>Species:</strong> {{ character.species }}</p>
        <p><strong>Gender:</strong> {{ character.gender }}</p>
        <p><strong>Origin:</strong> {{ character.origin.name }}</p>
        <p><strong>Location:</strong> {{ character.location.name }}</p>
      </div>
    </div>
  </div>
</template>

<script>
import { ref } from 'vue'
export default {
  props: { character: Object },
  setup() {
    const open = ref(false)
    return { open }
  }
}
</script>

<style>
.card {
  border: 1px solid #ccc;
  border-radius: 10px;
  padding: 10px;
  width: 160px;
  text-align: center;
  margin: 10px;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}
.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 15px rgba(0,0,0,0.2);
}
.card img {
  width: 100%;
  border-radius: 10px;
}

/* Modal */
.modal-overlay {
  position: fixed;
  top:0; left:0; right:0; bottom:0;
  background: rgba(0,0,0,0.5);
  display:flex;
  justify-content:center;
  align-items:center;
  z-index: 1000;
}
.modal {
  background: #fff;
  padding: 20px;
  border-radius: 10px;
  width: 300px;
  max-width: 90%;
  position: relative;
}
.modal img {
  width: 100%;
  border-radius: 10px;
  margin-bottom: 10px;
}
.close {
  position: absolute;
  top: 5px;
  right: 10px;
  background: transparent;
  border: none;
  font-size: 18px;
  cursor: pointer;
}
</style>
