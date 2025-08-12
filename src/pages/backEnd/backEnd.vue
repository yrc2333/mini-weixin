<route lang="jsonc" type="home">
{
  "layout": "default",
  "style": {
    "navigationBarTitleText": "后台管理",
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
})
</script>

<template>
  <view
    class="backEnd relative min-h-screen flex flex-col items-center justify-center overflow-hidden p-4"
    :class="isDarkMode ? 'bg-gray-900' : 'bg-blue-50'"
  >
    <!-- 主题切换按钮 -->
    <button
      class="absolute left-4 top-12 z-20 h-10 w-10 flex items-center justify-center rounded-full shadow-md backdrop-blur-sm transition-colors"
      :class="isDarkMode ? 'bg-gray-700 text-yellow-300' : 'bg-white/80 text-gray-700'"
      @click="toggleTheme"
    >
      <text v-if="!isDarkMode" class="text-xl">🌙</text>
      <text v-else class="text-xl">☀️</text>
    </button>

    <!-- 背景装饰元素 -->
    <view
      class="absolute left-10 top-10 h-24 w-24 rounded-full opacity-50"
      :class="isDarkMode ? 'bg-blue-800' : 'bg-blue-200'"
    />
    <view
      class="absolute bottom-20 right-10 h-32 w-32 rounded-full opacity-50"
      :class="isDarkMode ? 'bg-indigo-800' : 'bg-indigo-200'"
    />
    <view
      class="absolute right-1/4 top-1/3 h-16 w-16 rounded-full opacity-50"
      :class="isDarkMode ? 'bg-purple-800' : 'bg-purple-200'"
    />

    <view
      class="relative z-10 max-w-md w-full border rounded-3xl p-8 shadow-xl backdrop-blur-sm"
      :class="isDarkMode ? 'bg-gray-800/90 border-gray-700' : 'bg-white/80 border-white'"
    >
      <!-- 标题区域 -->
      <view class="mb-8 text-center">
        <text
          class="text-3xl font-bold"
          :class="isDarkMode ? 'text-white' : 'text-gray-800'"
        >
          番茄时钟
        </text>
        <view
          class="mx-auto mt-2 h-1 w-20 rounded-full"
          :class="isDarkMode ? 'bg-blue-400' : 'bg-blue-400'"
        />
      </view>

      <!-- 模式指示器 -->
      <view class="mb-8 flex justify-center">
        <view
          class="rounded-xl px-6 py-3 shadow-md transition-all duration-300"
          :class="isWorkMode ? 'bg-red-500 text-white' : 'bg-gray-200 text-gray-700'"
        >
          <text class="text-lg font-semibold">学习模式</text>
        </view>
      </view>

      <!-- 时间显示 -->
      <view class="relative mb-8 text-center">
        <view class="absolute inset-0 flex items-center justify-center">
          <view
            class="h-64 w-64 rounded-full opacity-50"
            :class="isDarkMode ? 'bg-red-900/50' : 'bg-red-50'"
          />
        </view>
        <text
          class="relative text-7xl font-bold font-mono"
          :class="isWorkMode ? 'text-red-500' : 'text-green-500'"
        >
          {{ formattedTime }}
        </text>
      </view>

      <!-- 进度条 -->
      <view class="mb-10 px-4">
        <view
          class="h-4 overflow-hidden rounded-full"
          :class="isDarkMode ? 'bg-gray-700' : 'bg-gray-200'"
        >
          <view
            class="h-full rounded-full bg-red-400 transition-all duration-1000 ease-out"
            :style="{ width: `${progressPercentage}%` }"
          />
        </view>
      </view>

      <!-- 控制按钮 -->
      <view class="mb-6 flex justify-center space-x-6">
        <button
          class="h-16 w-16 flex transform items-center justify-center rounded-full text-white font-semibold shadow-lg transition-all duration-300 active:scale-95 hover:scale-105"
          :class="isRunning ? 'bg-yellow-500' : 'bg-blue-600'"
          @click="toggleTimer"
        >
          <!-- 修改按钮显示内容，使用更清晰的图标 -->
          <text v-if="!isRunning && currentTime === workDuration" class="text-2xl" style="line-height: 1; margin-left: 2rpx;">▶</text>
          <text v-else-if="isRunning" class="text-2xl" style="line-height: 1; margin-left: 2rpx;">⏸</text>
          <text v-else class="text-2xl" style="line-height: 1; margin-left: 2rpx;">↻</text>
        </button>
      </view>

      <!-- 功能说明 -->
      <view class="mt-8 text-center text-sm" :class="isDarkMode ? 'text-gray-400' : 'text-gray-500'">
        <text>专注学习45分钟</text>
      </view>
    </view>
  </view>
</template>

<style lang="scss" scoped>
//
</style>
