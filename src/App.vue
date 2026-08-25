<script setup>
import EventForm from './components/EventForm.vue'
import EventDisplay from './components/EventDisplay.vue'
</script>

<template>

  <EventForm />
  <EventDisplay :EventDisplay="{ 

    participantName: 'Maria santos', 
    studentId: '2026-015', 
    event: 'IT Week', 
    attendanceType: 'On-site', 
    email: 'maria@email.com' }" />
</template>