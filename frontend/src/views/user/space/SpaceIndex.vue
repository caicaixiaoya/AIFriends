<script setup>
import UserInfoField from "@/views/user/space/components/UserInfoField.vue";
import {computed, nextTick, onBeforeUnmount, onMounted, ref, useTemplateRef, watch} from "vue";
import api from "@/js/http/api.js";
import {useRoute} from "vue-router";
import Character from "@/components/character/Character.vue";
import {useUserStore} from "@/stores/user.js";

const userProfile = ref(null)
const characters = ref([])
const isLoading = ref(false)
const hasCharacters = ref(true)
const sentinelRef = useTemplateRef('sentinel-ref')
const user = useUserStore()
const route = useRoute()

function reset(){
  userProfile.value = null
  characters.value = []
  isLoading.value = false
  hasCharacters.value = true
  loadMore()
}

watch(() => route.params.user_id,  () => {
  reset()
})

// 计算属性判断是否是当前用户的主页
const isCurrentUser = computed(() => {
  return user.id === parseInt(route.params.user_id)
})


function checkSentinelVisible() {
  if (!sentinelRef.value) return false

  const rect = sentinelRef.value.getBoundingClientRect()
  return rect.top < window.innerHeight && rect.bottom > 0
}

async function loadMore(){
  if(isLoading.value || !hasCharacters.value) return
  isLoading.value = true

  let newCharacters = []
  try{
    const res = await api.get('/api/create/character/get_list/', {
      params: {
        items_count: characters.value.length,
        user_id: route.params.user_id,
      }
    })
    const data = res.data
    if(data.result === 'success'){
      userProfile.value = data.user_profile
      newCharacters = data.characters
    }
  }
  catch(e){
    console.error('加载角色失败:', e)
  }
  finally {
    isLoading.value = false
    if(newCharacters.length === 0){
      hasCharacters.value = false
    }
    else{
      characters.value.push(...newCharacters)
      await nextTick()
      if(checkSentinelVisible()) {
        await loadMore()
      }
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
    root: null,
    rootMargin: '20px',  // 增加预加载距离
    threshold: 0.1
  })

  if (sentinelRef.value) {
    observer.observe(sentinelRef.value)
  }
})

function removeCharacter(characterId){
  characters.value = characters.value.filter(character => character.id !== characterId)
}

onBeforeUnmount(() => {
  observer?.disconnect()
})
</script>

<template>
  <div class="min-h-screen bg-linear-to-br from-purple-50 via-white to-blue-50 py-8 px-4">
    <div class="max-w-7xl mx-auto">

      <!-- 用户信息卡片区域 -->
      <div class="mb-8 transform transition-all duration-500 hover:scale-[1.01]">
        <UserInfoField
          v-if="userProfile"
          :userProfile="userProfile"
          class="shadow-xl rounded-2xl border border-gray-100 overflow-hidden"
        />
      </div>

      <!-- 角色列表区域 -->
      <div v-if="characters.length > 0" class="space-y-6">

        <!-- 标题和统计 -->
        <div class="flex items-center justify-between px-2">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-xl bg-linear-to-br from-purple-500 to-blue-500 flex items-center justify-center shadow-md">
              <i class="fas fa-robot text-white text-lg"></i>
            </div>
            <div>
              <h2 class="text-xl font-bold text-gray-800">创作的角色</h2>
              <p class="text-sm text-gray-500">共 {{ characters.length }} 个角色</p>
            </div>
          </div>

          <!-- 装饰性统计卡片 -->
          <div class="bg-white/80 backdrop-blur-sm px-4 py-2 rounded-full shadow-sm border border-gray-100">
            <span class="text-sm text-gray-600">
              <i class="fas fa-star text-yellow-400 mr-1"></i>
              最新创作
            </span>
          </div>
        </div>

        <!-- 角色网格 -->

        <div class="grid grid-cols-[repeat(auto-fill,minmax(240px,1fr))] gap-9 mt-12 justify-items-center w-full px-9">
          <Character
            v-for="character in characters"
            :key="character.id"
            :character="character"
            :canEdit="true"
            @remove="removeCharacter"
            class="transform transition-all duration-300 hover:scale-105 hover:shadow-2xl w-full"
          />
        </div>
      </div>

      <!-- 空状态显示 -->
      <div v-else-if="!isLoading && characters.length === 0"
           class="flex flex-col items-center justify-center py-16 px-4 bg-white/50 backdrop-blur-sm rounded-2xl border-2 border-dashed border-gray-200">

        <!-- 当前用户的空状态 -->
        <div v-if="isCurrentUser" class="flex flex-col items-center justify-center">
        <!-- 修复圆形图标容器 -->
        <div class="w-24 h-24 rounded-full bg-linear-to-br from-purple-100 to-blue-100 flex items-center justify-center mb-4">
          <i class="fas fa-robot text-4xl text-purple-400"></i>
        </div>

        <h3 class="text-xl font-bold text-gray-700 mb-2 text-center">还没有创作角色</h3>
        <p class="text-gray-500 text-center mb-6">点击下方按钮开始创建你的第一个角色吧</p>

        <router-link
          :to="{ name: 'create-index' }"
          class="btn bg-linear-to-r from-purple-500 to-blue-500 hover:from-purple-600 hover:to-blue-600 border-0 text-white px-8 py-3 rounded-xl shadow-lg hover:shadow-xl transition-all duration-300"
        >
          创建新角色
        </router-link>
        </div>
        <!-- 其他用户的空状态 -->
        <div v-else>
            <div class="flex flex-col items-center justify-center w-full">
              <!-- 圆形图标 -->
              <div class="w-24 h-24 rounded-full bg-linear-to-br from-purple-100 to-blue-100 flex items-center justify-center mb-4">
                <i class="fas fa-robot text-4xl text-purple-400"></i>
              </div>

              <!-- 文字内容 -->
              <h3 class="text-xl font-bold text-gray-700 mb-2 text-center">暂无创作角色</h3>
              <p class="text-gray-500 text-center">该用户还没有创建任何角色</p>
            </div>

        </div>



      </div>




      <!-- 加载状态和哨兵元素 -->
      <div class="flex flex-col items-center mt-12">
        <!-- 哨兵元素 - 用于无限滚动触发 -->
        <div
          ref="sentinel-ref"
          class="h-4 w-32 rounded-full bg-linear-to-r from-transparent via-purple-200 to-transparent opacity-50"
        ></div>

        <!-- 加载中动画 -->
        <div v-if="isLoading" class="flex items-center gap-3 mt-6">
          <div class="flex gap-2">
            <div class="w-3 h-3 rounded-full bg-purple-400 animate-bounce" style="animation-delay: 0s"></div>
            <div class="w-3 h-3 rounded-full bg-blue-400 animate-bounce" style="animation-delay: 0.2s"></div>
            <div class="w-3 h-3 rounded-full bg-indigo-400 animate-bounce" style="animation-delay: 0.4s"></div>
          </div>
          <span class="text-gray-500 font-medium">加载更多角色...</span>
        </div>

        <!-- 没有更多数据提示 -->
        <div v-else-if="!hasCharacters && characters.length > 0"
             class="flex flex-col items-center mt-6">
          <div class="w-16 h-0.5 bg-linear-to-r from-transparent via-gray-300 to-transparent mb-3"></div>
          <p class="text-gray-400 flex items-center gap-2">
            <i class="fas fa-check-circle text-green-400"></i>
            已经到底了
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 弹跳动画 */
@keyframes bounce {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
}

.animate-bounce {
  animation: bounce 1s infinite;
}

/* 渐变背景动画 */
.bg-gradient-to-br {
  background-size: 200% 200%;
  animation: gradientShift 15s ease infinite;
}

@keyframes gradientShift {
  0% {
    background-position: 0% 0%;
  }
  50% {
    background-position: 100% 100%;
  }
  100% {
    background-position: 0% 0%;
  }
}

/* 卡片入场动画 */
.grid > * {
  animation: fadeInUp 0.6s ease-out forwards;
  opacity: 0;
}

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

/* 为每个卡片设置不同的动画延迟 */
.grid > *:nth-child(1) { animation-delay: 0.1s; }
.grid > *:nth-child(2) { animation-delay: 0.2s; }
.grid > *:nth-child(3) { animation-delay: 0.3s; }
.grid > *:nth-child(4) { animation-delay: 0.4s; }
.grid > *:nth-child(5) { animation-delay: 0.5s; }
.grid > *:nth-child(6) { animation-delay: 0.6s; }
.grid > *:nth-child(7) { animation-delay: 0.7s; }
.grid > *:nth-child(8) { animation-delay: 0.8s; }

/* 自定义滚动条（可选，更美观） */
::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

::-webkit-scrollbar-track {
  background: #f1f5f9;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb {
  background: linear-gradient(to bottom, #a78bfa, #60a5fa);
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: linear-gradient(to bottom, #8b5cf6, #3b82f6);
}
</style>