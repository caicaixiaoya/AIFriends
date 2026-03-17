<script setup>
import {nextTick, onBeforeMount, onMounted, ref, useTemplateRef, watch} from "vue";
import api from "@/js/http/api.js";
import Character from "@/components/character/Character.vue";
import {useRoute} from "vue-router";

const characters = ref([])
const isLoading = ref(false)
const hasCharacters = ref(true)
const sentinelRef = useTemplateRef('sentinel-ref')
const route = useRoute()

function checkSentinelVisible() {  // 判断哨兵是否能被看到
  if (!sentinelRef.value) return false

  const rect = sentinelRef.value.getBoundingClientRect()
  return rect.top < window.innerHeight && rect.bottom > 0
}

async function loadMore(){
  if(isLoading.value || !hasCharacters.value) return
  isLoading.value = true
  let newCharacters = []
  try{
    const res = await api.get('api/homepage/index/',{
      params: {
        items_count: characters.value.length,
        search_query: route.query.q || '',
      }
    })
    const data = res.data
    if(data.result === 'success'){
      newCharacters = data.characters
    }
  }catch (e) {
  }
  finally {
    isLoading.value = false
    if(newCharacters.length === 0){
      hasCharacters.value = false
    }
    else{
      characters.value.push(...newCharacters)
      await nextTick()

      if(checkSentinelVisible()){}
      await loadMore()
    }
  }
}

let observer = null
onMounted(async () => {
  await loadMore()

  observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      if(entry.isIntersecting) {
        loadMore()
      }
    })
  }, {
    root: null, rootMargin: '2px', threshold: 0
  })
  observer.observe(sentinelRef.value)
})

function reset() {
  characters.value = []
  isLoading.value = false
  hasCharacters.value = true
  loadMore()
}

watch(() => route.query.q, newQ => {
  reset()
})

onBeforeMount(() => {
  observer?.disconnect()
})
</script>

<template>
  <div class="min-h-screen bg-linear-to-b from-gray-50 to-white">
    <!-- 页面标题区域（可选，如果不需要可以删除） -->
    <div class="container mx-auto px-4 pt-8 pb-4">
      <div class="flex items-center justify-between">
        <h1 class="text-3xl font-bold bg-linear-to-r from-blue-600 to-purple-600 bg-clip-text text-transparent">
          探索角色
        </h1>
        <div v-if="route.query.q" class="text-gray-600">
          搜索：<span class="font-semibold text-blue-600">"{{ route.query.q }}"</span>
        </div>
      </div>
    </div>

    <!-- 角色网格 -->
    <div class="container mx-auto px-4 pb-12">
      <div
        v-if="characters.length > 0"
        class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 xl:grid-cols-6 gap-4 md:gap-6 auto-rows-fr"
      >
        <Character
          v-for="character in characters"
          :key="character.id"
          :character="character"
          class="transform transition-all duration-300 hover:-translate-y-1 hover:shadow-xl"
        />
      </div>

      <!-- 空状态 -->
      <div
        v-else-if="!isLoading && characters.length === 0"
        class="flex flex-col items-center justify-center py-20"
      >
        <div class="w-24 h-24 mb-6 text-gray-300 flex justify-center">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M14.828 14.828a4 4 0 01-5.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
        </div>
        <h3 class="text-xl font-semibold text-gray-700 mb-2">暂无角色</h3>
        <p class="text-gray-500">试试搜索其他关键词吧</p>
      </div>

      <!-- 哨兵元素（用于触发加载更多） -->
      <div ref="sentinel-ref" class="h-4 w-full"></div>

      <!-- 加载状态 -->
      <div v-if="isLoading" class="flex flex-col items-center justify-center py-8">
        <div class="relative">
          <!-- 旋转动画 -->
          <div class="w-12 h-12 border-4 border-blue-200 border-t-blue-600 rounded-full animate-spin"></div>
        </div>
        <p class="text-gray-500 mt-4 text-sm">加载中...</p>
      </div>

      <!-- 没有更多数据 -->
      <div
        v-else-if="!hasCharacters && characters.length > 0"
        class="flex flex-col items-center justify-center py-8"
      >
        <div class="w-16 h-16 mb-4 text-gray-300">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M5 13l4 4L19 7" />
          </svg>
        </div>
        <p class="text-gray-500 text-sm">—— 已经到底了 ——</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 网格动画 */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.grid > * {
  animation: fadeInUp 0.5s ease-out;
  animation-fill-mode: both;
}

/* 为每个元素设置不同的动画延迟 */
.grid > *:nth-child(3n+1) { animation-delay: 0.1s; }
.grid > *:nth-child(3n+2) { animation-delay: 0.2s; }
.grid > *:nth-child(3n+3) { animation-delay: 0.3s; }

/* 自定义滚动条样式（可选） */
::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

::-webkit-scrollbar-track {
  background: #f1f1f1;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb {
  background: #c1c1c1;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: #a8a8a8;
}
</style>