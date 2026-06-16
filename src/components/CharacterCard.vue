<template>
  <q-card class="character-card">
    <q-img :src="character.image" :alt="character.name" />
    <q-card-section>
      <div class="text-h6">{{ character.name }}</div>
      <div class="text-caption text-grey">{{ character.race }}</div>
    </q-card-section>
  </q-card>
</template>

<script setup lang="ts">
interface Character {
  id: number
  name: string
  image: string
  race: string
}

defineProps<{ character: Character }>()
</script>

<style scoped>
.character-card { width: 200px; cursor: pointer; transition: transform 0.2s; }
.character-card:hover { transform: scale(1.05); }
</style>