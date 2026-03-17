<script setup>
const props = defineProps(['character'])
</script>

<template>
  <!-- 角色信息卡片 - 左上角定位 -->
  <div class="
    absolute left-5 top-4 z-20
    flex items-center gap-2.5
    px-2.5 py-1.5 pr-4
    bg-black/40 backdrop-blur-md
    rounded-full
    border border-white/15
    shadow-lg
    hover:bg-black/50
    hover:border-white/25
    hover:shadow-xl
    hover:scale-105
    transition-all duration-300
    group
  ">
    <!-- 头像区域 -->
    <div class="relative">
      <!-- 头像光晕效果 -->
      <div class="absolute inset-0 rounded-full bg-gradient-to-r from-blue-400/30 to-purple-400/30 blur-md opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>

      <!-- 头像 -->
      <div class="avatar">
        <div class="w-8 rounded-full ring-2 ring-white/20 group-hover:ring-white/40 transition-all duration-300">
          <img
            :src="character.photo"
            :alt="character.name"
            class="object-cover w-full h-full"
          />
        </div>
      </div>
    </div>

    <!-- 角色名称 -->
    <h3 class="
      text-white text-sm font-medium
      max-w-[100px] line-clamp-1
      group-hover:text-transparent group-hover:bg-clip-text
      group-hover:bg-gradient-to-r group-hover:from-blue-300 group-hover:to-purple-300
      transition-all duration-300
    ">
      {{ character.name }}
    </h3>
  </div>
</template>

<style scoped>
/* 头像图片适配 */
.avatar img {
  object-fit: cover;
  width: 100%;
  height: 100%;
}

/* 文本截断 */
.line-clamp-1 {
  display: -webkit-box;
  -webkit-line-clamp: 1;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
</style>