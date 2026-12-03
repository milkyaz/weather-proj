<script setup>
import {onMounted, provide, ref, watch} from "vue";
import PaneRight from "./components/PaneRight.vue";
import {provideCity} from "./constants.js";

const API_ENDPOINT = 'https://api.weatherapi.com/v1';
const savedCity = ref('Moscow');
const data = ref();
const error = ref();
const activeIndex = ref(0);
let city = ref('Moscow');

provide(provideCity, city);

watch(city, () => {
  getCity(city.value);
})

onMounted(() => {
  getCity(city.value);
})

async function getCity(city) {
  savedCity.value = city;
  const params = new URLSearchParams({
    q: city,
    lang: 'ru',
    key: '3416e0548f3f4e1185f63806262710',
    days: 3
  })
  const res = await fetch(`${API_ENDPOINT}/forecast.json?${params.toString()}`);
  if (res.status !== 200) {
    error.value = await res.json();
    data.value = null;
    return;
  }
  error.value = null;
  data.value = await res.json();
}
</script>

<template>
  <main class="main">
    <div class="left"></div>
    <PaneRight :error :data :active-index='activeIndex' @select-index="(i) => (activeIndex = i)"/>
  </main>

</template>
<style scoped>
.main {
  display: flex;
  flex-direction: row;
  align-items: center;
}

.left {
  background-image: url("/public/bg.png");
  width: 493px;
  height: 666px;
}

</style>