<script setup>
defineProps(['userProfile'])
</script>

<template>
  <div v-if="userProfile"
       class="relative bg-white rounded-2xl shadow-xl overflow-hidden border border-gray-100
              transform transition-all duration-500 hover:shadow-2xl hover:-translate-y-1">

    <!-- 顶部渐变装饰条 -->
    <div class="h-2 bg-linear-to-r from-purple-500 via-pink-500 to-blue-500"></div>

    <div class="p-6 flex gap-8 items-center">

      <!-- 头像区域 - 添加光环效果 -->
      <div class="relative">
        <!-- 头像光环 -->
        <div class="absolute inset-0 rounded-full bg-linear-to-r from-purple-500 to-blue-500 blur-md opacity-30 group-hover:opacity-50"></div>

        <div class="avatar relative ring-4 ring-white shadow-xl">
          <div class="w-40 rounded-full border-4 border-white">
            <img
              :src="userProfile.photo"
              :alt="userProfile.username"
              class="object-cover w-full h-full transition-transform duration-500 hover:scale-110"
            />
          </div>
        </div>


      </div>

      <!-- 用户信息区域 -->
      <div class="flex-1 space-y-3">
        <!-- 用户名和徽章 -->
        <div class="flex items-center gap-3">
          <h2 class="text-3xl font-bold bg-gradient-to-r from-purple-600 to-blue-600 bg-clip-text text-transparent line-clamp-1">
            {{ userProfile.username }}
          </h2>
        </div>

        <!-- 用户ID和统计信息 -->
        <div class="flex items-center gap-6 text-gray-600">
          <div class="flex items-center gap-2">
            <i class="fas fa-id-card text-purple-400"></i>
            <span class="text-sm">AIFriends号：{{ userProfile.id }}</span>
          </div>
          <div class="flex items-center gap-2">
            <i class="fas fa-calendar-alt text-blue-400"></i>
            <span class="text-sm">加入于 {{ new Date(userProfile.create_time).toLocaleDateString('zh-CN') }}</span>
          </div>
        </div>

        <!-- 个人简介卡片 -->
        <div class="bg-gray-50 rounded-xl p-4 border border-gray-100 mt-3">
          <div class="flex items-start gap-2">
            <i class="fas fa-quote-left text-purple-400 text-sm mt-1"></i>
            <p class="text-sm text-gray-600 leading-relaxed line-clamp-3 break-all">
              {{ userProfile.profile || '这个人很懒，还没有填写简介' }}
            </p>
            <i class="fas fa-quote-right text-purple-400 text-sm mt-1 self-end"></i>
          </div>
        </div>

      </div>

    </div>

    <!-- 底部波浪装饰 -->
    <div class="h-1 bg-gradient-to-r from-purple-500/20 via-pink-500/20 to-blue-500/20"></div>
  </div>
</template>

<style scoped>
/* 头像悬停效果 */
.avatar:hover img {
  transform: scale(1.1);
}

/* 渐变文字动画 */
.bg-gradient-to-r {
  background-size: 200% auto;
  animation: gradient 3s ease infinite;
}

@keyframes gradient {
  0%, 100% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
}

/* 光环动画 */
@keyframes pulse-ring {
  0% {
    transform: scale(0.8);
    opacity: 0.5;
  }
  50% {
    transform: scale(1.1);
    opacity: 0.3;
  }
  100% {
    transform: scale(0.8);
    opacity: 0.5;
  }
}

.absolute.inset-0.rounded-full {
  animation: pulse-ring 3s infinite;
}

/* 卡片入场动画 */
.user-card {
  animation: slideIn 0.6s ease-out;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 统计卡片悬停效果 */
.bg-purple-50, .bg-blue-50, .bg-indigo-50 {
  transition: all 0.3s ease;
}

.bg-purple-50:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 20px -5px rgba(168, 85, 247, 0.3);
}

.bg-blue-50:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 20px -5px rgba(59, 130, 246, 0.3);
}

.bg-indigo-50:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 20px -5px rgba(99, 102, 241, 0.3);
}
</style>