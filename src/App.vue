<template>
  <div id="app">
    <h1>L3SOD C Class Schedule</h1>
    <Timetable />
  </div>
</template>

<script>
import Timetable from './Timetable.vue'

export default {
  name: 'App',
  components: {
    Timetable
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
  padding: 20px;
}
</style>