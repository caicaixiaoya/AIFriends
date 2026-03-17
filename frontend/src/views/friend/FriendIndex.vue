<script setup>
import {nextTick, onBeforeUnmount, onMounted, ref, useTemplateRef} from "vue";
import {useUserStore} from "@/stores/user.js";
import api from "@/js/http/api.js";
import Character from "@/components/character/Character.vue";

const friends = ref([])
const isLoading = ref(false)
const hasFriends = ref(true)
const sentinelRef = useTemplateRef('sentinel-ref')

function checkSentinelVisible() {  // 判断哨兵是否能被看到
  if (!sentinelRef.value) return false

  const rect = sentinelRef.value.getBoundingClientRect()
  return rect.top < window.innerHeight && rect.bottom > 0
}

function removeFriend(friendId) {
  friends.value = friends.value.filter(friend => friend.id !== friendId)
}

async function loadMore() {
  if(isLoading.value || !hasFriends.value) return
  isLoading.value = true
  let newFriends = []
  try{
    const res = await api.get('/api/friend/get_list/', {
      params: {
        items_count: friends.value.length,
      }
    })
    const data = res.data
    if(data.result === 'success'){
      newFriends = data.friends
    }
  }
  catch(e){
  }
  finally {
    isLoading.value = false
    if(newFriends.length === 0){
      hasFriends.value = false
    }
    else {
      friends.value.push(...newFriends)
      await nextTick()
      if(checkSentinelVisible()){
        await loadMore()
      }
    }
  }
}

let observer = null
onMounted(async () => {
  await loadMore()  // 加载新元素

  observer = new IntersectionObserver(
    entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          loadMore()
        }
      })
    },
    {root: null, rootMargin: '2px', threshold: 0}
  )

  //监听哨兵元素， 每次哨兵被看到时，都会触发一次
  observer.observe(sentinelRef.value)
})

onBeforeUnmount(() => {
  observer?.disconnect()  // 解绑监听器
})
</script>

<template>
  <div class="min-h-screen bg-gradient-to-b from-pink-50 via-white to-purple-50">
    <!-- 页面头部 -->
    <div class="bg-white/80 backdrop-blur-sm border-b border-gray-100 sticky top-0 z-10">
      <div class="container mx-auto px-4 py-6">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-pink-500 to-purple-500 flex items-center justify-center">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
              </svg>
            </div>
            <div>
              <h1 class="text-2xl font-bold bg-gradient-to-r from-pink-600 to-purple-600 bg-clip-text text-transparent">
                我的好友
              </h1>
              <p class="text-sm text-gray-500 mt-1">与朋友们保持联系</p>
            </div>
          </div>

          <!-- 好友统计 -->
          <div class="bg-pink-50 rounded-full px-4 py-2">
            <span class="text-sm text-pink-600 font-medium">
              {{ friends.length }} 位好友
            </span>
          </div>
        </div>
      </div>
    </div>

    <!-- 好友列表内容 -->
    <div class="container mx-auto px-4 py-8">
      <!-- 空状态 -->
      <div
        v-if="!isLoading && friends.length === 0"
        class="flex flex-col items-center justify-center py-20"
      >
        <div class="w-32 h-32 mb-6 text-pink-200">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
          </svg>
        </div>
        <h3 class="text-xl font-semibold text-gray-700 mb-2">暂无好友</h3>
        <p class="text-gray-500 mb-6">去发现并添加你感兴趣的朋友吧</p>
        <RouterLink
          to="/"
          class="px-6 py-3 bg-gradient-to-r from-pink-500 to-purple-500 text-white rounded-xl font-medium hover:from-pink-600 hover:to-purple-600 shadow-lg hover:shadow-xl transition-all duration-300"
        >
          发现朋友
        </RouterLink>
      </div>

      <!-- 好友网格 -->
      <div
        v-else
        class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 xl:grid-cols-6 gap-4 md:gap-6 auto-rows-fr"
      >
        <div
          v-for="friend in friends"
          :key="friend.id"
          class="transform transition-all duration-300 hover:-translate-y-1"
        >
          <Character
            :character="friend.character"
            :canRemoveFriend="true"
            :friendId="friend.id"
            @remove="removeFriend"
            class="shadow-md hover:shadow-xl transition-shadow duration-300"
          />
        </div>
      </div>

      <!-- 哨兵元素 -->
      <div ref="sentinel-ref" class="h-4 w-full"></div>

      <!-- 加载状态 -->
      <div v-if="isLoading" class="flex flex-col items-center justify-center py-8">
        <div class="relative">
          <!-- 粉紫渐变旋转动画 -->
          <div class="w-12 h-12 rounded-full border-4 border-pink-200 border-t-pink-500 border-r-purple-500 animate-spin"></div>
        </div>
        <p class="text-gray-500 mt-4 text-sm">加载好友中...</p>
      </div>

      <!-- 没有更多数据 -->
      <div
        v-else-if="!hasFriends && friends.length > 0"
        class="flex flex-col items-center justify-center py-12"
      >
        <div class="w-16 h-16 mb-4 text-pink-200">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M5 13l4 4L19 7" />
          </svg>
        </div>
        <p class="text-gray-400 text-sm">—— 已经到底了 ——</p>
      </div>
    </div>

    <!-- 悬浮返回顶部按钮（可选） -->
    <button
      v-show="friends.length > 0"
      @click="window.scrollTo({ top: 0, behavior: 'smooth' })"
      class="fixed bottom-6 right-6 w-12 h-12 rounded-full bg-gradient-to-r from-pink-500 to-purple-500 text-white shadow-lg hover:shadow-xl transition-all duration-300 flex items-center justify-center group"
    >
      <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 group-hover:-translate-y-1 transition-transform duration-300" fill="none" viewBox="0 0 24 24" stroke="currentColor">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 10l7-7m0 0l7 7m-7-7v18" />
      </svg>
    </button>
  </div>
</template>

<style scoped>
/* 卡片入场动画 */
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
.grid > *:nth-child(6n+1) { animation-delay: 0.1s; }
.grid > *:nth-child(6n+2) { animation-delay: 0.2s; }
.grid > *:nth-child(6n+3) { animation-delay: 0.3s; }
.grid > *:nth-child(6n+4) { animation-delay: 0.4s; }
.grid > *:nth-child(6n+5) { animation-delay: 0.5s; }
.grid > *:nth-child(6n+6) { animation-delay: 0.6s; }

/* 自定义滚动条 */
::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

::-webkit-scrollbar-track {
  background: #fce4f0;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb {
  background: linear-gradient(135deg, #f9a8d4, #c084fc);
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: linear-gradient(135deg, #f472b6, #a855f7);
}

/* 玻璃态效果 */
.backdrop-blur-sm {
  backdrop-filter: blur(8px);
}
</style>