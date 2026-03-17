<script setup>
import {ref, useTemplateRef} from "vue";
import {useUserStore} from "@/stores/user.js";
import UpdateIcon from "@/components/character/icons/UpdateIcon.vue";
import RemoveIcon from "@/components/character/icons/RemoveIcon.vue";
import api from "@/js/http/api.js";
import ChatField from "@/components/character/chat_field/ChatField.vue";
import {useRouter} from "vue-router";

const props = defineProps(['character','canEdit', 'canRemoveFriend', 'friendId'])
const isHover = ref(false)
const user = useUserStore()
const emit = defineEmits(['remove'])
const chatFieldRef = useTemplateRef('chat-field-ref')
const friend = ref(null)
const router = useRouter()

async function openChatField() {
  if(!user.isLogin()){
    await router.replace({name: 'login-index'})
  }
  else{
    try{
      const res = await api.post('/api/friend/get_or_create/', {
        character_id: props.character.id,
      })
      const data = res.data
      if(data.result === 'success'){
        friend.value = data.friend
        chatFieldRef.value.showModal()

      }
    }
    catch (err){
    }
  }
}

async function handleRemoveCharacter() {
  try{
    const res = await api.post('/api/create/character/remove/', {
      character_id: props.character.id,
    })
    if(res.data.result === 'success'){
      emit('remove', props.character.id)
    }
  }
  catch(e){
  }
}

async function handleRemoveFriend() {
  try{
    const res = await api.post('/api/friend/remove/', {
      friend_id: props.friendId,
    })
    if(res.data.result === 'success'){
      emit('remove', props.friendId)
    }
  }
  catch(e){
  }
}

</script>

<template>
  <div v-if="character" class="group rounded-2xl">
    <!-- 主卡片容器 -->
    <div
      class="relative cursor-pointer rounded-2xl overflow-hidden shadow-lg hover:shadow-2xl transition-all duration-500  w-full"
      @mouseover="isHover = true"
      @mouseleave="isHover = false"
      @click="openChatField"
    >

      <!-- 背景图容器 -->
      <div class="relative h-100 overflow-hidden  w-full">
        <!-- 背景图片 -->
        <img
          :src="character.background_image"
          :alt="character.name"
          class="w-full h-full object-cover transition-transform duration-700 ease-out"
          :class="{'scale-110': isHover}"
        >

        <!-- 渐变遮罩 - 从下到上的黑色渐变 -->
        <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/40 to-transparent"></div>

        <!-- 额外光晕效果 -->
        <div
          class="absolute inset-0 bg-gradient-to-br from-purple-500/20 to-blue-500/20 opacity-0 transition-opacity duration-500"
          :class="{'opacity-100': isHover}"
        ></div>
      </div>

      <!-- 操作按钮 - 编辑和删除 -->
      <div
        v-if="canEdit && props.character.author.user_id === user.id"
        class="absolute top-4 right-4 flex gap-2 transition-all duration-300"
        :class="{'opacity-100 translate-y-0': isHover, 'opacity-0 -translate-y-2': !isHover}"
      >
        <RouterLink
          @click.stop
          :to="{name:'update-character', params:{character_id:character.id}}"
          class="btn btn-circle btn-sm bg-white/90 backdrop-blur-sm hover:bg-white border-0 shadow-lg hover:shadow-xl transition-all duration-300 group/edit z-20"
          title="编辑角色"
        >
          <UpdateIcon class="w-4 h-4 text-gray-600 group-hover/edit:text-purple-500 transition-colors"></UpdateIcon>
        </RouterLink>
        <button
          @click.stop="handleRemoveCharacter"
          class="btn btn-circle btn-sm bg-white/90 backdrop-blur-sm hover:bg-white border-0 shadow-lg hover:shadow-xl transition-all duration-300 group/remove z-20"
          title="删除角色"
        >
          <RemoveIcon class="w-4 h-4 text-gray-600 group-hover/remove:text-red-500 transition-colors"></RemoveIcon>
        </button>
      </div>

       <div
        v-if="canRemoveFriend && props.friendId"
        @click.stop
        class="absolute top-1/12 -translate-y-1/2 right-1/20 flex gap-3 transition-all duration-500 ease-out z-20"
        :class="{
          'opacity-100 translate-x-0': isHover,
          'opacity-0 translate-x-4 pointer-events-none': !isHover
        }"
      >
        <button
          @click.stop="handleRemoveFriend"
          @mousedown.stop
          @mouseup.stop
          class="group/btn relative flex items-center justify-center w-12 h-12 rounded-full bg-linear-to-br from-red-50 to-pink-50 border-2 border-red-100 shadow-md hover:shadow-xl transition-all duration-300 overflow-hidden cursor-pointer"
          title="移除好友"
          type="button"
        >
          <!-- 背景光晕效果 -->
          <div class="absolute inset-0 bg-linear-to-br from-red-400/20 to-pink-400/20 opacity-0 group-hover/btn:opacity-100 transition-opacity duration-300"></div>

          <!-- 图标 -->
          <div class="relative z-10 transform group-hover/btn:scale-110 group-hover/btn:rotate-12 transition-transform duration-300">
            <RemoveIcon class="w-5 h-5 text-red-500 group-hover/btn:text-red-600 transition-colors"></RemoveIcon>
          </div>

          <!-- 悬停时的红色光环 -->
          <div class="absolute inset-0 rounded-full border-2 border-red-400/0 group-hover/btn:border-red-400/50 transition-all duration-300 scale-100 group-hover/btn:scale-125"></div>
        </button>
      </div>

      <!-- 角色头像和名称区域 -->
      <div class="absolute left-4 right-4 bottom-24">
        <!-- 头像和名称行 -->
        <div class="flex items-end gap-3 mb-3">
          <div class="avatar ring-4 ring-white/80 rounded-full shadow-xl">
            <div class="w-14 rounded-full border-2 border-white">
              <img :src="character.photo" :alt="character.name" class="object-cover">
            </div>
          </div>
          <div class="flex-1">
            <h3 class="text-xl font-bold text-white drop-shadow-lg line-clamp-1 break-all">
              {{ character.name }}
            </h3>
          </div>
        </div>

        <!-- 角色简介 -->
        <div class="bg-black/30 backdrop-blur-sm rounded-xl p-3 border border-white/20 w-full">
          <p class="text-sm text-white/90 leading-relaxed line-clamp-3 break-all">
            {{ character.profile }}
          </p>
        </div>
      </div>

      <!-- 底部装饰条 -->
      <div class="absolute bottom-0 left-0 right-0 h-1 bg-linear-to-r from-purple-500 via-pink-500 to-blue-500"></div>
    </div>

    <!-- 作者信息区域 -->
    <div class="mt-3 px-2">
      <RouterLink
        :to="{name:'user-space-index', params:{user_id:character.author.user_id}}"
        class="flex items-center gap-3 group/author transition-all duration-300 hover:translate-x-1"
      >
        <div class="avatar ring-2 ring-purple-200 rounded-full">
          <div class="w-8 rounded-full border-2 border-white">
            <img :src="character.author.photo" :alt="character.author.username" class="object-cover">
          </div>
        </div>
        <div class="flex-1">
          <div class="text-sm font-medium text-gray-700 group-hover/author:text-purple-600 transition-colors line-clamp-1">
            {{ character.author.username }}
          </div>
          <div class="text-xs text-gray-400">创作者</div>
        </div>
        <i class="fas fa-chevron-right text-gray-400 text-xs group-hover/author:text-purple-400 group-hover/author:translate-x-1 transition-all"></i>
      </RouterLink>
    </div>
    <ChatField ref="chat-field-ref" :friend="friend"></ChatField>
  </div>
</template>

<style scoped>
/* 卡片入场动画 */
.group {
  animation: fadeIn 0.5s ease-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 悬停时的光晕效果 */
.group:hover .bg-gradient-to-br {
  opacity: 1;
}

/* 头像悬停效果 */
.avatar img {
  transition: transform 0.3s ease;
}

.avatar:hover img {
  transform: scale(1.1);
}

/* 操作按钮动画 */
.btn {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

/* 角色简介区域的滚动条美化（如果需要） */
.bg-black\/30::-webkit-scrollbar {
  width: 4px;
}

.bg-black\/30::-webkit-scrollbar-track {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 2px;
}

.bg-black\/30::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.3);
  border-radius: 2px;
}

.bg-black\/30::-webkit-scrollbar-thumb:hover {
  background: rgba(255, 255, 255, 0.5);
}

/* 确保文字在深色背景上可读 */
.text-white {
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

/* 卡片整体悬停效果 */
.group:hover .shadow-lg {
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
}
</style>