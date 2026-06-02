<template>
  <div id="app-root">
    <HeroScreen @seed-clicked="scrollToTimeline" />
    <TimelineScreen @open-modal="openModal" />
    <GalleryScreen @open-modal="openModal" />
    <ProjectModal
      :visible="modalVisible"
      :data="modalData"
      @close="modalVisible = false"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { gsap } from 'gsap'
import { ScrollToPlugin } from 'gsap/ScrollToPlugin'
import HeroScreen from './components/HeroScreen.vue'
import TimelineScreen from './components/TimelineScreen.vue'
import GalleryScreen from './components/GalleryScreen.vue'
import ProjectModal from './components/ProjectModal.vue'

gsap.registerPlugin(ScrollToPlugin)

const modalVisible = ref(false)
const modalData    = ref({})

function scrollToTimeline() {
  gsap.to(window, {
    scrollTo: '#timeline-screen',
    duration: 1.5,
    ease: 'power3.inOut'
  })
}

function openModal(data) {
  modalData.value  = data
  modalVisible.value = true
}
</script>

<style>
:root {
  --bg:        #FAF9F6;
  --text:      #5C544D;
  --green-1:   #A3C47A;
  --green-2:   #7A9E5A;
  --green-3:   #5A7A40;
  --green-4:   #3D5C28;
  --card-bg:   rgba(255,255,255,0.88);
  --shadow:    0 8px 32px rgba(80,100,50,0.10);
}
* { margin:0; padding:0; box-sizing:border-box; }
body {
  font-family: "Noto Serif SC","SimSun",serif;
  background: var(--bg);
  color: var(--text);
  overflow-x: hidden;
  scrollbar-width: none;
}
body::-webkit-scrollbar { display:none; }
</style>
