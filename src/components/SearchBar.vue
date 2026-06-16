<template>
  <q-input
    v-model="search"
    outlined
    placeholder="Buscar personaje..."
    clearable
    @update:model-value="$emit('search', search)"
  >
    <template #prepend>
      <q-icon name="search" />
    </template>
  </q-input>
</template>

<script setup lang="ts">
import { ref } from 'vue'

defineEmits(['search'])
const search = ref('')
</script>