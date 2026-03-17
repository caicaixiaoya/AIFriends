<script setup>
import Photo from "@/views/user/profile/components/Photo.vue";
import Username from "@/views/user/profile/components/Username.vue";
import Profile from "@/views/user/profile/components/Profile.vue";
import {useUserStore} from "@/stores/user.js";
import {useTemplateRef} from "vue";
import {ref} from "vue";
import {base64ToFile} from "@/js/utils/base64_to_file.js";
import api from "@/js/http/api.js";
import {useRouter} from "vue-router";

const user = useUserStore()
const router = useRouter()

const photoRef = useTemplateRef('photo-ref')
const usernameRef = useTemplateRef('username-ref')
const profileRef = useTemplateRef('profile-ref')

const errorMessage = ref('')
const isSuccess = ref(false)
const isLoading = ref(false)

async function handleUpdate() {
  const photo = photoRef.value.myPhoto
  const username = usernameRef.value.myUsername.trim()
  const profile = profileRef.value.myProfile.trim()

  errorMessage.value = ''
  isSuccess.value = false

  if(!photo){
    errorMessage.value = '头像不能为空'
  }
  else if(!username){
    errorMessage.value = '用户名不能为空'
  }
  else if(!profile){
    errorMessage.value = '简介不能为空'
  }
  else{
    isLoading.value = true
    const formData = new FormData()
    formData.append('username', username)
    formData.append('profile', profile)
    if(photo !== user.photo){
      formData.append('photo', base64ToFile(photo,'photo.png'))
    }

    try{
      const res = await api.post(`/api/user/profile/update/`, formData)
      const data = res.data
      if(data.result === 'success'){
        user.setUserInfo(data)
        isSuccess.value = true
        setTimeout(() => {
          router.push({
            name: 'user-space-index',
            params: { user_id: user.id }
          })
        })
      }
      else{
        errorMessage.value = data.result
      }
    }
    catch(error){
      console.log(error)
      errorMessage.value = '更新失败，请稍后重试'
    } finally {
      isLoading.value = false
    }
  }
}

// 新增：取消按钮，直接返回
function handleCancel() {
  router.push({
    name: 'user-space-index',
    params: { user_id: user.id }
  })
}

</script>

<template>
  <div class="bg-linear-to-br from-purple-50 via-white to-blue-50 py-7 px-3 overflow-hidden">
    <div class="flex justify-center items-start h-full overflow-hidden">
      <!-- 限制卡片最大高度并添加内部滚动 -->
      <div class="card bg-white shadow-2xl w-full max-w-2xl rounded-2xl border border-gray-100 max-h-[88vh] flex flex-col">

        <!-- 头部装饰 -->
        <div class="h-4 bg-linear-to-r from-blue-500 via-indigo-500 to-purple-500 shrink-0"></div>

        <!-- 内容区域 - 可滚动但隐藏滚动条 -->
        <div class="flex-1 overflow-y-auto scrollbar-hide p-6">

          <!-- 标题区域 -->
          <div class="flex items-center justify-between mb-8 shrink-0">
            <div class="flex items-center gap-3">
              <div class="w-12 h-12 rounded-2xl bg-linear-to-br from-blue-500 to-indigo-500 flex items-center justify-center">
                <i class="fas fa-user-edit text-white text-xl"></i>
              </div>
              <div>
                <h3 class="text-2xl font-bold bg-linear-to-r from-blue-600 to-indigo-600 bg-clip-text text-transparent">
                  编辑资料
                </h3>
                <p class="text-sm text-gray-500 mt-2">修改你的个人信息</p>
              </div>
            </div>

            <!-- 关闭 -->
            <button
              @click="handleCancel"
              class="btn rounded-full w-12 h-12 p-0 border-0
                     bg-white/80 backdrop-blur-sm hover:bg-white
                     shadow-lg hover:shadow-xl
                     text-gray-500 hover:text-gray-700
                     transition-all duration-300
                     focus:outline-none focus:ring-2 focus:ring-blue-300"
            >

              <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
              </svg>

            </button>
          </div>

          <!-- 表单内容 - 使用精确控制 -->
          <div class="flex flex-col gap-5 pb-6">
            <!-- 头像部分 -->
            <div class="bg-gray-50 rounded-xl p-6 border border-gray-100 shrink-0">
              <div class="flex items-center gap-2 mb-6">
                <i class="fas fa-camera text-blue-500 text-sm"></i>
                <span class="text-sm font-medium text-gray-700">头像设置</span>
              </div>
              <photo ref="photo-ref" :photo="user.photo"></photo>
            </div>

            <!-- 用户名部分 -->
            <div class="bg-gray-50 rounded-xl p-6 border border-gray-100 shrink-0">
              <username ref="username-ref" :username="user.username"></username>
            </div>

            <!-- 简介部分 -->
            <div class="bg-gray-50 rounded-xl p-7 border border-gray-100 shrink-0">
              <profile ref="profile-ref" :profile="user.profile"></profile>
            </div>

            <!-- 错误提示 -->
            <div v-if="errorMessage" class="flex items-center gap-3 bg-red-50 text-red-600 px-4 py-3 rounded-xl border border-red-200 shrink-0">
              <i class="fas fa-exclamation-circle text-red-500"></i>
              <span class="text-sm font-medium">{{ errorMessage }}</span>
            </div>

            <!-- 按钮区域 -->
            <div class="flex flex-col items-center gap-3 pt-6 shrink-0">
              <button
                @click="handleUpdate"
                class="btn w-72 h-16 rounded-xl bg-linear-to-r from-blue-500 to-indigo-500 hover:from-blue-600 hover:to-indigo-600 border-0 text-white font-medium text-base shadow-lg hover:shadow-xl transition-all duration-300 disabled:opacity-50 disabled:cursor-not-allowed"
              >
                <span class="flex justify-center text-lg">保存修改</span>
              </button>

              <p class="text-xs text-gray-400 flex items-center gap-1">
                <i class="fas fa-shield-alt text-blue-400"></i>
                您的信息已加密保护
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 完全隐藏滚动条 */
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
}

.scrollbar-hide::-webkit-scrollbar {
  display: none;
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

/* 成功提示动画 */
@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.8;
  }
}

.animate-pulse {
  animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}

/* 确保整个页面没有滚动条 */
html, body {
  overflow: hidden;
}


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

/* 移除之前的旋转动画（未使用） */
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