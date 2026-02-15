<script setup lang="ts">
import AppHeader from './components/AppHeader.vue'
</script>

<template>
  <div class="w-4/5 mx-auto bg-white rounded-xl shadow-xl mt-14 mb-20">
    <AppHeader />
    <h1 class="text-3xl font-bold pt-8 pl-8">Все кроссовки</h1>
    <div class="grid grid-cols-4 gap-4 p-8">
      <div class="border border-gray-200 rounded-4xl p-6 relative flex flex-col gap-4">
        <img
          src="./assets/images/like-2.svg"
          alt=""
          class="absolute top-6 left-6"
          width="32"
          height="32"
        />
        <img src="./assets/images/sneakers/sneakers-1.jpg" alt="" />
        <p class="text-lg">Мужские Кроссовки Nike Blazer Mid Suede</p>
        <div class="flex justify-between">
          <div class="flex flex-col">
            <span class="text-sm text-gray-500 uppercase">Цена:</span>
            <span class="text-lg font-bold">12 999 руб.</span>
          </div>
          <img src="./assets/images/checked.svg" alt="" width="32" height="32" />
        </div>
      </div>
    </div>
  </div>
</template>
