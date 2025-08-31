<script setup>
import { ref, computed } from 'vue'

const cart = ref(JSON.parse(localStorage.getItem('cart') || '[]'))

function increase(item) {
  item.quantity++
  save()
}
function decrease(item) {
  if (item.quantity > 1) item.quantity--
  save()
}
function remove(item) {
  cart.value = cart.value.filter(i => i.id !== item.id)
  save()
}
function save() {
  localStorage.setItem('cart', JSON.stringify(cart.value))
}

const total = computed(() =>
  cart.value.reduce((sum, item) => sum + item.price * item.quantity, 0).toFixed(2)
)
</script>

<template>
  <div class="container mt-4">
    <h2>Your Cart</h2>
    <table class="table" v-if="cart.length">
      <thead>
        <tr>
          <th>Name</th><th>Price</th><th>Quantity</th><th>Action</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="item in cart" :key="item.id">
          <td>{{ item.title }}</td>
          <td>${{ item.price }}</td>
          <td>
            <button class="btn btn-sm btn-secondary" @click="decrease(item)">-</button>
            {{ item.quantity }}
            <button class="btn btn-sm btn-secondary" @click="increase(item)">+</button>
          </td>
          <td>
            <button class="btn btn-sm btn-danger" @click="remove(item)">Remove</button>
          </td>
        </tr>
      </tbody>
    </table>

    <div v-else class="alert alert-info">Your cart is empty</div>

    <h4 v-if="cart.length">Total: ${{ total }}</h4>
  </div>
</template>
