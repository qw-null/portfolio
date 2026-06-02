<template>
  <section class="hero">

    <!-- 背景图轮播层 -->
    <div class="bg-slider">
      <div
        v-for="(img, i) in bgImages"
        :key="i"
        class="bg-slide"
        :class="{ active: currentBg === i, prev: prevBg === i }"
        :style="{ backgroundImage: `url(${img})` }"
      />
    </div>

    <!-- 深色蒙版，保证文字可读 -->
    <div class="bg-mask" />

    <!-- 标题区：垂直居中偏上 -->
    <div class="hero-content">
      <h1 class="main-title" ref="titleRef">辛锐的作品集</h1>
      <p class="subtitle">自然 · 呼吸 · 极简</p>

      <!-- 轮播指示点 -->
      <div class="dots">
        <span
          v-for="(_, i) in bgImages"
          :key="i"
          class="dot"
          :class="{ active: currentBg === i }"
          @click="switchBg(i)"
        />
      </div>
    </div>

    <!-- 种子按钮：绝对定位到页面底部 -->
    <div class="seed-wrap" ref="seedRef" @click="handleClick">
      <span class="hint">点击种子，见证成长</span>
      <svg class="seed-svg" viewBox="0 0 30 40">
        <defs>
          <radialGradient id="sg" cx="40%" cy="30%" r="60%">
            <stop offset="0%" stop-color="#C8A87A"/>
            <stop offset="100%" stop-color="#5A3A20"/>
          </radialGradient>
        </defs>
        <path fill="url(#sg)" d="M15 0 C30 20,30 40,15 40 C0 40,0 20,15 0Z"/>
      </svg>
    </div>

  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { gsap } from 'gsap'

const emit    = defineEmits(['seed-clicked'])
const seedRef = ref(null)
const titleRef = ref(null)

import bg1 from '@/assets/bg/bg1.jpg'
import bg2 from '@/assets/bg/bg2.jpg'
import bg3 from '@/assets/bg/bg3.jpg'

// ── 背景图片列表 ──────────────────────────────────
const bgImages = [bg1, bg2, bg3]



const currentBg = ref(0)
const prevBg    = ref(null)
let   bgTimer   = null

function switchBg(index) {
  if (index === currentBg.value) return
  prevBg.value    = currentBg.value
  currentBg.value = index
  // 上一张淡出后清除 prev 状态
  setTimeout(() => { prevBg.value = null }, 1000)
}

function autoPlay() {
  bgTimer = setInterval(() => {
    switchBg((currentBg.value + 1) % bgImages.length)
  }, 4000)
}

// ── 标题入场动画 ──────────────────────────────────
onMounted(() => {
  gsap.fromTo(titleRef.value,
    { y: 30, opacity: 0 },
    { y: 0,  opacity: 1, duration: 1.2, ease: 'power3.out', delay: 0.3 }
  )
  autoPlay()
})

onUnmounted(() => {
  clearInterval(bgTimer)
})

// ── 种子点击 ──────────────────────────────────────
function handleClick() {
  clearInterval(bgTimer)
  gsap.to(seedRef.value, {
    y: 40, opacity: 0, scale: 0.5, duration: 0.6,
    ease: 'power2.in',
    onComplete: () => emit('seed-clicked')
  })
}
</script>

<style scoped>
/* ── 容器 ── */
.hero {
  position: relative;
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  overflow: hidden;
}

/* ── 背景轮播 ── */
.bg-slider {
  position: absolute;
  inset: 0;
  z-index: 0;
}

.bg-slide {
  position: absolute;
  inset: 0;
  background-size: cover;
  background-position: center;
  opacity: 0;
  transition: opacity 1s ease;
  /* 缓慢 Ken Burns 漂移效果 */
  animation: kenBurns 12s ease-in-out infinite alternate;
}

.bg-slide.active {
  opacity: 1;
  z-index: 2;
}

.bg-slide.prev {
  opacity: 0;
  z-index: 1;
}

@keyframes kenBurns {
  0%   { transform: scale(1)    translateX(0)    translateY(0); }
  100% { transform: scale(1.08) translateX(-1%)  translateY(-1%); }
}

/* ── 蒙版 ── */
.bg-mask {
  position: absolute;
  inset: 0;
  z-index: 3;
  background: linear-gradient(
    to bottom,
    rgba(10, 10, 8, 0.35) 0%,
    rgba(10, 10, 8, 0.15) 50%,
    rgba(10, 10, 8, 0.55) 100%
  );
}

/* ── 标题内容区 ── */
.hero-content {
  position: relative;
  z-index: 4;
  display: flex;
  flex-direction: column;
  align-items: center;
  /* 整体上移，给底部种子留出空间 */
  margin-bottom: 100px;
}

/* ── 主标题 ── */
.main-title {
  font-size: clamp(4rem, 13vw, 11rem); /* 响应式大字号 */
  font-weight: 950;                    /* 极粗 */
  letter-spacing: .06em;
  line-height: 1;
  margin-bottom: 20px;
  user-select: none;
  /* 文字用白色，图片通过蒙版透出质感 */
  color: #fff;
  text-shadow:
    0 2px 40px rgba(0, 0, 0, 0.3),
    0 0  80px rgba(255, 255, 255, 0.05);
  /* 保留原有图片裁切效果（作为增强层） */
  position: relative;
}

/* 标题底部装饰线 */
.main-title::after {
  content: '';
  display: block;
  width: 60%;
  height: 3px;
  margin: 16px auto 0;
  border-radius: 2px;
  background: linear-gradient(
    to right,
    transparent,
    rgba(255, 255, 255, 0.6),
    transparent
  );
}

/* ── 副标题 ── */
.subtitle {
  font-family: "Noto Sans SC", sans-serif;
  font-size: 1.1rem;
  letter-spacing: .35em;
  color: rgba(255, 255, 255, 0.7);
  margin-bottom: 32px;
}

/* ── 轮播指示点 ── */
.dots {
  display: flex;
  gap: 8px;
}
.dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.35);
  cursor: pointer;
  transition: background .3s, transform .3s;
}
.dot.active {
  background: rgba(255, 255, 255, 0.9);
  transform: scale(1.3);
}
.dot:hover { background: rgba(255, 255, 255, 0.65); }

/* ── 种子按钮：固定在底部 ── */
.seed-wrap {
  position: absolute;
  bottom: 48px;          /* 距底部留出舒适间距 */
  left: 50%;
  transform: translateX(-50%);
  z-index: 5;
  display: flex;
  flex-direction: column;
  align-items: center;
  cursor: pointer;
  animation: float 2.5s ease-in-out infinite;
}

.hint {
  font-family: "Noto Sans SC", sans-serif;
  font-size: .82rem;
  color: rgba(255, 255, 255, 0.6);
  margin-bottom: 10px;
  letter-spacing: .12em;
}

.seed-svg {
  width: 32px;
  height: 44px;
  filter: drop-shadow(0 4px 12px rgba(90, 58, 32, .5));
  transition: transform .3s;
}
.seed-wrap:hover .seed-svg { transform: scale(1.18); }

@keyframes float {
  0%, 100% { transform: translateX(-50%) translateY(0); }
  50%       { transform: translateX(-50%) translateY(-10px); }
}
</style>
