<script setup>
import {computed} from "vue";

const { data, activeIndex = 0, city } = defineProps({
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
    }
  ]
})


console.log(city)

</script>

<template>
  <div class="pane-left" v-for="item in state">
    <!--    <span>{{data.current.condition.text}}</span>-->
    <div class="pane-left__top">
      <span class="pane-left__top-title">{{ item.weekday }}</span>
      <span class="pane-left__top--text">{{ item.date }}</span>
      <div class="pane-left__top--text"><img class="pane-left__top-icon" src="/src/assets/location.svg" alt="location"/>{{
          city
        }}
      </div>
    </div>
  </div>

</template>

<style scoped>
.pane-left {
  padding: 32px 48px;
  display: flex;
  flex-direction: column;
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

.pane-left__top--text {
  display: flex;
  align-items: center;
  font-size: 22px;
  font-weight: lighter;
}

.pane-left__top--text:not(:last-child) {
  margin-bottom: 13px;
}

.pane-left__top--text:last-child {
  font-size: 20px;
}

.pane-left__top-icon {
  width: 27px;
  height: 27px;
  margin-right: 8px;
}
</style>