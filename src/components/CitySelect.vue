<script setup>
import BaseButton from "./BaseButton.vue";
import {inject, ref} from "vue";
import BaseInput from "./BaseInput.vue";
import {provideCity} from "../constants.js";

let isEdited = ref(false);
const city = inject(provideCity);
const inputValue = ref(city.value);

function select() {
  isEdited.value = false;
  city.value = inputValue.value;
}

function edit() {
  isEdited.value = true;
}
</script>

<template>
  <div class="city-select">
    <div v-if="!isEdited">
      <BaseButton @click="edit">
        <img src="../assets/location.svg" alt="location">
        Изменить город
      </BaseButton>
    </div>
    <div v-if="isEdited" class="city-select__form">
      <BaseInput
          placeholder="Введите город"
          @keyup.enter="select"
          v-model="inputValue"
          v-focus
      />
      <BaseButton @click="select">Сохранить</BaseButton>
    </div>
  </div>
</template>

<style scoped>
.city-select {
  width: 420px;
}

.city-select__form {
  display: flex;
  gap: 12px;

}

</style>