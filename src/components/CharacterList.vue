<template>
  <div class="row q-gutter-md justify-center">
    <CharacterCard
      v-for="character in characters"
      :key="character.id"
      :character="character"
    />
  </div>
</template>

<script setup lang="ts">
import CharacterCard from './CharacterCard.vue'

interface Character {
  id: number
  name: string
  image: string
  race: string
}

defineProps<{ characters: Character[] }>()
</script>