<script setup>
import PetCard from './PetCard.vue'
defineProps({ items: { type: Array, required: true } })
</script>
<template>
  <div class="pet-grid category__grid">
    <PetCard v-for="pet in items" :key="pet.id" v-bind="pet" />
  </div>
</template>
