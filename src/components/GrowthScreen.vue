<template>
  <section class="growth-screen" id="growth-area">
    <!-- Canvas 层：绘制种子、树干、枝桠、叶子 -->
    <canvas ref="canvasRef" class="tree-canvas" />

    <!-- 简历信息节点（CSS 动画浮现） -->
    <div
      v-for="(item, index) in resumeItems"
      :key="index"
      :class="['resume-node', `resume-${index + 1}`]"
      :ref="el => { if (el) resumeRefs[index] = el }"
    >
      <span class="resume-date">{{ item.date }}</span>
      <div class="resume-title">{{ item.title }}</div>
      <div class="resume-desc">{{ item.desc }}</div>
    </div>

    <!-- 叶子作品按钮（SVG 覆盖层，负责交互） -->
    <svg class="leaf-overlay" viewBox="0 0 1000 800" ref="leafSvgRef">
      <g
        v-for="(leaf, i) in leaves"
        :key="i"
        class="leaf-btn"
        :transform="leaf.transform"
        :ref="el => { if (el) leafRefs[i] = el }"
        @click="handleLeafClick(leaf)"
        @mouseenter="onLeafEnter(i)"
        @mouseleave="onLeafLeave(i)"
      >
        <!-- 光晕背景 -->
        <circle
          :cx="leaf.cx" :cy="leaf.cy" r="38"
          :fill="`url(#glow-${i})`"
          class="leaf-glow"
        />
        <!-- 叶形 -->
        <path
          class="leaf-shape"
          :fill="leaf.fill"
          :d="leaf.pathD"
        />
        <!-- 叶脉 -->
        <path
          class="leaf-vein"
          :d="leaf.veinD"
          stroke="rgba(255,255,255,0.35)"
          stroke-width="1.2"
          fill="none"
        />
        <!-- 文字标签 -->
        <text class="leaf-label" :x="leaf.labelX" :y="leaf.labelY">
          {{ leaf.label }}
        </text>
      </g>

      <!-- 发光渐变定义 -->
      <defs>
        <radialGradient
          v-for="(leaf, i) in leaves"
          :key="'grad-' + i"
          :id="`glow-${i}`"
          cx="50%" cy="50%" r="50%"
        >
          <stop offset="0%" :stop-color="leaf.glowColor" stop-opacity="0.25" />
          <stop offset="100%" :stop-color="leaf.glowColor" stop-opacity="0" />
        </radialGradient>
      </defs>
    </svg>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { gsap } from 'gsap'

const emit = defineEmits(['open-modal'])

// ─────────────────────────────────────────────
// 数据配置
// ─────────────────────────────────────────────

const resumeItems = [
  {
    date: '2018 - 2022',
    title: '视觉传达设计 学士',
    desc: '专注于极简美学与排版设计，奠定自然系设计风格的基础。'
  },
  {
    date: '2022 - 2024',
    title: '知名设计工作室 UI/UX',
    desc: '主导多个品牌官网的视觉重构，倡导"无感交互"体验。'
  },
  {
    date: '2024 - 至今',
    title: '独立设计师',
    desc: '探索数字艺术与自然元素的结合，构建具有呼吸感的网页。'
  }
]

// 叶子作品数据（坐标与 SVG viewBox 1000×800 对应）
const leaves = [
  {
    transform: 'translate(500,195)',
    cx: 0, cy: -38,
    fill: '#8FAF72',
    glowColor: '#A3C47A',
    pathD: 'M0,0 C-18-18-22-45-8-65 C2-78 18-78 28-65 C42-45 38-18 20,0 Z',
    veinD: 'M10,-8 C6,-30 8,-52 10,-65',
    label: '品牌视觉', labelX: -28, labelY: -82,
    title: '品牌视觉重塑',
    desc: '为某有机护肤品牌设计的全套视觉系统，提取草本植物色彩，传达纯净、治愈的品牌理念。'
  },
  {
    transform: 'translate(345,148)',
    cx: 0, cy: -38,
    fill: '#6B8F5E',
    glowColor: '#82A86E',
    pathD: 'M0,0 C-18-18-22-45-8-65 C2-78 18-78 28-65 C42-45 38-18 20,0 Z',
    veinD: 'M10,-8 C6,-30 8,-52 10,-65',
    label: '网页设计', labelX: -30, labelY: -82,
    title: '自然系网页设计',
    desc: '摒弃传统网格布局，采用散点透视与留白艺术，打造沉浸式的线上艺术展馆体验。'
  },
  {
    transform: 'translate(748,248)',
    cx: 0, cy: -38,
    fill: '#9BBF7A',
    glowColor: '#B0D490',
    pathD: 'M0,0 C-18-18-22-45-8-65 C2-78 18-78 28-65 C42-45 38-18 20,0 Z',
    veinD: 'M10,-8 C6,-30 8,-52 10,-65',
    label: '包装设计', labelX: -28, labelY: -82,
    title: '极简包装设计',
    desc: '采用环保再生纸与大豆油墨印刷，结合盲文与极简排版，让包装回归保护与传达的本质。'
  },
  {
    transform: 'translate(252,352)',
    cx: 0, cy: -38,
    fill: '#7A9E68',
    glowColor: '#90B87C',
    pathD: 'M0,0 C-18-18-22-45-8-65 C2-78 18-78 28-65 C42-45 38-18 20,0 Z',
    veinD: 'M10,-8 C6,-30 8,-52 10,-65',
    label: '插画绘本', labelX: -28, labelY: -82,
    title: '插画绘本《寻》',
    desc: '历时半年创作的个人绘本，使用水彩与彩铅结合，讲述一个关于寻找内心理想乡的温暖故事。'
  },
  {
    transform: 'translate(198,448)',
    cx: 0, cy: -30,
    fill: '#5E8050',
    glowColor: '#76A064',
    pathD: 'M0,0 C-14-14-17-36-6-52 C2-62 14-62 22-52 C33-36 30-14 16,0 Z',
    veinD: 'M8,-6 C5,-24 6,-42 8,-52',
    label: '摄影集', labelX: -22, labelY: -68,
    title: '摄影集《微光》',
    desc: '记录清晨森林中的光影变化，定格自然界中最细腻动人的瞬间。'
  }
]

// ─────────────────────────────────────────────
// Refs
// ─────────────────────────────────────────────
const canvasRef  = ref(null)
const leafSvgRef = ref(null)
const leafRefs   = ref([])
const resumeRefs = ref([])

let ctx        = null
let W          = 0
let H          = 0
let animFrameId = null

// ─────────────────────────────────────────────
// Canvas 工具函数
// ─────────────────────────────────────────────

/** 将 SVG viewBox(1000×800) 坐标映射到 Canvas 像素坐标 */
function mapX(x) { return (x / 1000) * W }
function mapY(y) { return (y / 800)  * H }

/** 绘制单根树枝（递归分形） */
function drawBranch(x1, y1, angle, length, width, depth, progress) {
  if (depth === 0 || length < 4) return

  // 末端坐标（带轻微随机偏移，增加自然感）
  const wobble = (Math.sin(depth * 13.7 + angle) * 0.12)
  const x2 = x1 + Math.cos(angle + wobble) * length * progress
  const y2 = y1 + Math.sin(angle + wobble) * length * progress

  // 树干颜色：从深棕到浅棕的渐变
  const grad = ctx.createLinearGradient(x1, y1, x2, y2)
  const dark  = depth > 3 ? '#8B6F47' : '#A07850'
  const light = depth > 3 ? '#A08060' : '#C4A07A'
  grad.addColorStop(0, dark)
  grad.addColorStop(1, light)

  ctx.beginPath()
  ctx.moveTo(x1, y1)

  // 控制点：略微弯曲，模拟自然树枝
  const cx1 = x1 + Math.cos(angle - 0.1) * length * 0.4 * progress
  const cy1 = y1 + Math.sin(angle - 0.1) * length * 0.4 * progress
  ctx.quadraticCurveTo(cx1, cy1, x2, y2)

  ctx.strokeStyle = grad
  ctx.lineWidth   = Math.max(0.5, width * progress)
  ctx.lineCap     = 'round'
  ctx.stroke()

  // 只有动画进度超过一定阈值才递归分叉
  if (progress > 0.3) {
    const subProgress = Math.min(1, (progress - 0.3) / 0.7)
    const spread = 0.38 + Math.sin(depth) * 0.06

    drawBranch(x2, y2, angle - spread, length * 0.68, width * 0.62, depth - 1, subProgress)
    drawBranch(x2, y2, angle + spread * 0.82, length * 0.72, width * 0.58, depth - 1, subProgress)

    // 偶尔长出第三根小枝桠
    if (depth % 2 === 0) {
      drawBranch(x2, y2, angle + spread * 0.1, length * 0.45, width * 0.4, depth - 2, subProgress * 0.8)
    }
  }
}

/** 绘制叶簇（树冠） */
function drawLeafCluster(x, y, size, alpha) {
  if (alpha <= 0) return

  const colors = ['#7A9E5A', '#8DB56A', '#6B8A50', '#A3C47A', '#5E7A44']

  for (let i = 0; i < 7; i++) {
    const angle  = (i / 7) * Math.PI * 2 + Math.sin(i * 2.3) * 0.5
    const dist   = size * (0.4 + Math.sin(i * 1.7) * 0.3)
    const lx     = x + Math.cos(angle) * dist
    const ly     = y + Math.sin(angle) * dist
    const lsize  = size * (0.25 + Math.sin(i * 3.1) * 0.1)

    ctx.save()
    ctx.globalAlpha = alpha * (0.7 + Math.sin(i) * 0.3)
    ctx.beginPath()

    // 绘制单片叶子（椭圆旋转模拟）
    ctx.translate(lx, ly)
    ctx.rotate(angle + Math.PI / 2)
    ctx.scale(1, 1.8)
    ctx.arc(0, 0, lsize, 0, Math.PI * 2)
    ctx.fillStyle = colors[i % colors.length]

    // 叶子边缘柔化
    const leafGrad = ctx.createRadialGradient(0, -lsize * 0.3, 0, 0, 0, lsize)
    leafGrad.addColorStop(0, colors[(i + 1) % colors.length])
    leafGrad.addColorStop(1, colors[i % colors.length] + 'CC')
    ctx.fillStyle = leafGrad
    ctx.fill()
    ctx.restore()
  }
}

// ─────────────────────────────────────────────
// 粒子系统（种子破土 + 花粉飘落）
// ─────────────────────────────────────────────

class Particle {
  constructor(x, y, type) {
    this.x    = x
    this.y    = y
    this.type = type // 'soil' | 'pollen'
    this.reset()
  }

  reset() {
    if (this.type === 'soil') {
      this.vx   = (Math.random() - 0.5) * 3
      this.vy   = -(Math.random() * 4 + 2)
      this.size = Math.random() * 4 + 2
      this.life = 1
      this.decay = Math.random() * 0.03 + 0.02
      this.color = `hsl(${25 + Math.random() * 20}, 45%, ${35 + Math.random() * 20}%)`
    } else {
      this.vx   = (Math.random() - 0.5) * 1.2
      this.vy   = -(Math.random() * 1.5 + 0.5)
      this.size = Math.random() * 3 + 1
      this.life = 1
      this.decay = Math.random() * 0.008 + 0.004
      this.color = `hsla(${60 + Math.random() * 40}, 80%, 70%, 0.8)`
    }
  }

  update() {
    this.x    += this.vx
    this.y    += this.vy
    this.vy   += 0.08 // 重力
    this.vx   *= 0.98
    this.life -= this.decay
  }

  draw() {
    if (this.life <= 0) return
    ctx.save()
    ctx.globalAlpha = this.life * 0.9
    ctx.beginPath()
    ctx.arc(this.x, this.y, this.size * this.life, 0, Math.PI * 2)
    ctx.fillStyle = this.color
    ctx.fill()
    ctx.restore()
  }
}

let particles = []

function spawnSoilParticles(x, y, count) {
  for (let i = 0; i < count; i++) {
    particles.push(new Particle(x, y, 'soil'))
  }
}

function spawnPollenParticles(x, y, count) {
  for (let i = 0; i < count; i++) {
    const p = new Particle(
      x + (Math.random() - 0.5) * 80,
      y - Math.random() * 200,
      'pollen'
    )
    particles.push(p)
  }
}

// ─────────────────────────────────────────────
// 主绘制状态机
// ─────────────────────────────────────────────

// 动画进度对象（由 GSAP 驱动）
const state = {
  phase: 0,         // 0=种子, 1=发芽, 2=树干生长, 3=完整大树
  seedScale:  1,
  seedCrack:  0,    // 种子裂纹进度 0→1
  sproutLen:  0,    // 嫩芽长度 0→1
  trunkProg:  0,    // 主干生长进度 0→1
  leafAlpha:  0,    // 树冠透明度 0→1
  pollenAlpha: 0    // 花粉粒子触发
}

function drawFrame() {
  ctx.clearRect(0, 0, W, H)

  const seedX = mapX(500)
  const seedY = mapY(780)

  // ── Phase 0 & 1：绘制种子 ──────────────────
  if (state.phase <= 1) {
    drawSeed(seedX, seedY, state.seedScale, state.seedCrack)
  }

  // ── Phase 1：嫩芽 ─────────────────────────
  if (state.sproutLen > 0) {
    drawSprout(seedX, seedY, state.sproutLen)
  }

  // ── Phase 2 & 3：大树 ────────────────────
  if (state.trunkProg > 0) {
    ctx.save()
    // 主干起点略微偏移，更自然
    drawBranch(
      mapX(500), mapY(800),
      -Math.PI / 2,        // 向上生长
      mapY(580),           // 总长度
      mapX(14),            // 根部宽度
      6,                   // 递归深度（越大越茂盛）
      state.trunkProg
    )
    ctx.restore()

    // 树冠叶簇（在主要枝桠末端）
    const leafPositions = [
      { x: mapX(500), y: mapY(190), size: mapX(55) },
      { x: mapX(348), y: mapY(148), size: mapX(45) },
      { x: mapX(750), y: mapY(245), size: mapX(48) },
      { x: mapX(252), y: mapY(348), size: mapX(38) },
      { x: mapX(198), y: mapY(445), size: mapX(32) }
    ]
    leafPositions.forEach(lp => {
      drawLeafCluster(lp.x, lp.y, lp.size, state.leafAlpha)
    })
  }

  // ── 粒子更新与绘制 ────────────────────────
  particles = particles.filter(p => p.life > 0)
  particles.forEach(p => { p.update(); p.draw() })

  // 持续产生花粉（动画完成后）
  if (state.pollenAlpha > 0 && Math.random() < 0.15) {
    spawnPollenParticles(mapX(500), mapY(400), 1)
  }
}

/** 绘制种子 */
function drawSeed(x, y, scale, crackProgress) {
  ctx.save()
  ctx.translate(x, y)
  ctx.scale(scale, scale)

  // 种子主体渐变
  const grad = ctx.createRadialGradient(-4, -8, 2, 0, 0, 18)
  grad.addColorStop(0, '#C8A87A')
  grad.addColorStop(0.6, '#8B6040')
  grad.addColorStop(1, '#5A3A20')

  ctx.beginPath()
  ctx.moveTo(0, -22)
  ctx.bezierCurveTo(14, -14, 16, 4, 8, 16)
  ctx.bezierCurveTo(2, 22, -2, 22, -8, 16)
  ctx.bezierCurveTo(-16, 4, -14, -14, 0, -22)
  ctx.closePath()
  ctx.fillStyle = grad
  ctx.fill()

  // 种子高光
  ctx.beginPath()
  ctx.ellipse(-4, -10, 3, 7, -0.4, 0, Math.PI * 2)
  ctx.fillStyle = 'rgba(255,255,255,0.2)'
  ctx.fill()

  // 裂纹（发芽前兆）
  if (crackProgress > 0) {
    ctx.strokeStyle = `rgba(60,30,10,${crackProgress * 0.8})`
    ctx.lineWidth = 1.5
    ctx.beginPath()
    ctx.moveTo(0, -22)
    ctx.lineTo(0 + crackProgress * 3, 0)
    ctx.stroke()
    ctx.beginPath()
    ctx.moveTo(0, -22)
    ctx.lineTo(-crackProgress * 2, -5)
    ctx.stroke()

    // 土壤碎片粒子
    if (crackProgress > 0.5 && Math.random() < 0.1) {
      spawnSoilParticles(x, y, 2)
    }
  }

  ctx.restore()
}

/** 绘制嫩芽 */
function drawSprout(x, y, progress) {
  const sproutH = progress * mapY(80)

  ctx.save()

  // 嫩茎
  const stemGrad = ctx.createLinearGradient(x, y, x + 5, y - sproutH)
  stemGrad.addColorStop(0, '#6B8A3A')
  stemGrad.addColorStop(1, '#A0C060')
  ctx.beginPath()
  ctx.moveTo(x, y)
  ctx.quadraticCurveTo(x + 8, y - sproutH * 0.5, x + 5, y - sproutH)
  ctx.strokeStyle = stemGrad
  ctx.lineWidth = 3.5
  ctx.lineCap = 'round'
  ctx.stroke()

  // 嫩叶（两片对称小叶）
  if (progress > 0.4) {
    const leafAlpha = Math.min(1, (progress - 0.4) / 0.6)
    const leafSize  = leafAlpha * mapX(18)
    const tipX = x + 5
    const tipY = y - sproutH

    // 左叶
    ctx.save()
    ctx.translate(tipX, tipY)
    ctx.rotate(-0.6)
    ctx.beginPath()
    ctx.ellipse(-leafSize * 0.5, 0, leafSize, leafSize * 0.4, 0, 0, Math.PI * 2)
    ctx.fillStyle = `rgba(120,180,60,${leafAlpha * 0.9})`
    ctx.fill()
    ctx.restore()

    // 右叶
    ctx.save()
    ctx.translate(tipX, tipY)
    ctx.rotate(0.8)
    ctx.beginPath()
    ctx.ellipse(leafSize * 0.5, 0, leafSize, leafSize * 0.4, 0, 0, Math.PI * 2)
    ctx.fillStyle = `rgba(100,160,50,${leafAlpha * 0.9})`
    ctx.fill()
    ctx.restore()
  }

  ctx.restore()
}

// ─────────────────────────────────────────────
// 动画编排（GSAP Timeline）
// ─────────────────────────────────────────────

function playGrowth() {
  const tl = gsap.timeline()

  // 阶段一：种子颤动 + 裂纹
  tl.to(state, {
      seedCrack: 1,
      duration: 1.2,
      ease: 'power1.inOut',
      onUpdate: drawFrame,
      onStart: () => { spawnSoilParticles(mapX(500), mapY(780), 12) }
    })

    // 种子轻微跳动
    .to(state, {
      seedScale: 1.15,
      duration: 0.15,
      ease: 'power2.out',
      yoyo: true,
      repeat: 3
    }, '<')

    // 阶段二：种子缩小消失，嫩芽破土而出
    .to(state, {
      seedScale: 0,
      duration: 0.4,
      ease: 'power2.in'
    })
    .to(state, {
      sproutLen: 1,
      duration: 1.8,
      ease: 'power2.out',
      onUpdate: drawFrame,
      onStart: () => { spawnSoilParticles(mapX(500), mapY(780), 20) }
    }, '-=0.2')

    // 阶段三：主干与枝桠生长
    .to(state, {
      trunkProg: 1,
      duration: 3.5,
      ease: 'power1.inOut',
      onUpdate: drawFrame,
      onStart: () => { state.sproutLen = 0 } // 嫩芽被树干替代
    }, '-=0.3')

    // 阶段四：树冠叶簇渐显
    .to(state, {
      leafAlpha: 1,
      duration: 2,
      ease: 'power2.out',
      onUpdate: drawFrame
    }, '-=1.5')

    // 阶段五：花粉粒子飘散
    .to(state, {
      pollenAlpha: 1,
      duration: 1,
      onUpdate: drawFrame,
      onComplete: () => {
        // 启动常驻帧循环（维持粒子动效）
        startLoop()
      }
    })

    // 简历节点浮现
    .to(resumeRefs.value, {
      y: 0,
      opacity: 1,
      duration: 1.2,
      ease: 'power2.out',
      stagger: 0.4
    }, '-=3')

    // SVG 叶子按钮弹出
    .to(leafRefs.value, {
      scale: 1,
      opacity: 1,
      duration: 0.9,
      ease: 'back.out(1.7)',
      stagger: 0.12,
      transformOrigin: 'center center'
    }, '-=2.5')
}

/** 常驻渲染循环（维持粒子动画） */
function startLoop() {
  function loop() {
    drawFrame()
    animFrameId = requestAnimationFrame(loop)
  }
  loop()
}

// ─────────────────────────────────────────────
// 叶子交互
// ─────────────────────────────────────────────

function onLeafEnter(i) {
  gsap.to(leafRefs.value[i], {
    scale: 1.12,
    duration: 0.3,
    ease: 'power2.out',
    transformOrigin: 'center center'
  })
}

function onLeafLeave(i) {
  gsap.to(leafRefs.value[i], {
    scale: 1,
    duration: 0.3,
    ease: 'power2.out',
    transformOrigin: 'center center'
  })
}

function handleLeafClick(leaf) {
  emit('open-modal', { title: leaf.title, desc: leaf.desc })
}

// ─────────────────────────────────────────────
// 生命周期
// ─────────────────────────────────────────────

onMounted(() => {
  const canvas = canvasRef.value
  const section = canvas.parentElement
  W = section.clientWidth
  H = section.clientHeight
  canvas.width  = W
  canvas.height = H
  ctx = canvas.getContext('2d')

  // 初始化隐藏叶子和简历节点
  gsap.set(leafRefs.value,   { scale: 0, opacity: 0 })
  gsap.set(resumeRefs.value, { y: 40,   opacity: 0 })

  // 绘制初始种子
  drawFrame()

  // 监听窗口缩放
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  if (animFrameId) cancelAnimationFrame(animFrameId)
  window.removeEventListener('resize', handleResize)
})

function handleResize() {
  const section = canvasRef.value.parentElement
  W = section.clientWidth
  H = section.clientHeight
  canvasRef.value.width  = W
  canvasRef.value.height = H
  drawFrame()
}

defineExpose({ playGrowth })
</script>

<style scoped>
.growth-screen {
  position: relative;
  width: 100%;
  height: 120vh;
  background: linear-gradient(
    to bottom,
    #F5F2EC 0%,
    #EDE8DF 40%,
    #E8E2D6 100%
  );
  overflow: hidden;
}

/* Canvas 铺满容器底层 */
.tree-canvas {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
}

/* SVG 叶子交互层，覆盖在 Canvas 之上 */
.leaf-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 2;
  pointer-events: none; /* 默认不拦截，仅叶子组件拦截 */
  overflow: visible;
}

/* 叶子按钮组 */
.leaf-btn {
  cursor: pointer;
  pointer-events: all;
  transform-origin: center center;
}

/* 叶子主体形状 */
.leaf-shape {
  transition: filter 0.35s ease;
  filter: drop-shadow(0 4px 8px rgba(80, 110, 50, 0.2));
}

.leaf-btn:hover .leaf-shape {
  filter: drop-shadow(0 8px 16px rgba(80, 120, 40, 0.45))
          brightness(1.12);
}

/* 叶脉 */
.leaf-vein {
  opacity: 0.6;
  transition: opacity 0.3s;
}

.leaf-btn:hover .leaf-vein {
  opacity: 1;
}

/* 光晕圆 */
.leaf-glow {
  opacity: 0;
  transition: opacity 0.4s ease;
}

.leaf-btn:hover .leaf-glow {
  opacity: 1;
}

/* 叶子文字标签 */
.leaf-label {
  font-family: "Noto Sans SC", sans-serif;
  font-size: 13px;
  fill: #fff;
  opacity: 0;
  transition: opacity 0.3s ease;
  pointer-events: none;
  text-shadow: 0 1px 4px rgba(0,0,0,0.3);
  letter-spacing: 0.05em;
}

.leaf-btn:hover .leaf-label {
  opacity: 1;
}

/* ── 简历信息节点 ── */
.resume-node {
  position: absolute;
  z-index: 3;
  font-family: "Noto Sans SC", sans-serif;
  color: var(--text-color);
  background: rgba(255, 255, 255, 0.72);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  padding: 16px 24px;
  border-radius: 10px;
  border: 1px solid rgba(200, 185, 160, 0.35);
  box-shadow:
    0 4px 20px rgba(0, 0, 0, 0.04),
    0 1px 4px rgba(0, 0, 0, 0.03);
  max-width: 240px;
  line-height: 1.65;
  opacity: 0; /* 初始隐藏，由 GSAP 控制 */
  transition: box-shadow 0.3s ease, transform 0.3s ease;
}

.resume-node:hover {
  box-shadow:
    0 8px 32px rgba(0, 0, 0, 0.08),
    0 2px 8px rgba(0, 0, 0, 0.04);
  transform: translateY(-3px);
}

/* 三个节点的定位 */
.resume-1 { top: 32%; left: 8%;  }
.resume-2 { top: 52%; right: 7%; }
.resume-3 { top: 73%; left: 13%; }

/* 节点内部排版 */
.resume-date {
  display: block;
  font-size: 0.78rem;
  color: #AAA;
  margin-bottom: 5px;
  letter-spacing: 0.06em;
}

.resume-title {
  font-weight: 700;
  font-size: 1rem;
  color: var(--text-color);
  margin-bottom: 6px;
  letter-spacing: 0.02em;
}

.resume-desc {
  font-size: 0.85rem;
  color: #888;
  line-height: 1.6;
}

/* 节点左侧装饰线 */
.resume-node::before {
  content: '';
  position: absolute;
  left: 0;
  top: 16px;
  bottom: 16px;
  width: 3px;
  border-radius: 2px;
  background: linear-gradient(
    to bottom,
    var(--leaf-color-1),
    var(--leaf-color-2)
  );
}
</style>
