<script setup>

defineProps({
  request: Object
})

</script>

<template>

  <h2>Book Request Display</h2>

  <h3>Name: {{ request.name }}</h3>

  <h3>Student ID: {{ request.studentId }}</h3>

  <h3>Email: {{ request.email }}</h3>

  <h3>Category: {{ request.category }}</h3>

  <h3>Request Type: {{ request.requestType }}</h3>

  <h3>
    Confirmation:
    {{ request.confirmation ? 'Confirmed' : 'Not Confirmed' }}
  </h3>

  <h3>Reason: {{ request.reason }}</h3>

</template>