<template>
  <div>
    <Timetable />
  </div>
</template>

<script>
// 1. Import the Timetable component we made
import Timetable from './components/Timetable.vue'

export default {
  // 2. Register it so we can use it in the template above
  components: {
    Timetable
  }
}
</script>

<style>
/* Basic page styles */
body {
  font-family: Arial, sans-serif;
  background-color: #f0f4f8;
  margin: 0;
  padding: 20px;
}
</style>
