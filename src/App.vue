<script setup lang="ts"></script>

<template>
  <div class="w-4/5 h-screen mx-auto bg-white rounded-xl shadow-xl mt-14">
    <header class="flex justify-between items-center border-b border-gray-200 py-4 px-8">
      <a href="/" class="flex items-center gap-3">
        <img src="./assets/images/logo.png" alt="Logo" width="60" height="60" />
        <div class="flex flex-col">
          <span class="text-2xl font-bold">React Skeakers</span>
          <span class="text-sm text-gray-500">Магазин лучших кроссовок</span>
        </div>
      </a>
      <ul class="flex items-center gap-8">
        <li>
          <a href="/" class="flex items-center gap-2">
            <img src="./assets/images/cart.svg" alt="" />
            <span> 1025 руб.</span>
          </a>
        </li>
        <li>
          <a href="/" class="flex items-center gap-2">
            <img src="./assets/images/heart.svg" alt="" />
            <span>Закладки</span>
          </a>
        </li>
        <li>
          <a href="/" class="flex items-center gap-2">
            <img src="./assets/images/profile.svg" alt="" />
            <span>Профиль</span>
          </a>
        </li>
      </ul>
    </header>
    <h1>Vue Sneakers</h1>
  </div>
</template>
