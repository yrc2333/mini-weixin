<route lang="jsonc" type="home">
{
  "layout": "default",
  "style": {
    "navigationStyle": "custom"
  }
}
</route>

<script lang="ts" setup>
import { computed, onUnmounted, ref } from 'vue'

// 番茄时钟状态
const isRunning = ref(false)
const currentTime = ref(45 * 60) // 调整为45分钟(单位:秒)
const workDuration = 45 * 60 // 工作时间45分钟
const isWorkMode = ref(true) // 保持工作模式
const timer = ref<any>()

// 添加主题状态
const isDarkMode = ref(false)

// 添加当前时间状态（用于桌面时钟）
const currentTimeOfDay = ref(new Date())

// 控制按钮显示状态
const showButtons = ref(false)
const buttonTimer = ref<any>()

// 格式化时间显示
const formattedTime = computed(() => {
  const minutes = Math.floor(currentTime.value / 60)
  const seconds = currentTime.value % 60
  return `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`
})

// 计算进度百分比
const progressPercentage = computed(() => {
  return ((workDuration - currentTime.value) / workDuration) * 100
})

// 格式化当前时间显示（用于桌面时钟）
const formattedCurrentTime = computed(() => {
  const hours = currentTimeOfDay.value.getHours().toString().padStart(2, '0')
  const minutes = currentTimeOfDay.value.getMinutes().toString().padStart(2, '0')
  const seconds = currentTimeOfDay.value.getSeconds().toString().padStart(2, '0')
  return `${hours}:${minutes}:${seconds}`
})

// 格式化日期显示（用于桌面时钟）
const formattedCurrentDate = computed(() => {
  const date = currentTimeOfDay.value
  const year = date.getFullYear()
  const month = (date.getMonth() + 1).toString().padStart(2, '0')
  const day = date.getDate().toString().padStart(2, '0')
  const daysOfWeek = ['日', '一', '二', '三', '四', '五', '六']
  const dayOfWeek = daysOfWeek[date.getDay()]
  return `${year}年${month}月${day}日 星期${dayOfWeek}`
})

// 开始/暂停功能
function toggleTimer() {
  if (isRunning.value) {
    // 暂停计时器
    if (timer.value) {
      clearInterval(timer.value)
      timer.value = null
    }
  }
  else {
    // 开始计时器
    timer.value = setInterval(() => {
      if (currentTime.value > 0) {
        currentTime.value--
      }
      else {
        // 时间到，重置计时器
        if (timer.value) {
          clearInterval(timer.value)
          timer.value = null
        }
        resetTimer()
      }
    }, 1000)
  }
  isRunning.value = !isRunning.value
}

// 重置计时器
function resetTimer() {
  if (timer.value) {
    clearInterval(timer.value)
    timer.value = null
  }
  isRunning.value = false
  currentTime.value = workDuration
}

// 切换主题
function toggleTheme() {
  isDarkMode.value = !isDarkMode.value
}

// 组件卸载时清理定时器
onUnmounted(() => {
  if (timer.value) {
    clearInterval(timer.value)
  }
  if (buttonTimer.value) {
    clearTimeout(buttonTimer.value)
  }
})

// 更新当前时间（用于桌面时钟）
const timeUpdater = setInterval(() => {
  currentTimeOfDay.value = new Date()
}, 1000)

// 显示按钮并设置3秒后隐藏
function showButtonsTemporarily() {
  showButtons.value = true

  if (buttonTimer.value) {
    clearTimeout(buttonTimer.value)
  }

  buttonTimer.value = setTimeout(() => {
    showButtons.value = false
  }, 3000)
}

// 组件卸载时清理时间更新器
onUnmounted(() => {
  clearInterval(timeUpdater)
})

function hdPlayed() {
  const videoContext = uni.createVideoContext('myVideo')
  videoContext.requestFullScreen()
}

// 添加退出小程序功能
function exitApp() {
  // #ifdef MP-WEIXIN
  uni.exitMiniProgram()
  // #endif
}
</script>

<template>
  <video
    id="myVideo"
    src="https://www.w3schools.com/html/movie.mp4"
    :controls="false"
    :autoplay="true"
    :muted="true"
    :loop="true"
    class="h-vh w-full"
    @play="hdPlayed"
    @click="showButtonsTemporarily"
  >
    <!-- 横屏专用番茄时钟 -->
    <cover-view
      class="absolute z-10 h-full w-full flex flex-col items-center justify-around overflow-hidden p-4"
      :class="isDarkMode ? 'bg-gray-900' : 'bg-blue-50'"
      @click="showButtonsTemporarily"
    >
      <!-- 主题切换按钮移到左上角并调整大小 -->
      <cover-view
        v-if="showButtons && !isRunning"
        class="absolute left-4 top-4 z-20 h-8 w-8 flex items-center justify-center rounded-full shadow-md backdrop-blur-sm transition-colors"
        :class="isDarkMode ? 'bg-gray-700 text-yellow-300' : 'bg-white/80 text-gray-700'"
        @click.stop="toggleTheme"
      >
        <cover-view v-if="!isDarkMode" class="text-lg">
          🌙
        </cover-view>
        <cover-view v-else class="text-lg">
          ☀️
        </cover-view>
      </cover-view>

      <!-- 添加退出按钮到右上角 -->
      <cover-view
        v-if="showButtons && !isRunning"
        class="absolute right-4 top-4 z-20 h-8 w-8 flex items-center justify-center rounded-full bg-red-500 text-white shadow-md backdrop-blur-sm transition-colors"
        @click.stop="exitApp"
      >
        <cover-view class="text-lg">
          ✕
        </cover-view>
      </cover-view>

      <!-- 桌面时钟 -->
      <cover-view class="flex flex-col items-center justify-center">
        <cover-view
          class="mb-2 text-6xl font-bold font-mono"
          :class="isDarkMode ? 'text-white' : 'text-gray-800'"
          style="min-width: 300rpx; text-align: center;"
        >
          {{ formattedCurrentTime }}
        </cover-view>
        <cover-view
          class="text-lg font-mono"
          :class="isDarkMode ? 'text-gray-300' : 'text-gray-600'"
          style="min-width: 400rpx; text-align: center;"
        >
          {{ formattedCurrentDate }}
        </cover-view>
      </cover-view>

      <!-- 番茄时钟控制按钮 -->
      <cover-view v-if="!isRunning" class="flex items-center justify-center">
        <cover-view
          class="rounded-full px-6 py-3 text-white font-bold shadow-lg transition-all"
          :class="isRunning
            ? 'bg-red-500 hover:bg-red-600'
            : 'bg-green-500 hover:bg-green-600'"
          @click.stop="toggleTimer"
        >
          {{ isRunning ? '暂停番茄时钟' : '开始番茄时钟' }}
        </cover-view>
      </cover-view>

      <!-- 番茄时钟进度条 (仅在开始后显示) -->
      <cover-view v-if="isRunning" class="max-w-md w-4/5">
        <cover-view class="h-4 overflow-hidden rounded-full bg-gray-200">
          <cover-view
            class="h-full bg-red-500 transition-all duration-1000 ease-linear"
            :style="{ width: `${progressPercentage}%` }"
          />
        </cover-view>
      </cover-view>

    </cover-view>

  </video>
</template>

<style lang="scss" scoped>

</style>
