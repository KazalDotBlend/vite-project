<template>
  <div>
    <h1>Comic Reader</h1>

    <div v-if="pages.length > 0">
 
 <p>{{pages[currentIndex]}}</p>
        <img :src="pages[currentIndex]" />

      <div>
        <button @click="prevPage" :disabled="currentIndex === 0">Previous</button>
        <span>{{ currentIndex + 1 }} / {{ pages.length }}</span>
        <button @click="nextPage" :disabled="currentIndex === pages.length - 1">Next</button>
      </div>
    </div>

    <p v-else>No comic pages found.</p>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const pages = ref([])
const currentIndex = ref(0)

const imageFiles = [
  'page1.png',
  'page2.png',
  'page3.png',
]

onMounted(() => {
  pages.value = imageFiles.map(name => `/comics/${name}`)
})

function nextPage() {
  if (currentIndex.value < pages.value.length - 1) {
    currentIndex.value++
  }
}

function prevPage() {
  if (currentIndex.value > 0) {
    currentIndex.value--
  }
}
</script>
