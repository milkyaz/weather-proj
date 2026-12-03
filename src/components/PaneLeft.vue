<script setup>
import {computed} from "vue";
import IconCloud from "../icons/weather/IconCloud.vue";
import IconRain from "../icons/weather/IconRain.vue";
import IconSun from "../icons/weather/IconSun.vue";

const {data, activeIndex = 0, city} = defineProps({
  data: Object,
  activeIndex: Number,
  city: String
})

const options = {
  day: 'numeric',
  month: 'long',
  year: 'numeric'
};

const state = computed(() => {
  if (!data) {
    return []
  }
  return [
    {
      weekday: new Date(data.forecast?.forecastday[activeIndex].date).toLocaleDateString('ru-Ru', {weekday: 'long'}),
      date: new Date(data.forecast?.forecastday[activeIndex].date).toLocaleDateString('ru-RU', options),
      code: data.forecast?.forecastday[activeIndex].day.condition.code,
      temp: data.forecast?.forecastday[activeIndex].day.maxtemp_c,
      text: data.forecast?.forecastday[activeIndex].day.condition.text,
    }
  ]
})

</script>

<template>
  <div class="pane-left" v-for="item in state">
    <!--    <span>{{data.current.condition.text}}</span>-->
    <div class="pane-left__top">
      <span class="pane-left__top-title">{{ item.weekday }}</span>
      <span class="pane-left__top-text">{{ item.date }}</span>
      <div class="pane-left__top-text"><img class="pane-left__top-icon" src="/src/assets/location.svg" alt="location"/>{{
          city
        }}
      </div>
    </div>
    <div class="pane-left__bottom">
      <div class="pane-left__bottom-icon">
        <IconSun v-if="item.code <= 1003" size="95"/>
        <IconCloud v-if="item.code >= 1006 && item.code < 1063" size="95"/>
        <IconRain v-if="item.code >= 1063" size="95"/>
      </div>
      <span class="pane-left__bottom-temp">{{ item.temp + "°C" }}</span>
      <span class="pane-left__bottom-text">{{ item.text }}</span>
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