<script setup>
import {computed} from "vue";
import IconCloud from "../icons/weather/IconCloud.vue";
import IconRain from "../icons/weather/IconRain.vue";
import IconSun from "../icons/weather/IconSun.vue";

const {data, activeIndex = 0, city, isLoading} = defineProps({
  data: Object,
  activeIndex: Number,
  city: String,
  isLoading: Boolean
})

const options = {
  day: 'numeric',
  month: 'long',
  year: 'numeric'
};

const state = computed(() => {
  if (!data) {
    return null;
  }
  return {
      weekday: new Date(data.forecast?.forecastday[activeIndex].date).toLocaleDateString('ru-Ru', {weekday: 'long'}),
      date: new Date(data.forecast?.forecastday[activeIndex].date).toLocaleDateString('ru-RU', options),
      code: data.forecast?.forecastday[activeIndex].day.condition.code,
      temp: data.forecast?.forecastday[activeIndex].day.maxtemp_c,
      text: data.forecast?.forecastday[activeIndex].day.condition.text,
    }
})

</script>

<template>
  <div class="pane-left">
    <div v-if="isLoading">Загружаем погоду...</div>
    <div v-else-if="state" class="pane-left__content">
      <div class="pane-left__top">
        <span class="pane-left__top-title">{{ state.weekday }}</span>
        <span class="pane-left__top-text">{{ state.date }}</span>
        <div class="pane-left__top-text"><img class="pane-left__top-icon" src="/src/assets/location.svg" alt="location"/>{{
            city
          }}
        </div>
      </div>
      <div class="pane-left__bottom">
        <div class="pane-left__bottom-icon">
          <IconSun v-if="state.code <= 1003" size="95"/>
          <IconCloud v-if="state.code >= 1006 && state.code < 1063" size="95"/>
          <IconRain v-if="state.code >= 1063" size="95"/>
        </div>
        <span class="pane-left__bottom-temp">{{ state.temp + "°C" }}</span>
        <span class="pane-left__bottom-text">{{ state.text }}</span>
      </div>
    </div>
  </div>

</template>

<style scoped>
.pane-left {
  padding: 32px 48px;
  display: flex;
  flex-direction: column;
  gap: 200px;
  background-image: url("/public/bg.png");
  width: 493px;
  height: 666px;
  color: white;
}

.pane-left__content {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  height: 100%;
}

.pane-left__top {
  display: flex;
  flex-direction: column;
}

.pane-left__top-title {
  font-size: 37px;
  font-weight: bold;
  margin-bottom: 14px;
}

.pane-left__top-text {
  display: flex;
  align-items: center;
  font-size: 22px;
  font-weight: lighter;
}

.pane-left__top-text:not(:last-child) {
  margin-bottom: 13px;
}

.pane-left__top-text:last-child {
  font-size: 20px;
}

.pane-left__top-icon {
  width: 27px;
  height: 27px;
  margin-right: 8px;
}

.pane-left__bottom {
  display: flex;
  flex-direction: column;
}
.pane-left__bottom-icon {
  margin-left: 21px;
  margin-bottom: 22px;
}
.pane-left__bottom-temp {
  font-size: 50px;
  font-weight: bold;
  margin-top: 9px;
  margin-bottom: 12px;
}

.pane-left__bottom-text {
  font-size: 30px;
  font-weight: bold;
}
</style>