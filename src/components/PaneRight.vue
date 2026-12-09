<script setup>

import Error from "./Error.vue";
import State from "./State.vue";
import CitySelect from "./CitySelect.vue";
import DayCard from "./DayCard.vue";
import {computed} from "vue";

const {data, error, activeIndex} = defineProps({
  data: Object,
  error: [Object, String],
  activeIndex: Number
})
const errorMap = new Map([[1006, 'Указанный город не найден']])
const emit = defineEmits(['select-index', 'select-city']);

const statData = computed(() => {
  if (!data) {
    return [];
  }
  return [
    {
      label: 'Влажность',
      stat: data.current.humidity + '%'
    },
    {
      label: 'Осадки',
      stat: data.current.chance_of_rain + '%'
    },
    {
      label: 'Ветер',
      stat: data.current.wind_kph + 'м/ч'
    },

  ]
})

const errorDisplay = computed(() => {
  if (typeof error === 'string') {
    return error;
  }

  return errorMap.get(error?.error?.code)
      ?? 'Не удалось получить данные о погоде. Попробуйте позже.';
})

</script>

<template>
  <div class="right">
    <Error v-if="error" :error="errorDisplay"/>
    <div v-if="data" class="stat">
      <div class="stat-list">
        <State v-for="item in statData" v-bind="item" :key="item.label"/>
      </div>
      <div class="day-card__list">
        <DayCard v-for="(item, i) in data.forecast?.forecastday"
                 :key="item.date"
                 :weather-code="item.day.condition.code"
                 :temp="item.day.maxtemp_c"
                 :date="new Date(item.date)"
                 :is-active="activeIndex == i"
                 @click="() => emit('select-index', i)"
        />
      </div>
    </div>
    <CitySelect />
  </div>
</template>

<style scoped>
.right {
  display: flex;
  flex-direction: column;
  justify-content: center;
  color: white;
  background-color: #222831;
  height: 623px;
  padding: 30px 80px;
  border-top-right-radius: 20px;
  border-bottom-right-radius: 20px;
}

.day-card__list {
  display: flex;
  gap: 1px;
}

.stat {
  display: flex;
  flex-direction: column;
  gap: 80px;
  margin-bottom: 70px;
}

.stat-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}
</style>