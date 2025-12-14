<template>
  <div>
    <!--<h1>Rick & Morty Characters</h1>-->

    <div class="filters">
      <input v-model="search" placeholder="Buscar por nombre" @input="fetchCharacters" />
      <select v-model="status" @change="fetchCharacters">
        <option value="">Estado</option>
        <option value="alive">Alive</option>
        <option value="dead">Dead</option>
        <option value="unknown">Unknown</option>
      </select>
      <select v-model="species" @change="fetchCharacters">
        <option value="">Especie</option>
        <option value="Human">Human</option>
        <option value="Alien">Alien</option>
      </select>
    </div>

    <Loader v-if="loading" />
    <CharacterList v-else :characters="characters" />

    <Pagination 
      :current-page="page" 
      :total-pages="totalPages" 
      @change-page="fetchCharacters" 
    />
  </div>
</template>

<script>
import { ref } from 'vue'
import CharacterList from '../components/CharacterList.vue'
import Pagination from '../components/Pagination.vue'
import Loader from '../components/Loader.vue'

export default {
  components: { CharacterList, Pagination, Loader },
  setup() {
    const characters = ref([])
    const page = ref(1)
    const totalPages = ref(1)
    const search = ref('')
    const status = ref('')
    const species = ref('')
    const loading = ref(false)

    const fetchCharacters = async (newPage = page.value) => {
      page.value = newPage
      loading.value = true

      let url = `https://rickandmortyapi.com/api/character?page=${page.value}`
      if(search.value) url += `&name=${search.value}`
      if(status.value) url += `&status=${status.value}`
      if(species.value) url += `&species=${species.value}`

      try {
        const res = await fetch(url)
        const data = await res.json()
        characters.value = data.results || []
        totalPages.value = data.info?.pages || 1
      } catch (err) {
        characters.value = []
        totalPages.value = 1
      } finally {
        loading.value = false
      }
    }

    fetchCharacters()

    return { characters, page, totalPages, search, status, species, fetchCharacters, loading }
  }
}
</script>

<style>
.filters {
  display:flex;
  gap:10px;
  margin-bottom:20px;
  flex-wrap: wrap;
}
.filters input, .filters select {
  padding:5px 10px;
  border-radius:5px;
  border:1px solid #ccc;
}
</style>
