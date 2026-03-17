<script setup>
import {useUserStore} from "@/stores/user.js";
import UserSpaceIcon from "@/components/navbar/icons/UserSpaceIcon.vue";
import UserProfileIcon from "@/components/navbar/icons/UserProfileIcon.vue";
import UserLogoutIcon from "@/components/navbar/icons/UserLogoutIcon.vue";
import api from "@/js/http/api.js";
import {useRouter} from "vue-router";

const user = useUserStore()
const router = useRouter()

function closeMenu() {
  const element = document.activeElement
  if (element && element instanceof HTMLElement) element.blur()
}

async function handleLogout() {
  try{
    const res = await api.post('/api/user/account/logout/')
    if(res.data.result === 'success'){
      user.logout()
      await router.push({name: 'homepage-index'})
    }
  }
  catch (err){
  }
}
</script>

<template>
  <div class="dropdown dropdown-end">
    <!-- 头像触发按钮 -->
    <div tabindex="0" role="button" class="avatar btn btn-circle btn-ghost w-12 h-12 mr-6 ring-3 ring-offset-2 ring-transparent hover:ring-blue-300 transition-all duration-300">
      <div class="w-12 rounded-full border-2 border-white shadow-md">
        <img :src="user.photo" alt="" class="object-cover" />
      </div>
    </div>

    <!-- 下拉菜单 -->
    <ul tabindex="0" class="dropdown-content menu bg-white rounded-xl z-50 w-60 p-2 shadow-2xl border border-gray-100 mt-3">

      <!-- 用户信息卡片 -->
      <li class="mb-2">
        <RouterLink
          @click="closeMenu()"
          :to="{name:'user-space-index', params:{user_id:user.id}}"
          class="flex items-center p-4 rounded-lg hover:bg-blue-50 transition-all duration-200"
        >
          <div class="avatar ring-4 ring-blue-200 ring-offset-0 rounded-full" >
            <div class="w-14 rounded-full border-2 border-white shadow-sm">
              <img :src="user.photo" alt="用户头像" class="object-cover" />
            </div>
          </div>
          <div class="ml-4">
            <div class="font-bold text-lg text-gray-800 line-clamp-1 break-all">{{user.username}}</div>
            <div class="text-xs text-gray-500 mt-1">查看个人空间</div>
          </div>
        </RouterLink>
      </li>

      <div class="divider my-1"></div>

      <!-- 菜单项 -->
      <li>
        <RouterLink
          @click="closeMenu()"
          :to="{name:'user-space-index', params:{user_id:user.id}}"
          class="flex items-center gap-3 px-4 py-3 rounded-lg hover:bg-blue-50 hover:text-blue-600 transition-all duration-200 text-gray-700"
        >
          <div class="w-5 h-5 flex items-center justify-center">
            <UserSpaceIcon class="text-gray-500 group-hover:text-blue-500"></UserSpaceIcon>
          </div>
          <span class="font-bold">个人空间</span>
        </RouterLink>
      </li>

      <li>
        <RouterLink
          @click="closeMenu()"
          :to="{name:'profile-index'}"
          class="flex items-center gap-3 px-4 py-3 rounded-lg hover:bg-green-50 hover:text-green-600 transition-all duration-200 text-gray-700"
        >
          <div class="w-5 h-5 flex items-center justify-center">
            <UserProfileIcon class="text-gray-500 group-hover:text-green-500"></UserProfileIcon>
          </div>
          <span class="font-bold">编辑资料</span>
        </RouterLink>
      </li>

      <div class="divider my-1"></div>

      <li>
        <a
          @click="handleLogout()"
          class="flex items-center gap-3 px-4 py-3 rounded-lg hover:bg-red-50 hover:text-red-600 transition-all duration-200 text-gray-700 cursor-pointer"
        >
          <div class="w-5 h-5 flex items-center justify-center">
            <UserLogoutIcon class="text-gray-500 group-hover:text-red-500"></UserLogoutIcon>
          </div>
          <span class="font-bold">退出登录</span>
        </a>
      </li>

    </ul>
  </div>
</template>

<style scoped>
/* 自定义样式优化 */
.avatar img {
  transition: transform 0.3s ease;
}

.avatar:hover img {
  transform: scale(1.05);
}

/* 下拉菜单动画 */
.dropdown-content {
  animation: fadeIn 0.2s ease-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(-8px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 菜单项悬停效果 */
.menu li > *:hover {
  transform: translateX(4px);
}
</style>