<script setup>
import { ref } from 'vue'

const fname = ref('')
const lname = ref('')
const mI = ref('')
const email = ref('')
const address = ref('')
const birthdate = ref('')
const shortDescription = ref('')
const course = ref('')
</script>

<template>
    <h1>Registration Form</h1>
    <form @submit.prevent="submitForm">
        <input type="text" v-model="fname"
        placeholder="First Name" required/>
        <input type="text" v-model="lname"
        placeholder="Last Name" required/>
        <input type="text" v-model="mI"
        placeholder="Middle Initial" required/>
        <input type="email" v-model="email"
        placeholder="Email" required/>
        <input type="text" v-model="address"
        placeholder="Address" required/>
        <input type="date" v-model="birthdate"
        placeholder="Birthdate" required>
        <input type="text" v-model="shortDescription"
        placeholder="Short Description" required/>
        <input type="text" v-model="course"
        placeholder="Course" required/>
        <button type="submit">Register</button>
    </form>
</template>
