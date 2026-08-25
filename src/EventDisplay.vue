<script setup>  
import { ref } from 'vue';
const props = defineProps({
  EventDisplay: {
    type: Object,

  }
});
const EventDisplay = ref(props.EventDisplay);


</script>

<template>
  <div class="enrollment-display">
    <h2>Event Registration</h2>
<p><strong>Participant Name:</strong> {{ EventDisplay.participantName }}</p>
    <p><strong>Student ID:</strong> {{ EventDisplay.studentId }}</p>
    <p><strong>Event:</strong> {{ EventDisplay.event }}</p>
    <p><strong>Attendance Type:</strong> {{ EventDisplay.attendanceType }}</p>
    <p><strong>Email:</strong> {{ EventDisplay.email }}</p>
  </div>
</template>