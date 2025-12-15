<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

const colorMode = useColorMode()
const mouseX = ref('50%')
const mouseY = ref('50%')
const isDesktop = ref(false)

// 使用 computed 確保響應式更新
const isDark = computed(() => colorMode.value === 'dark')

const handleMouseMove = (e: MouseEvent) => {
  // 直接使用像素值
  mouseX.value = `${e.clientX}px`
  mouseY.value = `${e.clientY}px`
}

onMounted(() => {
  // 檢測是否為桌面裝置
  isDesktop.value = window.matchMedia('(min-width: 768px)').matches
  
  if (isDesktop.value) {
    window.addEventListener('mousemove', handleMouseMove, { passive: true })
    console.log('聚光燈效果已啟用', '主題:', colorMode.value) // Debug log
  }
})

onUnmounted(() => {
  window.removeEventListener('mousemove', handleMouseMove)
})
</script>

<template>
  <div 
    class="fixed inset-0 pointer-events-none overflow-hidden"
    style="z-index: -1"
    :style="{
      '--mouse-x': mouseX,
      '--mouse-y': mouseY
    }"
  >
    <!-- 網格背景層 -->
    <div 
      class="absolute inset-0 bg-grid"
      :class="isDark ? 'bg-grid-dark' : 'bg-grid-light'"
    />
    
    <!-- 聚光燈層 (桌面版會跟隨滑鼠，手機版固定中央) -->
    <div 
      class="absolute inset-0"
      :class="[
        isDesktop ? 'spotlight-desktop' : 'spotlight-mobile',
        isDark ? 'spotlight-dark' : 'spotlight-light'
      ]"
    />
  </div>
</template>

<style scoped>
/* 深色主題背景 + 極細微網格 */
.bg-grid-dark {
  background-color: #0a0a0a;
  background-image: 
    linear-gradient(rgba(255, 255, 255, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
  background-size: 50px 50px;
}

/* 淺色主題背景 + 極細微網格 */
.bg-grid-light {
  background-color: #fafafa;
  background-image: 
    linear-gradient(rgba(0, 0, 0, 0.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 0, 0, 0.05) 1px, transparent 1px);
  background-size: 50px 50px;
}

/* 手機版：固定在中央的聚光燈 - 深色主題 */
.spotlight-mobile.spotlight-dark {
  background: radial-gradient(
    circle 800px at 50% 50%,
    rgba(6, 182, 212, 0.15) 0%,
    transparent 60%
  );
}

/* 手機版：固定在中央的聚光燈 - 淺色主題 */
.spotlight-mobile.spotlight-light {
  background: radial-gradient(
    circle 800px at 50% 50%,
    rgba(251, 191, 36, 0.2) 0%,
    transparent 60%
  );
}

/* 桌面版：跟隨滑鼠的聚光燈 - 深色主題 */
.spotlight-desktop.spotlight-dark {
  background: radial-gradient(
    circle 330px at var(--mouse-x) var(--mouse-y),
    rgba(6, 182, 212, 0.25) 0%,
    rgba(14, 165, 233, 0.15) 25%,
    rgba(6, 182, 212, 0.08) 50%,
    transparent 70%
  );
  will-change: background;
}

/* 桌面版：跟隨滑鼠的聚光燈 - 淺色主題 */
.spotlight-desktop.spotlight-light {
  background: radial-gradient(
    circle 330px at var(--mouse-x) var(--mouse-y),
    rgba(251, 191, 36, 0.25) 0%,
    rgba(245, 158, 11, 0.18) 25%,
    rgba(251, 191, 36, 0.1) 50%,
    transparent 70%
  );
  will-change: background;
}
</style>
