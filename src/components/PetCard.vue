<script setup>
import StatusBadge from './StatusBadge.vue'
defineProps({
  id: { type: Number, required: true },
  name: { type: String, required: true },
  species: { type: String, required: true },
  ageMonths: { type: Number, required: true },
  gender: { type: String, required: true },
  isVaccinated: { type: Boolean, required: true },
  isAdopted: { type: Boolean, required: true },
  imageUrl: { type: String, required: true },
  weight: { type: Number, required: true },
  features: { type: Array, required: true }
})
</script>
<template>
  <article class="pet-card pet-grid__item" :class="{ 'pet-card_adopted': isAdopted }">
    <span v-if="isAdopted" class="pet-card__ribbon">Дома</span>
    <img class="pet-card__image" :src="imageUrl" :alt="species + ' ' + name">
    <h4 class="pet-card__title">{{ name }}</h4>
    <p class="pet-card__text">Возраст: {{ ageMonths }} мес. Пол: {{ gender }}. Вес: {{ weight }} кг. {{ features.join(', ') }}</p>
    <StatusBadge :vaccinated="isVaccinated">{{ isVaccinated ? 'Вакцинирован' : 'Не вакцинирован' }}</StatusBadge>
    <a v-if="id === 1" class="button button_primary pet-card__link" href="detail.html">Подробнее о Мурке</a>
  </article>
</template>
