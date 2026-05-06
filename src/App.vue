<script setup>
import { ref, computed } from 'vue'

const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday']
const selectedDay = ref('Monday')

const timetable = {
  Monday: [
    { time: '08:00', subject: 'Math' },
    { time: '09:00', subject: 'English' },
    { time: '10:00', subject: 'Break' },
    { time: '10:30', subject: 'DIT' },
    { time: '12:00', subject: 'Lunch' },
    { time: '13:00', subject: 'Math' },
    { time: '14:00', subject: 'GD' }
  ],
  Tuesday: [
    { time: '08:00', subject: 'DIT' },
    { time: '09:00', subject: 'DIT' },
    { time: '10:00', subject: 'Break' },
    { time: '10:30', subject: 'CL' },
    { time: '12:00', subject: 'Lunch' },
    { time: '13:00', subject: 'VC Pract' }
  ],
  Wednesday: [
    { time: '08:00', subject: 'VC' },
    { time: '10:00', subject: 'Break' },
    { time: '10:30', subject: 'DMV' },
    { time: '12:00', subject: 'Lunch' },
    { time: '13:00', subject: 'Math' }
  ],
  Thursday: [
    { time: '08:00', subject: 'Math' },
    { time: '10:00', subject: 'Break' },
    { time: '10:30', subject: 'PHY' },
    { time: '12:00', subject: 'Lunch' },
    { time: '13:00', subject: 'DIT' }
  ],
  Friday: [
    { time: '08:00', subject: 'DMV' },
    { time: '10:00', subject: 'Break' },
    { time: '10:30', subject: 'FR' }
  ]
}


const todaySchedule = computed(() => timetable[selectedDay.value])


const getColor = (subject) => {
  if (subject === 'Break') return 'orange'
  if (subject === 'Lunch') return 'red'
  if (subject === 'Math') return 'blue'
  if (subject === 'DIT') return 'green'
  return 'black'
}
</script>

<template>
  <div class="container">
    <h1> Our Class Timetable</h1>

    
    <div class="days">
      <button
        v-for="day in days"
        :key="day"
        @click="selectedDay = day"
        :class="{ active: selectedDay === day }"
      >
        {{ day }}
      </button>
    </div>

    
    <div class="card">
      <h2>{{ selectedDay }}</h2>

      <table>
        <tr>
          <th>Time</th>
          <th>Activity</th>
        </tr>

        <tr v-for="(item, index) in todaySchedule" :key="index">
          <td>{{ item.time }}</td>
          <td :style="{ color: getColor(item.subject) }">
            {{ item.subject }}
          </td>
        </tr>
      </table>
    </div>
  </div>
</template>

<style>
.container {
  text-align: center;
  font-family: Arial;
}


.days {
  margin: 20px;
}

button {
  margin: 5px;
  padding: 10px 15px;
  border: none;
  background: lightgray;
  cursor: pointer;
  border-radius: 5px;
}

button.active {
  background: blue;
  color: white;
}


.card {
  margin: auto;
  width: 60%;
  padding: 20px;
  box-shadow: 0 0 10px gray;
  border-radius: 10px;
}


table {
  width: 100%;
  border-collapse: collapse;
}

th, td {
  border: 1px solid black;
  padding: 10px;
}
</style>