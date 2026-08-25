<template>
  <div class="form-container">
    <h2>College Event Registration Form</h2>

    <form @submit.prevent="submitForm">
      <label>Participant Name:</label>
      <input type="text" v-model="participantName" />

      <label>Student ID:</label>
      <input type="text" v-model="studentId" />

      <label>Event:</label>
      <select v-model="event">
        <option value="">Select Event</option>
        <option value="IT Week">IT Week</option>
        <option value="Technology Summit">Technology Summit</option>
        <option value="Student Leadership Seminar">
          Student Leadership Seminar
        </option>
      </select>

      <label>Attendance Type:</label>

      <div>
        <input
          type="radio"
          value="On-site"
          v-model="attendanceType"
        />
        On-site

        <input
          type="radio"
          value="Online"
          v-model="attendanceType"
        />
        Online
      </div>

      <label>Email:</label>
      <input type="email" v-model="email" />

      <button type="submit">Register for Event</button>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['event-submitted'])

const participantName = ref('')
const studentId = ref('')
const event = ref('')
const attendanceType = ref('')
const email = ref('')

const submitForm = () => {
  emit('event-submitted', {
    participantName: participantName.value,
    studentId: studentId.value,
    event: event.value,
    attendanceType: attendanceType.value,
    email: email.value
  })
  </script>
}