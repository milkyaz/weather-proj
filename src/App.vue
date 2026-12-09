<script setup>
import {onBeforeMount, provide, ref, watch} from "vue";
import PaneRight from "./components/PaneRight.vue";
import {provideCity} from "./constants.js";
import PaneLeft from "./components/PaneLeft.vue";

const API_ENDPOINT = 'https://api.weatherapi.com/v1';
const savedCity = ref('Moscow');
const data = ref();
const error = ref();
const activeIndex = ref(0);
let city = ref('Moscow');
const isLoading = ref(false);

provide(provideCity, city);

watch(city, () => {
  getCity(city.value);
})

onBeforeMount(() => {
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
  isLoading.value = true;
  try {
    const res = await fetch(`${API_ENDPOINT}/forecast.json?${params.toString()}`);
    if (res.status !== 200) {
      error.value = await res.json();
      data.value = null;
      return;
    }
    error.value = null;
    data.value = await res.json();
  } catch (e) {
    error.value = `Проверьте подключение к интернету и попробуйте ещё раз.`;
    data.value = null;
  } finally {
    isLoading.value = false;
  }

}

function handleIndex(i) {
  activeIndex.value = i
}
</script>

<template>
  <main class="main">
    <PaneLeft :data :is-loading :active-index="activeIndex" :city/>
    <PaneRight :error :data :active-index='activeIndex' @select-index="handleIndex"/>
  </main>

</template>
<style scoped>
.main {
  display: flex;
  flex-direction: row;
  align-items: center;
}

</style>