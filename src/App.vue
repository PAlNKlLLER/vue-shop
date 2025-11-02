<script setup>
import { RouterLink, RouterView } from 'vue-router'
import { cartCount } from './store' // 👈 общий счётчик корзины
</script>

<template>
  <header class="header">
    <h2>Vue Shop</h2>
    <nav>
      <RouterLink to="/">Каталог</RouterLink>
      <RouterLink to="/cart">
        🛒 Корзина <span v-if="cartCount">({{ cartCount }})</span>
      </RouterLink>
    </nav>
  </header>

  <RouterView />
</template>

<style scoped>
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #f5f5f5;
  padding: 10px 20px;
  border-bottom: 1px solid #ddd;
}
nav a {
  margin-left: 20px;
  text-decoration: none;
  color: #333;
}
</style>
