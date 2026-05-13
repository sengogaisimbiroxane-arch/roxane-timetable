<template>
  <div>
    <table class="timetable">
      <thead>
        <tr>
          <th>Day</th>
          <th>1-3</th>
          <th>Break</th>
          <th>4-6</th>
          <th>Lunch</th>
          <th>7-8</th>
          <th>Break</th>
          <th>9-10</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Monday</td>
          <td @click="showInfo('DGV')">DGV</td>
          <td rowspan="5" class="rotate">BREAK</td>
          <td @click="showInfo('PHY')">PHY</td>
          <td rowspan="5" class="rotate">LUNCH</td>
          <td @click="showInfo('GD Pract')">GD Pract</td>
          <td rowspan="5" class="rotate">BREAK</td>
          <td @click="showInfo('DJF prac')">DJF prac</td>
        </tr>
        <tr>
          <td>Tuesday</td>
          <td @click="showInfo('FR')">FR</td>
          <td @click="showInfo('GD Pract')">GD Pract</td>
          <td @click="showInfo('KINY')">KINY</td>
          <td @click="showInfo('VC Pract')">VC Pract</td>
        </tr>
        <tr>
          <td>Wednesday</td>
          <td @click="showInfo('MATH')">MATH</td>
          <td @click="showInfo('UI/UX Pract')">UI/UX Pract</td>
          <td @click="showInfo('DJF prac')">DJF prac</td>
          <td @click="showInfo('DJF')">DJF</td>
        </tr>
        <tr>
          <td>Thursday</td>
          <td @click="showInfo('DGV')">DGV</td>
          <td @click="showInfo('DJF prac')">DJF prac</td>
          <td @click="showInfo('CL')">CL</td>
          <td @click="showInfo('DJF')">DJF</td>
        </tr>
        <tr>
          <td>Friday</td>
          <td @click="showInfo('DJF')">DJF</td>
          <td @click="showInfo('MATH')">MATH</td>
          <td @click="showInfo('DJF prac')">DJF prac</td>
          <td @click="showInfo('Free')">Free</td>
        </tr>
      </tbody>
    </table>

    <div v-if="selectedSubject" class="info-modal" @click.self="selectedSubject = null">
      <div class="modal-content">
        <h2>{{ selectedSubject.name }}</h2>
        <p><strong>Teacher:</strong> {{ selectedSubject.teacher }}</p>
        <p><strong>Room:</strong> {{ selectedSubject.room }}</p>
        <p>{{ selectedSubject.desc }}</p>
        <button @click="selectedSubject = null">Close</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      selectedSubject: null,
      subjectData: {
        'DGV': { teacher: 'tchr solange', room: 'l3swdc', desc: 'Develop Game In Vue' },
        'PHY': { teacher: 'tchr innocent', room: 'l3swdc', desc: 'Physics theory and experiments' },
        'GD Pract': { teacher: 'tchr j.damour', room: 'l3swdc', desc: 'Graphic design practicals' },
        'DJF prac': { teacher: 'tchr thierry', room: 'l3swdc', desc: 'Develop Javascript Fundamentals' },
        'FR': { teacher: 'maitress', room: 'l3swdc', desc: 'French ' },
        'KINY': { teacher: 'mwarimu', room: 'l3swdc', desc: 'Kinyarwanda' },
        'VC Pract': { teacher: 'tchr gedeon', room: 'l3swdc', desc: 'Version Control practicals' },
        'MATH': { teacher: 'tchr alexandre', room: 'l3swdc', desc: 'Mathematics ' },
        'UI/UX Pract': { teacher: 'Ms. christian', room: 'l3swdc', desc: 'User interface and user experience practice' },
        'DJF': { teacher: 'tchr thiery', room: 'l3swdc', desc: 'DJF theory and review' },
        'CL': { teacher: 'tchr gasana', room: 'l3swdc', desc: 'computer literacy' },
        'Free': { teacher: '-', room: '-', desc: 'Free period' }
      }
    }
  },
  methods: {
    showInfo(name) {
      this.selectedSubject = {
        name,
        ...(this.subjectData[name] || { teacher: 'N/A', room: 'N/A', desc: 'No information available' })
      }
    }
  }
}
</script>