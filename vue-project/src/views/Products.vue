<script setup>
import { ref, watch, onMounted } from 'vue'

const products = ref([])
const search = ref('')
const filtered = ref([])
const cart = ref(JSON.parse(localStorage.getItem('cart') || '[]'))

// Fetch products
onMounted(async () => {
  const res = await fetch('https://fakestoreapi.com/products')
  products.value = await res.json()
  filtered.value = products.value
})

// Watch search input
watch(search, (val) => {
  filtered.value = products.value.filter(p =>
    p.title.toLowerCase().includes(val.toLowerCase())
  )
})

// Add to cart
function addToCart(product) {
  const item = cart.value.find(i => i.id === product.id)
  if (item) {
    item.quantity++
  } else {
    cart.value.push({ ...product, quantity: 1 })
  }
  localStorage.setItem('cart', JSON.stringify(cart.value))
}
</script>

<template>
  <div class="container mt-4">
    <h2>Products</h2>

    <input
      type="text"
      class="form-control mb-3"
      placeholder="Search products..."
      v-model="search"
    />

    <div class="row">
      <div class="col-md-4 mb-3" v-for="p in filtered" :key="p.id">
        <div class="card h-100">
          <img :src="p.image" class="card-img-top" style="height:200px; object-fit:contain;">
          <div class="card-body">
            <h5 class="card-title">{{ p.title }}</h5>
            <p class="card-text">${{ p.price }}</p>
            <button class="btn btn-primary" @click="addToCart(p)">Add to Cart</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
