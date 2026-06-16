<template>
  <q-page class="q-pa-md">
    <SearchBar class="q-mb-lg" @search="filterCharacters" />
    <CharacterList :characters="filtered" />
  </q-page>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import axios from 'axios'
import SearchBar from '../components/SearchBar.vue'
import CharacterList from '../components/CharacterList.vue'

interface Character {
  id: number
  name: string
  image: string
  race: string
}

const characters = ref<Character[]>([])
const filtered = ref<Character[]>([])

onMounted(async () => {
  const res = await axios.get('https://dragonball-api.com/api/characters?limit=58')
  characters.value = res.data.items
  filtered.value = res.data.items
})

function filterCharacters(query: string) {
  if (!query) {
    filtered.value = characters.value
  } else {
    filtered.value = characters.value.filter(c =>
      c.name.toLowerCase().includes(query.toLowerCase())
    )
  }
}
</script>