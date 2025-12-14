<template>
  <div class="pagination">
    <button @click="firstPage" :disabled="currentPage === 1">Primera</button>
    <button @click="prevPage" :disabled="currentPage === 1">Prev</button>
    <span>Página {{ currentPage }} de {{ totalPages }}</span>
    <button @click="nextPage" :disabled="currentPage === totalPages">Next</button>
    <button @click="lastPage" :disabled="currentPage === totalPages">Última</button>
  </div>
</template>

<script>
export default {
  props: {
    currentPage: { type: Number, required: true },
    totalPages: { type: Number, required: true }
  },
  emits: ['change-page'],
  methods: {
    prevPage() {
      if (this.currentPage > 1) this.$emit('change-page', this.currentPage - 1)
    },
    nextPage() {
      if (this.currentPage < this.totalPages) this.$emit('change-page', this.currentPage + 1)
    },
    firstPage() {
      if (this.currentPage > 1) this.$emit('change-page', 1)
    },
    lastPage() {
      if (this.currentPage < this.totalPages) this.$emit('change-page', this.totalPages)
    }
  }
}
</script>

<style>
.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 8px;
  margin: 20px 0;
  flex-wrap: wrap;
}
button {
  padding: 6px 12px;
  border: 1px solid #333;
  border-radius: 5px;
  background-color: #fff;
  cursor: pointer;
  transition: background 0.2s, color 0.2s;
}
button:hover:not(:disabled) {
  background-color: #333;
  color: #fff;
}
button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}
span {
  font-weight: bold;
  margin: 0 10px;
}
</style>
