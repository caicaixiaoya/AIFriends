<script setup>
import Photo from "@/views/create/character/components/Photo.vue";
import Name from "@/views/create/character/components/Name.vue";
import Profile from "@/views/create/character/components/Profile.vue";
import BackgroundImage from "@/views/create/character/components/BackgroundImage.vue";
import {onMounted, ref, useTemplateRef} from "vue";
import {base64ToFile} from "@/js/utils/base64_to_file.js";
import api from "@/js/http/api.js";
import {useRoute, useRouter} from "vue-router";
import {useUserStore} from "@/stores/user.js";

const user = useUserStore()
const router = useRouter()
const route = useRoute()
const characterId = route.params.character_id
const character = ref(null)
const isLoading = ref(false)
const errorMessage = ref('')

onMounted(async () => {
  try {
    const res = await api.get('/api/create/character/get_single/', {
      params: {
        character_id: characterId,
      }
    })

    const data = res.data
    if (data.result === 'success') {
      character.value = data.character
    }
  } catch (err) {
    errorMessage.value = '加载角色信息失败'
  }
})

const photoRef = useTemplateRef('photo-ref')
const nameRef = useTemplateRef('name-ref')
const profileRef = useTemplateRef('profile-ref')
const backgroundImageRef = useTemplateRef('background-image-ref')

async function handleUpdate() {
  const photo = photoRef.value.myPhoto
  const name = nameRef.value.myName?.trim()
  const profile = profileRef.value.myProfile?.trim()
  const backgroundImage = backgroundImageRef.value.myBackgroundImage

  errorMessage.value = ''

  if (!photo) {
    errorMessage.value = '头像不能为空'
  } else if (!name) {
    errorMessage.value = '名字不能为空'
  } else if (!profile) {
    errorMessage.value = '角色介绍不能为空'
  } else if (!backgroundImage) {
    errorMessage.value = '聊天背景不能为空'
  } else {
    isLoading.value = true
    const formData = new FormData()
    formData.append('character_id', characterId)
    formData.append('name', name)
    formData.append('profile', profile)

    if (photo !== character.value.photo) {
      formData.append('photo', base64ToFile(photo, 'photo.png'))
    }
    if (backgroundImage !== character.value.background_image) {
      formData.append('background_image', base64ToFile(backgroundImage, 'background_image.png'))
    }

    try {
      const res = await api.post('/api/create/character/update/', formData)
      const data = res.data
      if (data.result === 'success') {
        await router.push({
          name: 'user-space-index',
          params: {
            user_id: user.id,
          }
        })
      } else {
        errorMessage.value = data.result
      }
    } catch (err) {
      errorMessage.value = '网络错误，请稍后重试'
    } finally {
      isLoading.value = false
    }
  }
}
</script>

<template>
  <!-- 全屏固定容器，禁止滚动 -->
  <div class="bg-linear-to-br from-purple-50 via-white to-blue-50 py-7 px-3 overflow-hidden">
    <div v-if="character" class="flex justify-center items-start h-full overflow-hidden">

      <!-- 主卡片 - 固定高度，flex列布局 -->
      <div class="card bg-white shadow-2xl w-full max-w-2xl rounded-2xl border border-gray-100 max-h-[88vh] flex flex-col">

        <!-- 顶部装饰条 - 固定 -->
        <div class="h-2 bg-linear-to-r from-purple-500 via-pink-500 to-blue-500 shrink-0"></div>

        <!-- 内容区域 - 可滚动但隐藏滚动条 -->
        <div class="card-body p-8 overflow-y-auto scrollbar-hide flex-1">

          <!-- 标题区域 - 固定 -->
          <div class="flex items-center gap-4 mb-4 shrink-0">
            <div class="w-14 h-14 rounded-2xl bg-linear-to-br from-purple-500 to-blue-500 flex items-center justify-center shadow-lg">
              <i class="fas fa-edit text-white text-2xl"></i>
            </div>
            <div>
              <h3 class="text-2xl font-bold bg-linear-to-r from-purple-600 to-blue-600 bg-clip-text text-transparent">
                更新角色
              </h3>
              <p class="text-sm text-gray-500 mt-1">修改你的角色信息</p>
            </div>
          </div>

          <!-- 表单内容 - 可滚动部分 -->
          <div class="space-y-6">

            <!-- 基本信息卡片 -->
            <div class="bg-gray-50 rounded-xl p-2 border border-gray-100 shrink-0">
              <div class="flex items-center gap-2 mb-2">
                <i class="fas fa-info-circle text-purple-500 text-sm"></i>
                <span class="text-sm font-medium text-gray-700">基本信息</span>
              </div>
              <div class="space-y-4">
                <Photo ref="photo-ref" :photo="character.photo" />
                <Name ref="name-ref" :name="character.name" />
              </div>
            </div>

            <!-- 角色描述卡片 -->
            <div class="bg-gray-50 rounded-xl p-2 border border-gray-100 shrink-0">
              <Profile ref="profile-ref" :profile="character.profile" />
            </div>

            <!-- 背景设置卡片 -->
            <div class="bg-gray-50 rounded-xl p-2 border border-gray-100 shrink-0">
              <BackgroundImage ref="background-image-ref" :backgroundImage="character.background_image" />
            </div>

            <!-- 错误提示 -->
            <div v-if="errorMessage"
                 class="flex items-center gap-3 bg-red-50 text-red-600 px-4 py-4 rounded-xl border border-red-200 animate-pulse flex-shrink-0">
              <i class="fas fa-exclamation-circle text-red-500"></i>
              <span class="text-sm font-medium">{{ errorMessage }}</span>
            </div>

            <!-- 按钮区域 -->
            <div class="flex flex-col items-center gap-4 pt-6 shrink-0">
              <button
                @click="handleUpdate"
                :disabled="isLoading"
                class="btn w-72 h-12 rounded-xl bg-linear-to-r from-purple-500 to-blue-500
                       hover:from-purple-600 hover:to-blue-600 border-0 text-white font-medium text-lg
                       shadow-lg hover:shadow-xl transition-all duration-300
                       disabled:opacity-50 disabled:cursor-not-allowed
                       flex items-center justify-center gap-3"
              >
                <span>保存修改</span>
              </button>

              <p class="text-xs text-gray-400 flex items-center gap-2">
                <i class="fas fa-shield-alt text-purple-400"></i>
                更新后角色信息将立即生效
              </p>
            </div>

          </div>
        </div>
      </div>
    </div>

    <!-- 加载中状态 -->
    <div v-else class="flex justify-center items-center h-full">
      <div class="flex flex-col items-center gap-4">
        <div class="w-16 h-16 rounded-full border-4 border-purple-200 border-t-purple-500 animate-spin"></div>
        <p class="text-gray-500 font-medium">加载角色信息中...</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 隐藏滚动条的通用类 */
.scrollbar-hide {
  -ms-overflow-style: none;  /* IE and Edge */
  scrollbar-width: none;     /* Firefox */
}

.scrollbar-hide::-webkit-scrollbar {
  display: none;  /* Chrome, Safari, Opera */
}

/* 卡片入场动画 */
.card {
  animation: slideUp 0.5s ease-out;
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 错误提示动画 */
@keyframes gentlePulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.8;
  }
}

.animate-pulse {
  animation: gentlePulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}

/* 旋转动画 */
@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

.animate-spin {
  animation: spin 1s linear infinite;
}

/* 输入区域悬停效果 */
.bg-gray-50 {
  transition: all 0.3s ease;
}

.bg-gray-50:hover {
  border-color: #cbd5e0;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
}

/* 确保整个页面没有滚动条 */
html, body {
  overflow: hidden;
}
</style>