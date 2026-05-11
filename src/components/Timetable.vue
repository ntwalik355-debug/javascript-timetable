<template>
  

  <div class="container">

    <h1>📅 My Class Timetable</h1>
    <p>School Week: Monday to Saturday</p>

    <table>

      <thead>
        <tr>
          <th>Time</th>
          <th v-for="day in days" :key="day">{{ day }}</th>
        </tr>
      </thead>

      <tbody>

        <tr v-for="slot in timeSlots" :key="slot.time">

          <td class="time-cell">{{ slot.time }}</td>

          <td
            v-for="day in days"
            :key="day"
            class="lesson-cell"
            :class="getCellColor(day, slot.time)"
          >
            <span v-if="getLesson(day, slot.time)">
              <strong>{{ getLesson(day, slot.time).code }}</strong>
              <br />
              <small>{{ getLesson(day, slot.time).type }}</small>
            </span>

            <span v-else class="empty">—</span>
          </td>

        </tr>
      </tbody>
    </table>

    <div class="legend">
      <h3>Subject Colors:</h3>
      <div class="legend-items">
        <div v-for="subject in subjects" :key="subject.code" class="legend-item">
          <span class="color-box" :style="{ backgroundColor: subject.color }"></span>
          <span><strong>{{ subject.code }}</strong> — {{ subject.name }}</span>
        </div>
      </div>
    </div>

  </div>
</template>


<script>
export default {
  name: 'Timetable',

  data() {
    return {

      days: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],

      timeSlots: [
        { time: '07:00 - 08:00' },
        { time: '08:00 - 09:00' },
        { time: '09:00 - 10:00' },
        { time: '10:30 - 11:30' },
        { time: '11:30 - 12:30' },
        { time: '13:30 - 14:30' },
        { time: '14:30 - 15:30' },
        { time: '15:30 - 16:30' },
      ],

      subjects: [
        { code: 'VC',      name: 'Visual Communication',     color: '#a78bfa' },
        { code: 'DGV',     name: 'Digital Graphics & Video', color: '#f472b6' },
        { code: 'DJF',     name: 'Digital Journalism & Film',color: '#60a5fa' },
        { code: 'GD',      name: 'Graphic Design',           color: '#fbbf24' },
        { code: 'ENG',     name: 'English',                  color: '#34d399' },
        { code: 'MATH',    name: 'Mathematics',              color: '#f87171' },
        { code: 'PHYSICS', name: 'Physics',                  color: '#fb923c' },
      ],

      schedule: {
        Monday: {
          '07:00 - 08:00': { code: 'VC',      type: 'Theory'    },
          '08:00 - 09:00': { code: 'DGV',     type: 'Theory'    },
          '09:00 - 10:00': { code: 'MATH',    type: 'Theory'    },
          '10:30 - 11:30': { code: 'PHYSICS', type: 'Theory'    },
          '11:30 - 12:30': { code: 'ENG',     type: 'Theory'    },
          '13:30 - 14:30': { code: 'DGV',     type: 'Practical' },
          '14:30 - 15:30': { code: 'DGV',     type: 'Practical' },
        },
        Tuesday: {
          '07:00 - 08:00': { code: 'DJF',     type: 'Theory'    },
          '08:00 - 09:00': { code: 'GD',      type: 'Theory'    },
          '09:00 - 10:00': { code: 'MATH',    type: 'Theory'    },
          '10:30 - 11:30': { code: 'ENG',     type: 'Theory'    },
          '11:30 - 12:30': { code: 'PHYSICS', type: 'Theory'    },
          '13:30 - 14:30': { code: 'VC',      type: 'Practical' },
          '14:30 - 15:30': { code: 'VC',      type: 'Practical' },
        },
        Wednesday: {
          '07:00 - 08:00': { code: 'MATH',    type: 'Theory'    },
          '08:00 - 09:00': { code: 'VC',      type: 'Theory'    },
          '09:00 - 10:00': { code: 'DJF',     type: 'Theory'    },
          '10:30 - 11:30': { code: 'GD',      type: 'Theory'    },
          '11:30 - 12:30': { code: 'PHYSICS', type: 'Theory'    },
          '13:30 - 14:30': { code: 'PHYSICS', type: 'Practical' },
          '14:30 - 15:30': { code: 'PHYSICS', type: 'Practical' },
          '15:30 - 16:30': { code: 'MATH',    type: 'Practical' },
        },
        Thursday: {
          '07:00 - 08:00': { code: 'ENG',     type: 'Theory'    },
          '08:00 - 09:00': { code: 'PHYSICS', type: 'Theory'    },
          '09:00 - 10:00': { code: 'GD',      type: 'Theory'    },
          '10:30 - 11:30': { code: 'DGV',     type: 'Theory'    },
          '11:30 - 12:30': { code: 'MATH',    type: 'Theory'    },
          '13:30 - 14:30': { code: 'DJF',     type: 'Practical' },
          '14:30 - 15:30': { code: 'DJF',     type: 'Practical' },
        },
        Friday: {
          '07:00 - 08:00': { code: 'PHYSICS', type: 'Theory'    },
          '08:00 - 09:00': { code: 'ENG',     type: 'Theory'    },
          '09:00 - 10:00': { code: 'VC',      type: 'Theory'    },
          '10:30 - 11:30': { code: 'MATH',    type: 'Theory'    },
          '11:30 - 12:30': { code: 'DJF',     type: 'Theory'    },
          '13:30 - 14:30': { code: 'GD',      type: 'Practical' },
          '14:30 - 15:30': { code: 'GD',      type: 'Practical' },
          '15:30 - 16:30': { code: 'ENG',     type: 'Practical' },
        },
        Saturday: {
          '07:00 - 08:00': { code: 'GD',      type: 'Theory'    },
          '08:00 - 09:00': { code: 'DGV',     type: 'Theory'    },
          '09:00 - 10:00': { code: 'ENG',     type: 'Theory'    },
          '10:30 - 11:30': { code: 'MATH',    type: 'Practical' },
          '11:30 - 12:30': { code: 'MATH',    type: 'Practical' },
        },
      }

    }
  },

  methods: {

    getLesson(day, time) {
      if (this.schedule[day] && this.schedule[day][time]) {
        return this.schedule[day][time]
      }
      return null
    },

    getCellColor(day, time) {
      var lesson = this.getLesson(day, time)
      if (lesson) {
        return 'color-' + lesson.code.toLowerCase()
      }
      return ''
    }

  }
}
</script>


<style>
.container {
  max-width: 1000px;
  margin: 0 auto;
  background: white;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
}

h1 {
  color: #1e293b;
  margin-bottom: 5px;
}

p {
  color: #64748b;
  margin-bottom: 20px;
}

table {
  width: 100%;
  border-collapse: collapse;
  overflow-x: auto;
}

th {
  background-color: #1e293b;
  color: white;
  padding: 12px 8px;
  text-align: center;
  font-size: 14px;
}

td {
  padding: 10px 8px;
  text-align: center;
  border: 1px solid #e2e8f0;
  font-size: 13px;
  min-width: 100px;
}

.time-cell {
  background-color: #f8fafc;
  color: #475569;
  font-weight: bold;
  font-size: 12px;
  white-space: nowrap;
  text-align: left;
  padding-left: 12px;
}

.lesson-cell {
  vertical-align: middle;
  height: 60px;
}

.empty {
  color: #cbd5e1;
}

.color-vc      { background-color: #ede9fe; }
.color-dgv     { background-color: #fce7f3; }
.color-djf     { background-color: #dbeafe; }
.color-gd      { background-color: #fef3c7; }
.color-eng     { background-color: #d1fae5; }
.color-math    { background-color: #fee2e2; }
.color-physics { background-color: #ffedd5; }

.legend {
  margin-top: 30px;
  padding: 20px;
  background: #f8fafc;
  border-radius: 8px;
  border: 1px solid #e2e8f0;
}

.legend h3 {
  margin-bottom: 12px;
  color: #1e293b;
}

.legend-items {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  color: #334155;
}

.color-box {
  width: 16px;
  height: 16px;
  border-radius: 4px;
  display: inline-block;
}
</style>
