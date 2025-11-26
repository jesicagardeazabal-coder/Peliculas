<template>
  <div class="filter-bar">
    <select v-model="selectedCertification" @change="emitFilter">
      <option value="">Todas las clasificaciones</option>
      <option v-for="cert in certifications" :key="cert.certification" :value="cert.certification">
        {{ cert.certification }} - {{ cert.meaning }}
      </option>
    </select>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const props = defineProps({
  apiKey: String
})
const emit = defineEmits(['filter'])
const certifications = ref([])
const selectedCertification = ref('')

onMounted(async () => {
  const res = await fetch('https://api.themoviedb.org/3/certification/movie/list?region=AR', {
    headers: {
      Authorization: `Bearer ${props.apiKey}`,
      'Content-Type': 'application/json;charset=utf-8'
    }
  })
  const data = await res.json()
  certifications.value = data.certifications.AR || []
})

function emitFilter() {
  emit('filter', selectedCertification.value)
}
</script>

<style scoped>
.filter-bar {
  margin-bottom: 1rem;
}
select {
  padding: 0.5rem;
  border-radius: 4px;
  border: 1px solid #ccc;
}
</style>
