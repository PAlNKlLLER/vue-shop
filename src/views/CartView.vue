<template>
  <div class="cart">
    <h1>Корзина</h1>
    <div v-if="cartItems.length === 0" class="empty">
      Ваша корзина пуста
    </div>
    <table v-else>
      <thead>
        <tr>
          <th>Товар</th>
          <th>Бренд</th>
          <th>Цена</th>
          <th>Количество</th>
          <th>Сумма</th>
          <th></th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="item in cartItems" :key="item.id">
          <td>{{ item.name }}</td>
          <td>{{ item.brand }}</td>
          <td>{{ item.price }} Р</td>
          <td>
            <input
              type="number"
              v-model.number="item.quantity"
              min="1"
            />
          </td>
          <td>{{ (item.price * item.quantity).toFixed(2) }} Р</td>
          <td>
            <button @click="removeItem(item.id)">Удалить</button>
          </td>
        </tr>
      </tbody>
    </table>
    <div v-if="cartItems.length" class="total">
      <p>Всего товаров: {{ cartCount }}</p>
      <p>Общая сумма: <strong>{{ cartTotal.toFixed(2) }} Р</strong></p>
    </div>
  </div>
</template>

<script setup>
import { cartItems, cartCount, cartTotal } from '../store'

function removeItem(id) {
  const index = cartItems.value.findIndex(p => p.id === id)
  if (index !== -1) cartItems.value.splice(index, 1)
}
</script>

<style scoped>
.cart {
  padding: 20px;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 10px;
}

th, td {
  border: 1px solid #ddd;
  padding: 8px;
  text-align: center;
}

input[type="number"] {
  width: 60px;
  text-align: center;
}

button {
  background: #42b983;
  border: none;
  color: white;
  padding: 4px 8px;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background: #369f70;
}

.empty {
  padding: 30px;
  text-align: center;
  color: #666;
}

.total {
  margin-top: 15px;
  font-size: 1.1rem;
}
</style>
