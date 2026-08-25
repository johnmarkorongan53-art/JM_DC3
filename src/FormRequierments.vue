<template>
    <div>
        <h2>Log In Form</h2>
        <form @submit.prevent="submitForm">
        <input type="email" v-model="email"
        placeholder="email" required/>
        <input type="password" v-model="password"
        placeholder="password" required/>
        <button type="submit">Log In</button>

        <h3>Enter Information</h3>
        <p>email: {{ email }}</p>
        <p>password: {{ password }}</p>
        <p>submit: {{ submit }}</p>
        
        </form>
        </div>
        </template>

<script setup>
import { ref } from 'vue'
    
const email = ref('')
const password = ref('')
const submit = ref ('')

</script>