<template>
  <section class="gallery-screen" id="gallery-screen">
    <!-- 标题 -->
    <div class="gallery-header" ref="galleryHeaderRef">
      <h2 class="gallery-title">作品画廊</h2>
      <p class="gallery-sub">每一件作品，都是一次自然与设计的对话</p>
    </div>

    <!-- 筛选标签 -->
    <div class="filter-bar" ref="filterBarRef">
      <button
        v-for="tag in filterTags"
        :key="tag"
        class="filter-btn"
        :class="{ active: activeTag === tag }"
        @click="setFilter(tag)"
      >
        {{ tag }}
      </button>
    </div>

    <!-- 瀑布流画廊 -->
    <div class="gallery-grid" ref="gridRef">
      <div
        v-for="(work, i) in filteredWorks"
        :key="work.id"
        class="gallery-card"
        :class="`card-size-${work.size}`"
        :ref="el => { if(el) cardRefs[i] = el }"
        @click="$emit('open-modal', work.modal)"
        @mouseenter="onCardEnter($event)"
        @mouseleave="onCardLeave($event)"
      >
        <!-- 封面图 -->
        <div class="card-cover" :style="{ background: work.gradient }">
          <div class="cover-icon">{{ work.icon }}</div>
          <!-- 悬停遮罩 -->
          <div class="card-hover-mask">
            <span class="hover-label">查看详情</span>
          </div>
        </div>
        <!-- 信息区 -->
        <div class="card-info">
          <div class="card-tags">
            <span
              v-for="t in work.tags"
              :key="t"
              class="tag-chip"
            >{{ t }}</span>
          </div>
          <h3 class="card-name">{{ work.name }}</h3>
          <p class="card-brief">{{ work.brief }}</p>
        </div>
      </div>
    </div>

    <!-- 底部留白 -->
    <div class="gallery-footer" ref="footerRef">
      <div class="footer-leaf">🍃</div>
      <p>持续创作中 · 更多作品即将呈现</p>
    </div>
  </section>
</template>

<script setup>
import { ref, computed, watch, nextTick, onMounted, onUnmounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

defineEmits(['open-modal'])

// ── 数据 ────────────────────────────────────────
const filterTags = ['全部', '品牌设计', '网页设计', '包装设计', '插画', '摄影']
const activeTag  = ref('全部')

const works = [
  {
    id: 1,
    size: 'large',
    gradient: 'linear-gradient(135deg, #8FAF72 0%, #5A7A40 100%)',
    icon: '🌿',
    name: '品牌视觉重塑',
    brief: '有机护肤品牌全套视觉系统，草本色彩提炼',
    tags: ['品牌设计'],
    modal: {
      title: '品牌视觉重塑',
      period: '2023',
      content: '为某有机护肤品牌设计的全套视觉系统，从品牌理念出发，提取草本植物的自然色彩，构建了一套以"纯净"与"治愈"为核心的视觉语言。包含 Logo 设计、色彩规范、字体系统、包装延展及数字端应用规范，共计 60 余页品牌手册。',
      tags: ['品牌设计', 'Logo', '色彩系统', '包装延展']
    }
  },
  {
    id: 2,
    size: 'medium',
    gradient: 'linear-gradient(135deg, #C4A882 0%, #8B6840 100%)',
    icon: '📦',
    name: '极简包装设计',
    brief: '环保再生纸 × 盲文排版，回归本质',
    tags: ['包装设计'],
    modal: {
      title: '极简包装设计',
      period: '2023',
      content: '采用环保再生纸与大豆油墨印刷，结合盲文与极简排版，让包装回归保护与传达的本质。项目荣获 2023 年度绿色设计奖提名，并在多个设计媒体上获得专题报道。',
      tags: ['包装设计', '环保', '极简主义']
    }
  },
  {
    id: 3,
    size: 'medium',
    gradient: 'linear-gradient(135deg, #7AB8D4 0%, #3A7898 100%)',
    icon: '🖥️',
    name: '自然系网页设计',
    brief: '散点透视 × 留白艺术，沉浸式展馆体验',
    tags: ['网页设计'],
    modal: {
      title: '自然系网页设计',
      period: '2022',
      content: '摒弃传统网格布局，采用散点透视与留白艺术，打造沉浸式的线上艺术展馆体验。项目上线后用户平均停留时长提升 2.4 倍，跳出率降低 38%。',
      tags: ['网页设计', 'UI/UX', '沉浸式体验']
    }
  },
  {
    id: 4,
    size: 'large',
    gradient: 'linear-gradient(135deg, #D4A8C4 0%, #9A6888 100%)',
    icon: '📖',
    name: '插画绘本《寻》',
    brief: '水彩 × 彩铅，寻找内心理想乡的温暖故事',
    tags: ['插画'],
    modal: {
      title: '插画绘本《寻》',
      period: '2023',
      content: '历时半年创作的个人绘本，使用水彩与彩铅结合，讲述一个关于寻找内心理想乡的温暖故事。全书共 48 页，已在国内独立出版平台发售，首批 500 册于两周内售罄。',
      tags: ['插画', '绘本', '水彩', '独立出版']
    }
  },
  {
    id: 5,
    size: 'small',
    gradient: 'linear-gradient(135deg, #A8C4A8 0%, #5A7A5A 100%)',
    icon: '📷',
    name: '摄影集《微光》',
    brief: '清晨森林光影，定格最细腻的瞬间',
    tags: ['摄影'],
    modal: {
      title: '摄影集《微光》',
      period: '2024',
      content: '记录清晨森林中的光影变化，定格自然界中最细腻动人的瞬间。历时三个月，辗转云南、贵州、浙江三地拍摄，共收录 60 张精选作品，已在线上画廊展出。',
      tags: ['摄影', '自然', '光影']
    }
  },
  {
    id: 6,
    size: 'small',
    gradient: 'linear-gradient(135deg, #C4C4A8 0%, #8A8A60 100%)',
    icon: '✏️',
    name: '字体设计实验',
    brief: '汉字结构与自然形态的融合探索',
    tags: ['品牌设计'],
    modal: {
      title: '字体设计实验',
      period: '2024',
      content: '以自然界的枝叶、水流、岩石纹理为灵感，探索汉字结构与自然形态融合的可能性。目前已完成"春夏秋冬"四字的实验性字体设计，并在设计论坛引发广泛讨论。',
      tags: ['字体设计', '汉字', '实验性']
    }
  },
  {
    id: 7,
    size: 'medium',
    gradient: 'linear-gradient(135deg, #D4B896 0%, #A07848 100%)',
    icon: '🏮',
    name: '文创产品设计',
    brief: '传统纹样的现代转译，连接古今审美',
    tags: ['品牌设计', '包装设计'],
    modal: {
      title: '文创产品设计',
      period: '2024',
      content: '受某博物馆委托，将馆藏文物中的传统纹样进行现代转译，开发了一系列文创产品。包含丝巾、笔记本、马克杯等品类，首发当日销售额突破 50 万元。',
      tags: ['文创', '传统纹样', '产品设计']
    }
  },
  {
    id: 8,
    size: 'large',
    gradient: 'linear-gradient(135deg, #98C4D4 0%, #4A8898 100%)',
    icon: '🌊',
    name: '品牌动态视觉',
    brief: '流体动画 × 品牌色彩，赋予品牌生命力',
    tags: ['品牌设计', '网页设计'],
    modal: {
      title: '品牌动态视觉',
      period: '2024',
      content: '为某科技公司设计的品牌动态视觉系统，以流体动画诠释品牌"流动与创新"的核心理念。包含品牌片头、社交媒体动态模板及网站 Banner 动效，全套交付物超过 200 个文件。',
      tags: ['动态设计', '品牌', '动效']
    }
  }
]

const filteredWorks = computed(() => {
  if (activeTag.value === '全部') return works
  return works.filter(w => w.tags.includes(activeTag.value))
})

// ── Refs ────────────────────────────────────────
const galleryHeaderRef = ref(null)
const filterBarRef     = ref(null)
const gridRef          = ref(null)
const footerRef        = ref(null)
const cardRefs         = ref([])

// ── 筛选切换动画 ────────────────────────────────
function setFilter(tag) {
  if (activeTag.value === tag) return
  activeTag.value = tag

  nextTick(() => {
    gsap.fromTo(cardRefs.value,
      { y: 24, opacity: 0, scale: 0.96 },
      {
        y: 0, opacity: 1, scale: 1,
        duration: 0.5,
        ease: 'power2.out',
        stagger: 0.07
      }
    )
  })
}

// ── 卡片悬停 ────────────────────────────────────
function onCardEnter(e) {
  gsap.to(e.currentTarget, {
    y: -8, scale: 1.02,
    duration: 0.35, ease: 'power2.out'
  })
}
function onCardLeave(e) {
  gsap.to(e.currentTarget, {
    y: 0, scale: 1,
    duration: 0.35, ease: 'power2.out'
  })
}

// ── 滚动入场 ────────────────────────────────────
onMounted(() => {
  gsap.set(galleryHeaderRef.value, { y: 40, opacity: 0 })
  gsap.set(filterBarRef.value,     { y: 20, opacity: 0 })
  gsap.set(footerRef.value,        { opacity: 0 })

  // 标题入场
  gsap.to(galleryHeaderRef.value, {
    y: 0, opacity: 1, duration: 0.9, ease: 'power2.out',
    scrollTrigger: {
      trigger: '#gallery-screen',
      start: 'top 72%',
      once: true
    }
  })

  // 筛选栏入场
  gsap.to(filterBarRef.value, {
    y: 0, opacity: 1, duration: 0.7, ease: 'power2.out',
    scrollTrigger: {
      trigger: filterBarRef.value,
      start: 'top 80%',
      once: true
    }
  })

  // 卡片逐个入场
  nextTick(() => {
    gsap.fromTo(cardRefs.value,
      { y: 50, opacity: 0 },
      {
        y: 0, opacity: 1,
        duration: 0.7,
        ease: 'power2.out',
        stagger: 0.1,
        scrollTrigger: {
          trigger: gridRef.value,
          start: 'top 78%',
          once: true
        }
      }
    )
  })

  // 底部入场
  gsap.to(footerRef.value, {
    opacity: 1, duration: 1,
    scrollTrigger: {
      trigger: footerRef.value,
      start: 'top 90%',
      once: true
    }
  })
})

onUnmounted(() => {
  ScrollTrigger.getAll().forEach(t => t.kill())
})
</script>

<style scoped>
.gallery-screen {
  min-height: 100vh;
  padding: 100px 60px 120px;
  background: linear-gradient(to bottom, #F0EBE0 0%, #FAF9F6 100%);
}

/* ── 标题区 ── */
.gallery-header {
  text-align: center;
  margin-bottom: 48px;
}
.gallery-title {
  font-size: 2.6rem;
  font-weight: 900;
  letter-spacing: .08em;
  color: var(--text);
  margin-bottom: 10px;
}
.gallery-sub {
  font-family: "Noto Sans SC", sans-serif;
  font-size: 1rem;
  color: #aaa;
  letter-spacing: .12em;
}

/* ── 筛选栏 ── */
.filter-bar {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 52px;
}
.filter-btn {
  font-family: "Noto Sans SC", sans-serif;
  font-size: .85rem;
  padding: 7px 20px;
  border-radius: 999px;
  border: 1.5px solid #ddd;
  background: transparent;
  color: #999;
  cursor: pointer;
  letter-spacing: .06em;
  transition: all .28s ease;
}
.filter-btn:hover {
  border-color: var(--green-2);
  color: var(--green-2);
}
.filter-btn.active {
  background: var(--green-2);
  border-color: var(--green-2);
  color: #fff;
  box-shadow: 0 4px 14px rgba(90,122,64,.28);
}

/* ── 瀑布流网格 ── */
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 200px;
  gap: 20px;
  max-width: 1100px;
  margin: 0 auto 60px;
}

/* 卡片尺寸变体 */
.card-size-large  { grid-row: span 2; }
.card-size-medium { grid-row: span 1; }
.card-size-small  { grid-row: span 1; }

/* ── 单张卡片 ── */
.gallery-card {
  border-radius: 16px;
  overflow: hidden;
  cursor: pointer;
  background: var(--card-bg);
  box-shadow: 0 4px 20px rgba(0,0,0,.06);
  display: flex;
  flex-direction: column;
  transition: box-shadow .35s ease;
  will-change: transform;
}
.gallery-card:hover {
  box-shadow: 0 12px 40px rgba(80,100,50,.15);
}

/* 封面区 */
.card-cover {
  flex: 1;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  min-height: 120px;
}
.cover-icon {
  font-size: 3rem;
  filter: drop-shadow(0 4px 12px rgba(0,0,0,.15));
  transition: transform .4s ease;
  z-index: 1;
}
.gallery-card:hover .cover-icon {
  transform: scale(1.15) translateY(-4px);
}

/* 悬停遮罩 */
.card-hover-mask {
  position: absolute;
  inset: 0;
  background: rgba(0,0,0,.32);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity .35s ease;
  z-index: 2;
}
.gallery-card:hover .card-hover-mask { opacity: 1; }
.hover-label {
  font-family: "Noto Sans SC", sans-serif;
  font-size: .9rem;
  color: #fff;
  letter-spacing: .15em;
  border: 1px solid rgba(255,255,255,.6);
  padding: 7px 20px;
  border-radius: 999px;
}

/* 信息区 */
.card-info {
  padding: 14px 16px 16px;
  background: var(--card-bg);
}
.card-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  margin-bottom: 7px;
}
.tag-chip {
  font-family: "Noto Sans SC", sans-serif;
  font-size: .72rem;
  padding: 2px 9px;
  border-radius: 999px;
  background: rgba(90,122,64,.1);
  color: var(--green-3);
  letter-spacing: .04em;
}
.card-name {
  font-size: .98rem;
  font-weight: 700;
  color: var(--text);
  margin-bottom: 4px;
  letter-spacing: .02em;
}
.card-brief {
  font-family: "Noto Sans SC", sans-serif;
  font-size: .8rem;
  color: #999;
  line-height: 1.5;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* ── 底部 ── */
.gallery-footer {
  text-align: center;
  margin-top: 20px;
}
.footer-leaf {
  font-size: 2rem;
  margin-bottom: 12px;
  animation: sway 3s ease-in-out infinite;
}
.gallery-footer p {
  font-family: "Noto Sans SC", sans-serif;
  font-size: .9rem;
  color: #bbb;
  letter-spacing: .15em;
}
@keyframes sway {
  0%,100% { transform: rotate(-8deg); }
  50%      { transform: rotate(8deg); }
}

/* ── 响应式 ── */
@media (max-width: 900px) {
  .gallery-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  .gallery-screen { padding: 80px 30px 100px; }
}
@media (max-width: 560px) {
  .gallery-grid {
    grid-template-columns: 1fr;
    grid-auto-rows: 260px;
  }
  .card-size-large,
  .card-size-medium,
  .card-size-small { grid-row: span 1; }
  .gallery-screen { padding: 60px 16px 80px; }
}
</style>
