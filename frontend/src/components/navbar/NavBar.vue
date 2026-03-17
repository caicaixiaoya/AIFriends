<script setup>
import MenuIcon from "@/components/navbar/icons/MenuIcon.vue";
import HomepageIcon from "@/components/navbar/icons/HomepageIcon.vue";
import FriendIcon from "@/components/navbar/icons/FriendIcon.vue";
import CreateIcon from "@/components/navbar/icons/CreateIcon.vue";
import SearchIcon from "@/components/navbar/icons/SearchIcon.vue";
import {computed, ref, watch} from "vue";
import {useRoute, useRouter} from "vue-router";
import {useUserStore} from "@/stores/user.js";
import UserMenu from "@/components/UserMenu.vue";

const user = useUserStore()

const route = useRoute()
const router = useRouter()

const searchQuery = ref('')

watch(()=> route.query.q, newQ => {
  searchQuery.value = newQ || ''
})

function handleSearch() {
  router.push({
    name: 'homepage-index',
    query: {
      q: searchQuery.value
    }
  })


}

// 判断当前路由是否是首页
const isHomepageActive = computed(() => {
  return route.name === 'homepage-index' || route.path === '/'
})

const isFriendActive = computed(() => {
  return route.name === 'friend-index' || route.path.startsWith('/friend/')
})

const isCreateActive = computed(() => {
  return route.name === 'create-index' || route.path.startsWith('/create/')
})



</script>

<template>
  <div class="drawer lg:drawer-open">
    <input id="my-drawer-4" type="checkbox" class="drawer-toggle" />
    <div class="drawer-content">
      <!-- Navbar -->
      <nav class="navbar w-full bg-linear-to-r from-white to-gray-50 shadow-lg border-b border-gray-100">
        <div class="navbar-start">
          <label for="my-drawer-4" aria-label="open sidebar"
                 class="btn btn-square btn-ghost hover:bg-blue-50 hover:text-blue-500 transition-all duration-300">
            <!-- Sidebar toggle icon -->
            <MenuIcon></MenuIcon>
          </label>
          <div class="px-2 font-bold text-xl bg-linear-to-r from-blue-600 to-purple-600 bg-clip-text text-transparent">
            AI朋友
          </div>
        </div>

        <div class="navbar-center w-4/5 max-w-180 flex justify-center">
          <form @submit.prevent="handleSearch" class="join w-4/5 max-w-2xl flex justify-center">
            <input v-model="searchQuery" class="input input-bordered join-item rounded-l-full w-4/5
                        focus:outline-none focus:ring-1 focus:ring-blue-400 focus:border-transparent
                        placeholder:text-gray-400 hover:border-gray-300 transition-all duration-300"
                   placeholder="搜索你感兴趣的朋友" />
            <button class="btn join-item rounded-r-full w-1/6 gap-0
                         bg-linear-to-r from-blue-500 to-purple-500 text-white border-0
                         hover:from-blue-600 hover:to-purple-600 hover:shadow-lg transition-all duration-300">
              <SearchIcon class="w-5 h-5"></SearchIcon>
              搜索
            </button>
          </form>
        </div>

        <div class="navbar-end">
          <RouterLink v-if="user.isLogin()" :to="{name:'create-index'}"
                      :class="[
                        'is-drawer-close:tooltip is-drawer-close:tooltip-right',
                        'py-3 px-4 rounded-xl transition-all duration-100 group',
                        'hover:bg-purple-50 hover:text-purple-600 mr-8',
                        isCreateActive
                          ? 'bg-purple-50 text-purple-600 border-l-4 border-purple-500 font-semibold'
                          : ''
                      ]"
          >
            <CreateIcon
            :class="[
              'transition-transform duration-100',
              isCreateActive ? 'scale-110' : 'group-hover:scale-110'
            ]"
            ></CreateIcon>
            创作
          </RouterLink>
          <RouterLink v-if="user.hasPulledUserInfo && !user.isLogin()" :to="{name:'login-index'}" class="btn btn-ghost text-lg font-medium hover:bg-blue-50 hover:text-blue-600
                       px-6 rounded-full transition-all duration-300">
            登录
          </RouterLink>

          <UserMenu v-else>

          </UserMenu>
        </div>
      </nav>

      <!-- Page content here -->
      <slot></slot>
    </div>

    <div class="drawer-side is-drawer-close:overflow-visible">
      <label for="my-drawer-4" aria-label="close sidebar" class="drawer-overlay"></label>
      <div class="flex min-h-full flex-col items-start
                 bg-linear-to-b from-gray-50 to-white
                 is-drawer-close:w-22 is-drawer-open:w-56
                 border-r border-gray-100">
        <!-- Sidebar content here -->

        <ul class="menu w-full grow p-4 space-y-1">
          <!-- List item -->
          <li>
            <RouterLink
                :to="{name:'homepage-index'}"
                :class="[
                  'is-drawer-close:tooltip is-drawer-close:tooltip-right',
                  'py-3 px-4 rounded-xl transition-all duration-100 group',
                  'hover:bg-blue-50 hover:text-blue-600',
                  isHomepageActive
                    ? 'bg-blue-50 text-blue-600 border-l-4 border-blue-500'
                    : ''
                ]"
            >
              <!-- Home icon -->
              <HomepageIcon
                  :class="[
                    'transition-transform duration-100',
                    isHomepageActive || 'group-hover:scale-110'
                  ]"
              ></HomepageIcon>
              <span class="is-drawer-close:hidden text-base ml-3 font-medium whitespace-nowrap">首页</span>
            </RouterLink>
          </li>

          <li>
            <RouterLink  :to="{name:'friend-index'}"
                        :class="[
                          'is-drawer-close:tooltip is-drawer-close:tooltip-right',
                          'py-3 px-4 rounded-xl transition-all duration-100 group',
                          'hover:bg-green-50 hover:text-green-600',
                          isFriendActive
                            ? 'bg-green-50 text-green-600 border-l-4 border-green-500 font-semibold'
                            : ''
                        ]"
            >
              <!-- Friend icon -->
              <FriendIcon :class="[
                            'transition-transform duration-100',
                            isFriendActive ? 'scale-110' : 'group-hover:scale-110'
                          ]"></FriendIcon
              >
              <span class="is-drawer-close:hidden text-base ml-3 font-medium whitespace-nowrap">好友</span>
            </RouterLink>
          </li>

          <li>
            <RouterLink :to="{name:'create-index'}"
                        :class="[
                          'is-drawer-close:tooltip is-drawer-close:tooltip-right',
                          'py-3 px-4 rounded-xl transition-all duration-100 group',
                          'hover:bg-purple-50 hover:text-purple-600',
                          isCreateActive
                            ? 'bg-purple-50 text-purple-600 border-l-4 border-purple-500 font-semibold'
                            : ''
                        ]"
            >
              <!-- Create icon -->
              <CreateIcon
              :class="[
                'transition-transform duration-100',
                isCreateActive ? 'scale-110' : 'group-hover:scale-110'
              ]"
              ></CreateIcon>
              <span class="is-drawer-close:hidden text-base ml-3 font-medium whitespace-nowrap">创作</span>
            </RouterLink>
          </li>
        </ul>

        <!-- Sidebar footer -->
        <div class="p-4 w-full border-t border-gray-100">
          <div class="text-xs text-gray-500 is-drawer-close:hidden whitespace-nowrap">
            © 2026 AI朋友
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 添加自定义滚动条样式 */
.drawer-side::-webkit-scrollbar {
  width: 6px;
}

.drawer-side::-webkit-scrollbar-track {
  background: #f1f1f1;
  border-radius: 3px;
}

.drawer-side::-webkit-scrollbar-thumb {
  background: #c1c1c1;
  border-radius: 3px;
}

.drawer-side::-webkit-scrollbar-thumb:hover {
  background: #a8a8a8;
}

/* 抽屉动画优化 */
.drawer-side {
  transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

/* 按钮点击效果 */
button:active {
  transform: scale(0.98);
}

</style>