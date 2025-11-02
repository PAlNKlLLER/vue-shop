<template>
  <div class="catalog">
    <aside class="brands">
      <h3>Бренды</h3>
      <ul>
        <li
          v-for="brand in brands"
          :key="brand"
          :class="{ active: selectedBrand === brand }"
          @click="selectBrand(brand)"
        >
          {{ brand }}
        </li>
      </ul>
    </aside>
    <section class="products">
      <h3>Товары</h3>
      <p v-if="filteredProducts.length === 0">Товаров не найдено.</p>
      <div class="grid">
        <div
          v-for="product in filteredProducts"
          :key="product.id"
          class="card"
        >
          <h4>{{ product.name }}</h4>
          <p>Бренд: {{ product.brand }}</p>
          <p>Цена: {{ product.price }} Р</p>
          <button @click="addToCart(product)">Добавить в корзину</button>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import productsData from '../assets/products.json'
import brandsData from '../assets/brands.json'
import { addToCart } from '../store'

const products = ref(productsData || [])
const brands = ref(brandsData || [])
const selectedBrand = ref('Все')

if (!brands.value.includes('Все')) {
  brands.value = ['Все', ...brands.value]
}

const filteredProducts = computed(() => {
  if (selectedBrand.value === 'Все') return products.value
  return products.value.filter(p => p.brand === selectedBrand.value)
})

function selectBrand(brand) {
  selectedBrand.value = brand
}
</script>


<style scoped>
.catalog {
  display: flex;
  gap: 20px;
  padding: 10px 0;
}

.brands {
  width: 200px;
}

.brands ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.brands li {
  padding: 8px 10px;
  cursor: pointer;
  border-radius: 6px;
  margin-bottom: 6px;
  background: #fafafa;
  border: 1px solid #eee;
}

.brands li.active {
  background: #42b983;
  color: #fff;
}

.products {
  flex: 1;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 15px;
  margin-top: 10px;
}

.card {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 10px;
  text-align: center;
  background: #fff;
}

button {
  margin-top: 10px;
  background: #42b983;
  color: #fff;
  border: none;
  padding: 6px 10px;
  border-radius: 5px;
  cursor: pointer;
}

@media (max-width: 500px) {
  .catalog {
    display: block;
  }
  .brands {
    width: 100%;
    margin-bottom: 20px;
  }
}
</style>
