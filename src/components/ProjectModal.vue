<template>
  <Teleport to="body">
    <Transition name="modal">
      <div
        v-if="visible"
        class="modal-overlay"
        @click.self="$emit('close')"
      >
        <div class="modal-box">
          <!-- 关闭按钮 -->
          <button class="close-btn" @click="$emit('close')">
            <span></span><span></span>
          </button>

          <!-- 顶部装饰条 -->
          <div class="modal-bar"></div>

          <!-- 内容 -->
          <div class="modal-body">
            <div class="modal-meta">
              <span class="modal-period" v-if="data.period">
                {{ data.period }}
              </span>
            </div>
            <h2 class="modal-title">{{ data.title }}</h2>
            <p class="modal-content-text">{{ data.description }}</p>

            <!-- 标签 -->
            <div class="modal-tags" v-if="data.tags && data.tags.length">
              <span
                v-for="tag in data.tags"
                :key="tag"
                class="modal-tag"
              >
                {{ tag }}
              </span>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup>
defineProps({
  visible: { type: Boolean, default: false },
  data:    { type: Object,  default: () => ({}) }
})
defineEmits(['close'])
</script>

<style scoped>
/* ── 遮罩层 ── */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(240, 235, 224, 0.75);
  backdrop-filter: blur(14px);
  -webkit-backdrop-filter: blur(14px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 999;
  padding: 24px;
}

/* ── 弹窗主体 ── */
.modal-box {
  position: relative;
  background: rgba(255, 255, 255, 0.96);
  border-radius: 20px;
  width: 100%;
  max-width: 640px;
  max-height: 80vh;
  overflow-y: auto;
  box-shadow:
    0 24px 64px rgba(80, 100, 50, 0.14),
    0 2px 8px rgba(0, 0, 0, 0.04);
  scrollbar-width: none;
}
.modal-box::-webkit-scrollbar { display: none; }

/* ── 顶部彩色装饰条 ── */
.modal-bar {
  height: 5px;
  border-radius: 20px 20px 0 0;
  background: linear-gradient(
    to right,
    var(--green-1),
    var(--green-2),
    var(--green-3),
    var(--green-4)
  );
}

/* ── 关闭按钮 ── */
.close-btn {
  position: absolute;
  top: 18px;
  right: 20px;
  width: 32px;
  height: 32px;
  border: none;
  background: rgba(0, 0, 0, 0.06);
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 5px;
  transition: background .25s, transform .25s;
  z-index: 10;
}
.close-btn:hover {
  background: rgba(0, 0, 0, 0.12);
  transform: rotate(90deg);
}
.close-btn span {
  display: block;
  width: 14px;
  height: 1.5px;
  background: #888;
  border-radius: 2px;
}
.close-btn span:first-child {
  transform: translateY(3.25px) rotate(45deg);
}
.close-btn span:last-child {
  transform: translateY(-3.25px) rotate(-45deg);
}

/* ── 内容区 ── */
.modal-body {
  padding: 32px 40px 40px;
}

.modal-meta {
  margin-bottom: 10px;
}
.modal-period {
  font-family: "Noto Sans SC", sans-serif;
  font-size: .8rem;
  color: var(--green-2);
  font-weight: 600;
  letter-spacing: .1em;
  background: rgba(90, 122, 64, .08);
  padding: 3px 12px;
  border-radius: 999px;
}

.modal-title {
  font-size: 1.8rem;
  font-weight: 900;
  color: var(--text);
  letter-spacing: .04em;
  margin-bottom: 20px;
  line-height: 1.3;
}

.modal-content-text {
  font-family: "Noto Sans SC", sans-serif;
  font-size: .95rem;
  color: #666;
  line-height: 1.9;
  margin-bottom: 28px;
}

/* ── 标签组 ── */
.modal-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
.modal-tag {
  font-family: "Noto Sans SC", sans-serif;
  font-size: .78rem;
  padding: 4px 14px;
  border-radius: 999px;
  border: 1.5px solid rgba(90, 122, 64, .25);
  color: var(--green-3);
  letter-spacing: .05em;
  transition: all .25s;
}
.modal-tag:hover {
  background: var(--green-2);
  border-color: var(--green-2);
  color: #fff;
}

/* ── 过渡动画 ── */
.modal-enter-active,
.modal-leave-active {
  transition: opacity .35s ease;
}
.modal-enter-active .modal-box,
.modal-leave-active .modal-box {
  transition: transform .4s cubic-bezier(.34, 1.56, .64, 1), opacity .35s ease;
}
.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}
.modal-enter-from .modal-box {
  transform: translateY(40px) scale(0.96);
  opacity: 0;
}
.modal-leave-to .modal-box {
  transform: translateY(20px) scale(0.97);
  opacity: 0;
}

/* ── 响应式 ── */
@media (max-width: 560px) {
  .modal-body { padding: 24px 22px 32px; }
  .modal-title { font-size: 1.4rem; }
}
</style>
