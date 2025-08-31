<script setup>
import { ref } from 'vue'

const name = ref('')
const email = ref('')
const message = ref('')
const errors = ref({})
const success = ref(false)

function submitForm() {
  errors.value = {}

  if (!name.value) errors.value.name = 'Name is required'
  if (!email.value) errors.value.email = 'Email is required'
  if (!message.value) errors.value.message = 'Message is required'

  if (Object.keys(errors.value).length === 0) {
    success.value = true
    name.value = email.value = message.value = ''
  }
}
</script>

<template>
  <div class="container mt-4">
    <h2>Contact Us</h2>
    <form @submit.prevent="submitForm" class="col-md-6">
      <div class="mb-3">
        <label class="form-label">Name</label>
        <input type="text" v-model="name" class="form-control">
        <div class="text-danger" v-if="errors.name">{{ errors.name }}</div>
      </div>

      <div class="mb-3">
        <label class="form-label">Email</label>
        <input type="email" v-model="email" class="form-control">
        <div class="text-danger" v-if="errors.email">{{ errors.email }}</div>
      </div>

      <div class="mb-3">
        <label class="form-label">Message</label>
        <textarea v-model="message" class="form-control"></textarea>
        <div class="text-danger" v-if="errors.message">{{ errors.message }}</div>
      </div>

      <button class="btn btn-primary">Submit</button>
    </form>

    <div v-if="success" class="alert alert-success mt-3">
      Thank you for contacting us!
    </div>
  </div>
</template>
