<template>
  <section class="timeline-screen" id="timeline-screen">
    <!-- 顶部标题 -->
    <div class="section-header" ref="headerRef">
      <h2 class="section-title">成长轨迹</h2>
      <p class="section-sub">每一阶段，都是一次生长</p>
    </div>

    <!-- 底部连接线 -->
    <div class="ground-line">
      <div class="ground-fill" ref="groundLineRef">
      </div>
    </div>

    <!-- 四个生长阶段 -->
    <div class="stages-wrap">
      <div
        v-for="(stage, i) in stages"
        :key="i"
        class="stage-col"
        :ref="el => { if(el) stageRefs[i] = el }"
      >
        <!-- 植物插画（Canvas） -->
        <div class="plant-wrap">
          <canvas
            :ref="el => { if(el) canvasRefs[i] = el }"
            class="plant-canvas"
            :width="canvasSize"
            :height="canvasSize"
          />
        </div>

        <!-- 经历卡片 -->
        <div
          class="exp-card"
          :style="{ '--accent': stage.color }"
          @click="$emit('open-modal', stage.modal)"
        >
          <div class="card-period">{{ stage.period }}</div>
          <div class="card-icon">{{ stage.icon }}</div>
          <h3 class="card-title">{{ stage.title }}</h3>
          <p class="card-org">{{ stage.org }}</p>
          <p class="card-desc">{{ stage.desc }}</p>
          <span class="card-cta">查看详情 →</span>
        </div>
      </div>
    </div>

    <!-- 向下滚动提示 -->
    <div class="scroll-hint" ref="scrollHintRef">
      <span>滑动探索作品</span>
      <div class="arrow-down"></div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted, nextTick } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

defineEmits(['open-modal'])

// ── 数据 ────────────────────────────────────────
const stages = [
  {
    type: 'sprout',       // 绿芽
    color: '#A3C47A',
    period: '2014 – 2018',
    icon: '🌱',
    title: '设计启蒙',
    org: '高中 · 美术特长生',
    desc: '开始系统学习素描与色彩，萌生对视觉艺术的热爱，奠定审美基础。',
    modal: {
      title: '设计启蒙阶段',
      period: '2014 – 2018',
      content: '在高中阶段作为美术特长生，系统学习了素描、色彩、构图等基础技能。参加多次省级美术比赛并获奖，确立了走向设计领域的方向。这一阶段培养了对形式、比例与留白的直觉感知，成为后续极简设计风格的根源。',
      tags: ['素描', '色彩', '构图', '美术竞赛']
    }
  },
  {
    type: 'sapling',      // 小树苗
    color: '#7A9E5A',
    period: '2018 – 2022',
    icon: '🌿',
    title: '视觉传达设计',
    org: '某艺术院校 · 本科',
    desc: '系统学习品牌设计、排版、交互原型，毕业设计获院级优秀，形成极简自然风格。',
    modal: {
      title: '视觉传达设计 学士',
      period: '2018 – 2022',
      content: '四年本科期间深入研究极简主义美学与自然系配色体系，主修品牌设计、字体排印与数字媒体设计。参与导师主持的多项横向课题，独立完成三个完整品牌视觉系统。毕业设计《呼吸》以自然元素为核心构建沉浸式展览视觉，获院级优秀毕业设计。',
      tags: ['品牌设计', '字体排印', '极简美学', '毕业设计优秀']
    }
  },
  {
    type: 'tree',         // 小树
    color: '#5A7A40',
    period: '2022 – 2024',
    icon: '🌳',
    title: 'UI/UX 设计师',
    org: '知名设计工作室',
    desc: '主导多个品牌官网视觉重构，倡导"无感交互"理念，服务客户超过 20 家。',
    modal: {
      title: 'UI/UX 设计师',
      period: '2022 – 2024',
      content: '入职后主导了工作室核心产品线的视觉升级，提出并落地"无感交互"设计理念——让用户感受不到界面的存在，只感受到内容本身。两年间参与并主导超过 20 个品牌客户的数字化视觉项目，涵盖官网设计、移动端 App 及品牌规范手册。主导项目平均用户满意度提升 37%。',
      tags: ['UI/UX', '品牌官网', '无感交互', '移动端设计']
    }
  },
  {
    type: 'fullTree',     // 茂盛大树
    color: '#3D5C28',
    period: '2024 – 至今',
    icon: '🌲',
    title: '独立设计师',
    org: '自由职业',
    desc: '探索数字艺术与自然元素的结合，构建具有呼吸感的网页体验，持续创作中。',
    modal: {
      title: '独立设计师',
      period: '2024 – 至今',
      content: '离开工作室后以独立设计师身份接受全球客户委托，专注于将自然美学融入数字产品。开设个人设计工作室，建立了一套以"呼吸感"为核心的设计方法论。目前已为来自中国、日本、北欧的客户完成多项独立项目，同时持续进行个人艺术创作与实验性网页设计探索。',
      tags: ['独立设计', '自然美学', '数字艺术', '全球客户']
    }
  }
]

// ── Refs ────────────────────────────────────────
const canvasSize   = 400
const headerRef    = ref(null)
const groundLineRef = ref(null)
const scrollHintRef = ref(null)
const stageRefs    = ref([])
const canvasRefs   = ref([])

// ── Canvas 植物绘制 ──────────────────────────────

function drawSprout(canvas) {
  const c = canvas.getContext('2d')
  const w = canvas.width, h = canvas.height
  c.clearRect(0, 0, w, h)

  // 土壤
  const soilGrad = c.createLinearGradient(0, h * 0.82, 0, h)
  soilGrad.addColorStop(0, '#C4A882')
  soilGrad.addColorStop(1, '#8B6840')
  c.beginPath()
  c.ellipse(w/2, h * 0.88, w * 0.38, h * 0.1, 0, 0, Math.PI * 2)
  c.fillStyle = soilGrad
  c.fill()

  // 茎
  const stemGrad = c.createLinearGradient(w/2, h*0.85, w/2+6, h*0.45)
  stemGrad.addColorStop(0, '#6B8A3A')
  stemGrad.addColorStop(1, '#A0C060')
  c.beginPath()
  c.moveTo(w/2, h*0.85)
  c.quadraticCurveTo(w/2+10, h*0.65, w/2+5, h*0.45)
  c.strokeStyle = stemGrad
  c.lineWidth = 4
  c.lineCap = 'round'
  c.stroke()

  // 左叶
  c.save()
  c.translate(w/2+2, h*0.55)
  c.rotate(-0.7)
  const lg1 = c.createRadialGradient(-8, 0, 0, 0, 0, 22)
  lg1.addColorStop(0, '#C8E89A')
  lg1.addColorStop(1, '#7AB84A')
  c.beginPath()
  c.ellipse(0, 0, 22, 10, 0, 0, Math.PI*2)
  c.fillStyle = lg1
  c.fill()
  c.restore()

  // 右叶
  c.save()
  c.translate(w/2+6, h*0.52)
  c.rotate(0.5)
  const lg2 = c.createRadialGradient(8, 0, 0, 0, 0, 20)
  lg2.addColorStop(0, '#B8DC84')
  lg2.addColorStop(1, '#6AAA38')
  c.beginPath()
  c.ellipse(0, 0, 20, 9, 0, 0, Math.PI*2)
  c.fillStyle = lg2
  c.fill()
  c.restore()

  // 顶芽
  c.save()
  c.translate(w/2+5, h*0.43)
  const tg = c.createRadialGradient(0, -6, 0, 0, 0, 12)
  tg.addColorStop(0, '#D4F0A0')
  tg.addColorStop(1, '#8AC850')
  c.beginPath()
  c.ellipse(0, 0, 9, 14, 0.2, 0, Math.PI*2)
  c.fillStyle = tg
  c.fill()
  c.restore()
}

function drawSapling(canvas) {
  const c = canvas.getContext('2d')
  const w = canvas.width, h = canvas.height
  c.clearRect(0, 0, w, h)

  // 土壤
  const soilGrad = c.createLinearGradient(0, h*0.84, 0, h)
  soilGrad.addColorStop(0, '#C4A882')
  soilGrad.addColorStop(1, '#7A5830')
  c.beginPath()
  c.ellipse(w/2, h*0.9, w*0.42, h*0.09, 0, 0, Math.PI*2)
  c.fillStyle = soilGrad
  c.fill()

  // 主干
  const trunkGrad = c.createLinearGradient(w/2-4, h*0.88, w/2+4, h*0.35)
  trunkGrad.addColorStop(0, '#7A5030')
  trunkGrad.addColorStop(1, '#A87848')
  c.beginPath()
  c.moveTo(w/2, h*0.88)
  c.quadraticCurveTo(w/2-5, h*0.65, w/2, h*0.35)
  c.strokeStyle = trunkGrad
  c.lineWidth = 7
  c.lineCap = 'round'
  c.stroke()

  // 左枝
  c.beginPath()
  c.moveTo(w/2-2, h*0.6)
  c.quadraticCurveTo(w/2-22, h*0.52, w/2-32, h*0.44)
  c.strokeStyle = '#9A7050'
  c.lineWidth = 4
  c.stroke()

  // 右枝
  c.beginPath()
  c.moveTo(w/2+1, h*0.5)
  c.quadraticCurveTo(w/2+20, h*0.42, w/2+30, h*0.36)
  c.strokeStyle = '#9A7050'
  c.lineWidth = 3.5
  c.stroke()

  // 叶簇（左、右、顶）
  const clusters = [
    { x: w/2-30, y: h*0.38, r: 24, c1: '#A0C870', c2: '#6A9840' },
    { x: w/2+28, y: h*0.30, r: 22, c1: '#B0D880', c2: '#78A848' },
    { x: w/2,    y: h*0.22, r: 28, c1: '#B8E088', c2: '#80B050' }
  ]
  clusters.forEach(cl => {
    const g = c.createRadialGradient(cl.x-cl.r*0.3, cl.y-cl.r*0.3, 0, cl.x, cl.y, cl.r)
    g.addColorStop(0, cl.c1)
    g.addColorStop(1, cl.c2)
    c.beginPath()
    c.arc(cl.x, cl.y, cl.r, 0, Math.PI*2)
    c.fillStyle = g
    c.fill()
  })
}

function drawTree(canvas) {
  const c = canvas.getContext('2d')
  const w = canvas.width, h = canvas.height
  c.clearRect(0, 0, w, h)

  // 土壤
  const soilGrad = c.createLinearGradient(0, h*0.82, 0, h)
  soilGrad.addColorStop(0, '#B89868')
  soilGrad.addColorStop(1, '#6A4820')
  c.beginPath()
  c.ellipse(w/2, h*0.9, w*0.44, h*0.09, 0, 0, Math.PI*2)
  c.fillStyle = soilGrad
  c.fill()

  // 主干（带纹理感）
  const trunkGrad = c.createLinearGradient(w/2-6, h*0.88, w/2+6, h*0.28)
  trunkGrad.addColorStop(0, '#5A3818')
  trunkGrad.addColorStop(0.5, '#8A6040')
  trunkGrad.addColorStop(1, '#A07848')
  c.beginPath()
  c.moveTo(w/2-5, h*0.88)
  c.bezierCurveTo(w/2-8, h*0.7, w/2+5, h*0.5, w/2, h*0.28)
  c.bezierCurveTo(w/2+3, h*0.5, w/2+8, h*0.7, w/2+5, h*0.88)
  c.closePath()
  c.fillStyle = trunkGrad
  c.fill()

  // 枝桠
  const branches = [
    { sx: w/2-2, sy: h*0.65, ex: w/2-38, ey: h*0.52, w: 4 },
    { sx: w/2+1, sy: h*0.55, ex: w/2+36, ey: h*0.42, w: 3.5 },
    { sx: w/2-1, sy: h*0.45, ex: w/2-28, ey: h*0.32, w: 3 },
    { sx: w/2+1, sy: h*0.38, ex: w/2+25, ey: h*0.26, w: 2.5 }
  ]
  branches.forEach(b => {
    c.beginPath()
    c.moveTo(b.sx, b.sy)
    c.quadraticCurveTo((b.sx+b.ex)/2 + (Math.random()-0.5)*10, (b.sy+b.ey)/2, b.ex, b.ey)
    c.strokeStyle = '#8A6040'
    c.lineWidth = b.w
    c.lineCap = 'round'
    c.stroke()
  })

  // 叶簇
  const clusters = [
    { x: w/2-35, y: h*0.44, rx: 26, ry: 20 },
    { x: w/2+33, y: h*0.35, rx: 24, ry: 19 },
    { x: w/2-25, y: h*0.26, rx: 22, ry: 18 },
    { x: w/2+22, y: h*0.20, rx: 23, ry: 18 },
    { x: w/2,    y: h*0.14, rx: 30, ry: 22 }
  ]
  clusters.forEach((cl, idx) => {
    const hue = 95 + idx * 6
    const g = c.createRadialGradient(cl.x-cl.rx*0.3, cl.y-cl.ry*0.3, 0, cl.x, cl.y, cl.rx)
    g.addColorStop(0, `hsl(${hue},65%,62%)`)
    g.addColorStop(1, `hsl(${hue},55%,38%)`)
    c.beginPath()
    c.ellipse(cl.x, cl.y, cl.rx, cl.ry, 0, 0, Math.PI*2)
    c.fillStyle = g
    c.fill()
  })
}

function drawFullTree(canvas) {
  const c = canvas.getContext('2d')
  const w = canvas.width, h = canvas.height
  c.clearRect(0, 0, w, h)

  // 土壤 + 草地
  const soilGrad = c.createLinearGradient(0, h*0.8, 0, h)
  soilGrad.addColorStop(0, '#7AB84A')
  soilGrad.addColorStop(0.3, '#A08050')
  soilGrad.addColorStop(1, '#5A3818')
  c.beginPath()
  c.ellipse(w/2, h*0.88, w*0.46, h*0.1, 0, 0, Math.PI*2)
  c.fillStyle = soilGrad
  c.fill()

  // 粗壮主干
  const trunkGrad = c.createLinearGradient(w/2-8, h*0.88, w/2+8, h*0.22)
  trunkGrad.addColorStop(0, '#3A2008')
  trunkGrad.addColorStop(0.4, '#6A4020')
  trunkGrad.addColorStop(1, '#8A6038')
  c.beginPath()
  c.moveTo(w/2-8, h*0.88)
  c.bezierCurveTo(w/2-10, h*0.68, w/2+6, h*0.48, w/2+2, h*0.22)
  c.bezierCurveTo(w/2+8, h*0.48, w/2+10, h*0.68, w/2+8, h*0.88)
  c.closePath()
  c.fillStyle = trunkGrad
  c.fill()

  // 多层枝桠
  const branches = [
    { sx: w/2-3, sy: h*0.72, ex: w/2-48, ey: h*0.58, w: 5 },
    { sx: w/2+2, sy: h*0.62, ex: w/2+45, ey: h*0.48, w: 4.5 },
    { sx: w/2-2, sy: h*0.52, ex: w/2-40, ey: h*0.38, w: 4 },
    { sx: w/2+2, sy: h*0.44, ex: w/2+38, ey: h*0.30, w: 3.5 },
    { sx: w/2-1, sy: h*0.36, ex: w/2-30, ey: h*0.22, w: 3 },
    { sx: w/2+1, sy: h*0.30, ex: w/2+28, ey: h*0.18, w: 2.5 }
  ]
  branches.forEach(b => {
    c.beginPath()
    c.moveTo(b.sx, b.sy)
    c.quadraticCurveTo((b.sx+b.ex)/2, (b.sy+b.ey)/2 - 10, b.ex, b.ey)
    c.strokeStyle = '#7A5030'
    c.lineWidth = b.w
    c.lineCap = 'round'
    c.stroke()
  })

  // 茂盛叶簇（多层叠加）
  const clusters = [
    { x: w/2-44, y: h*0.50, rx: 28, ry: 22, h: 90 },
    { x: w/2+42, y: h*0.40, rx: 26, ry: 21, h: 96 },
    { x: w/2-36, y: h*0.30, rx: 25, ry: 20, h: 100 },
    { x: w/2+34, y: h*0.22, rx: 24, ry: 20, h: 105 },
    { x: w/2-20, y: h*0.16, rx: 28, ry: 22, h: 98  },
    { x: w/2+18, y: h*0.12, rx: 26, ry: 21, h: 102 },
    { x: w/2,    y: h*0.06, rx: 36, ry: 26, h: 95  },
    // 底层大叶簇
    { x: w/2-10, y: h*0.38, rx: 42, ry: 32, h: 92  },
    { x: w/2+8,  y: h*0.28, rx: 38, ry: 28, h: 97  }
  ]
  clusters.forEach((cl) => {
    const g = c.createRadialGradient(
      cl.x - cl.rx*0.3, cl.y - cl.ry*0.3, 0,
      cl.x, cl.y, cl.rx
    )
    g.addColorStop(0, `hsl(${cl.h},70%,60%)`)
    g.addColorStop(0.6, `hsl(${cl.h},60%,42%)`)
    g.addColorStop(1, `hsl(${cl.h},50%,28%)`)
    c.beginPath()
    c.ellipse(cl.x, cl.y, cl.rx, cl.ry, 0, 0, Math.PI*2)
    c.fillStyle = g
    c.globalAlpha = 0.92
    c.fill()
    c.globalAlpha = 1
  })
}

const drawFns = [drawSprout, drawSapling, drawTree, drawFullTree]

// ── 入场动画 ────────────────────────────────────
onMounted(() => {
  nextTick(() => {
    // 绘制所有植物
    canvasRefs.value.forEach((canvas, i) => {
      if (canvas) drawFns[i](canvas)
    })

        // ScrollTrigger 驱动入场
    gsap.set(headerRef.value, { y: 40, opacity: 0 })
    gsap.set(stageRefs.value, { y: 60, opacity: 0 })
    gsap.set(scrollHintRef.value, { opacity: 0 })
    gsap.set(groundLineRef.value, { scaleX: 0, transformOrigin: 'left center' })

    const tl = gsap.timeline({
      scrollTrigger: {
        trigger: '#timeline-screen',
        start: 'top 75%',
        once: true
      }
    })

    tl.to(headerRef.value, {
        y: 0, opacity: 1, duration: 0.8, ease: 'power2.out'
      })
      .to(groundLineRef.value, {
        scaleX: 1, duration: 1.2, ease: 'power2.inOut'
      }, '-=0.3')
      .to(stageRefs.value, {
        y: 0, opacity: 1, duration: 0.7,
        ease: 'back.out(1.4)',
        stagger: 0.18
      }, '-=0.9')
      .to(scrollHintRef.value, {
        opacity: 1, duration: 0.6
      }, '-=0.2')
  })
})

onUnmounted(() => {
  ScrollTrigger.getAll().forEach(t => t.kill())
})
</script>

<style scoped>
.timeline-screen {
  min-height: 100vh;
  padding: 80px 40px 100px;
  display: flex;
  flex-direction: column;
  align-items: center;
  background: linear-gradient(to bottom, #FAF9F6 0%, #F0EBE0 100%);
  position: relative;
}

/* ── 标题区 ── */
.section-header {
  text-align: center;
  margin-bottom: 64px;
}
.section-title {
  font-size: 2.6rem;
  font-weight: 900;
  letter-spacing: .08em;
  color: var(--text);
  margin-bottom: 10px;
}
.section-sub {
  font-family: "Noto Sans SC", sans-serif;
  font-size: 1rem;
  color: #aaa;
  letter-spacing: .15em;
}

/* ── 地面连接线 ── */
.ground-line {
  position: absolute;
  bottom: 220px;
  left: 8%;
  right: 8%;
  height: 3px;
  background: rgba(180,160,120,.15);
  border-radius: 2px;
  overflow: hidden;
}
.ground-fill {
  width: 100%;
  height: 100%;
  background: linear-gradient(
    to right,
    var(--green-1), var(--green-2),
    var(--green-3), var(--green-4)
  );
  border-radius: 2px;
}

/* ── 四列布局 ── */
.stages-wrap {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 24px;
  width: 100%;
  max-width: 1100px;
  align-items: end;   /* 底部对齐，植物高度不同时卡片贴地 */
}

.stage-col {
  display: flex;
  flex-direction: column;
  align-items: center;
}

/* ── 植物画布 ── */
.plant-wrap {
  width: 180px;
  height: 180px;
  position: relative;
  margin-bottom: -4px; /* 与卡片顶部无缝衔接 */
}
.plant-canvas {
  width: 100%;
  height: 100%;
  display: block;
}

/* ── 经历卡片 ── */
.exp-card {
  width: 100%;
  background: var(--card-bg);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border-radius: 14px;
  border: 1.5px solid rgba(255,255,255,0.9);
  box-shadow: var(--shadow);
  margin-top: 20px;
  padding: 22px 20px 18px;
  cursor: pointer;
  position: relative;
  overflow: hidden;
  transition: transform .35s ease, box-shadow .35s ease;
}

/* 左侧彩色装饰条 */
.exp-card::before {
  content: '';
  position: absolute;
  left: 0; top: 0; bottom: 0;
  width: 4px;
  background: var(--accent);
  border-radius: 4px 0 0 4px;
}

/* 顶部光晕 */
.exp-card::after {
  content: '';
  position: absolute;
  top: -40px; right: -40px;
  width: 100px; height: 100px;
  border-radius: 50%;
  background: radial-gradient(circle, var(--accent) 0%, transparent 70%);
  opacity: .12;
  transition: opacity .35s;
}

.exp-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 16px 48px rgba(80,100,50,.16);
}
.exp-card:hover::after { opacity: .22; }

.card-period {
  font-family: "Noto Sans SC", sans-serif;
  font-size: .75rem;
  color: var(--accent);
  letter-spacing: .08em;
  margin-bottom: 8px;
  font-weight: 600;
}
.card-icon {
  font-size: 1.6rem;
  margin-bottom: 8px;
  display: block;
  line-height: 1;
}
.card-title {
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--text);
  margin-bottom: 4px;
  letter-spacing: .02em;
}
.card-org {
  font-family: "Noto Sans SC", sans-serif;
  font-size: .8rem;
  color: #aaa;
  margin-bottom: 10px;
}
.card-desc {
  font-family: "Noto Sans SC", sans-serif;
  font-size: .85rem;
  color: #777;
  line-height: 1.65;
  margin-bottom: 14px;
}
.card-cta {
  font-family: "Noto Sans SC", sans-serif;
  font-size: .8rem;
  color: var(--accent);
  font-weight: 600;
  letter-spacing: .05em;
  transition: letter-spacing .3s;
}
.exp-card:hover .card-cta {
  letter-spacing: .12em;
}

/* ── 向下滚动提示 ── */
.scroll-hint {
  margin-top: 56px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  font-family: "Noto Sans SC", sans-serif;
  font-size: .85rem;
  color: #bbb;
  letter-spacing: .12em;
  animation: floatHint 2.8s ease-in-out infinite;
}
.arrow-down {
  width: 20px; height: 20px;
  border-right: 2px solid #ccc;
  border-bottom: 2px solid #ccc;
  transform: rotate(45deg);
}
@keyframes floatHint {
  0%,100% { transform: translateY(0); }
  50%      { transform: translateY(8px); }
}

/* ── 响应式 ── */
@media (max-width: 768px) {
  .stages-wrap {
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
  }
  .ground-line { display: none; }
  .plant-wrap { width: 140px; height: 140px; }
  .plant-canvas { width: 140px; height: 140px; }
}
@media (max-width: 480px) {
  .stages-wrap { grid-template-columns: 1fr 1fr; gap: 14px; }
  .timeline-screen { padding: 60px 20px 80px; }
}
</style>

