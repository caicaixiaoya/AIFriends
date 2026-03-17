<script setup>
import Message from "@/components/character/chat_field/chat_history/message/Message.vue";
import {nextTick, onBeforeUnmount, onMounted, useTemplateRef, ref} from "vue";
import api from "@/js/http/api.js";

const props = defineProps(['history','friendId','character'])
const emit = defineEmits(['pushFrontMessage'])
const scrollRef = useTemplateRef('scroll-ref')
const isLoading = ref(false)
const hasMessage = ref(true)
const lastMessageId = ref(0)
const sentinelRef = useTemplateRef('sentinel-ref')

function checkSentinelVisible() {  // 判断哨兵是否能被看到
  if (!sentinelRef.value) return false

  const sentinelRect = sentinelRef.value.getBoundingClientRect()
  const scrollRect = scrollRef.value.getBoundingClientRect()
  return sentinelRect.top < scrollRect.bottom && sentinelRect.bottom > scrollRect.top
}

async function loadMore() {
  if(isLoading.value || !hasMessage.value) return
  isLoading.value = true
  let newMessages = []
  try{
    const res = await api.get('/api/friend/message/get_history/', {
      params: {
        last_message_id: lastMessageId.value,
        friend_id: props.friendId,
      }
    })
    const data = res.data
    if(data.result === 'success'){
      newMessages = data.messages
    }
  }
  catch(e){
    console.error(e)
  }
  finally {
    isLoading.value = false

    if(newMessages.length === 0){
      hasMessage.value = false
    }
    else{
      const oldHeight = scrollRef.value.scrollHeight
      for (const m of newMessages){
        emit('pushFrontMessage',{
          role:'ai',
          content:m.output,
          id:crypto.randomUUID(),
        })
        emit('pushFrontMessage',{
          role:'user',
          content:m.user_message,
          id:crypto.randomUUID(),
        })
        lastMessageId.value = m.id
      }

      await nextTick()

      const newHeight = scrollRef.value.scrollHeight
      scrollRef.value.scrollTop += newHeight - oldHeight

      if(checkSentinelVisible()){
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
     rootMargin: '0px',
     threshold: 0
  })
  observer.observe(sentinelRef.value)
})

async function scrollToBottom() {
  await nextTick()
  scrollRef.value.scrollTop = scrollRef.value.scrollHeight
}

onBeforeUnmount(()=> {
  observer?.disconnect()
})

defineExpose({
  scrollToBottom,
})
</script>

<template>
  <!-- 聊天记录容器 -->
  <div
    ref="scroll-ref"
    class="
      h-full w-full
      overflow-y-auto
      px-3 py-4
      mt-5 mb-10
      scroll-smooth
      chat-history-scrollbar
    "
  >
    <!-- 顶部加载区域 -->
    <div class="flex flex-col items-center">
      <!-- 加载中动画 -->
      <div
        v-if="isLoading"
        class="flex items-center justify-center gap-2 py-3"
      >
        <div class="relative">
          <div class="w-5 h-5 border-2 border-white/20 border-t-blue-400 rounded-full animate-spin"></div>
        </div>
        <span class="text-xs text-white/40">加载历史消息...</span>
      </div>

      <!-- 没有更多消息提示 -->
      <div
        v-else-if="!hasMessage && history.length > 0"
        class="py-2"
      >
        <span class="text-[10px] text-white/30 px-3 py-1 rounded-full bg-white/5 backdrop-blur-sm">
          没有更多消息了
        </span>
      </div>

      <!-- 哨兵元素 - 用于触发加载更多 -->
      <div ref="sentinel-ref" class="h-1 w-full"></div>
    </div>

    <!-- 消息列表 -->
    <div class="space-y-6 mt-4">
      <Message
        v-for="message in history"
        :key="message.id"
        :message="message"
        :character="character"
      />
    </div>

    <!-- 空状态 - 当没有消息时 -->
    <div
      v-if="history.length === 0 && !isLoading"
      class="flex flex-col items-center justify-center h-[calc(100%-60px)] text-white/40"
    >
      <div class="relative mb-4">
        <div class="w-16 h-16 rounded-full bg-white/5 backdrop-blur-sm flex items-center justify-center">
          <svg xmlns="http://www.w3.org/2000/svg" class="w-8 h-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z" />
          </svg>
        </div>
        <!-- 装饰性光点 -->
        <div class="absolute -top-1 -right-1 w-3 h-3 bg-blue-400 rounded-full animate-ping opacity-50"></div>
      </div>
      <p class="text-sm font-medium text-white/60">开始聊天吧</p>
      <p class="text-xs text-white/30 mt-1">发送第一条消息</p>
    </div>

    <!-- 新消息提示 - 当滚动不在底部时（可选） -->
    <div
      v-show="false"
      class="sticky bottom-4 left-1/2 transform -translate-x-1/2"
    >
      <button class="px-3 py-1.5 bg-white/10 backdrop-blur-md rounded-full text-xs text-white/70 border border-white/20 shadow-lg">
        有新消息
      </button>
    </div>
  </div>
</template>

<style scoped>
/* 自定义滚动条 - 美观且不突兀 */
.chat-history-scrollbar::-webkit-scrollbar {
  width: 3px;
}

.chat-history-scrollbar::-webkit-scrollbar-track {
  background: transparent;
}

.chat-history-scrollbar::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.15);
  border-radius: 3px;
  transition: background 0.2s ease;
}

.chat-history-scrollbar::-webkit-scrollbar-thumb:hover {
  background: rgba(255, 255, 255, 0.25);
}

/* Firefox 滚动条 */
.chat-history-scrollbar {
  scrollbar-width: thin;
  scrollbar-color: rgba(255, 255, 255, 0.15) transparent;
}

/* 消息入场动画 */
@keyframes messageFadeIn {
  from {
    opacity: 0;
    transform: translateY(8px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.message-item {
  animation: messageFadeIn 0.2s ease-out;
}

/* 消息列表间距优化 */
.space-y-3 > :not([hidden]) ~ :not([hidden]) {
  margin-top: 0.75rem;
}

/* 连续相同发送者的消息间距更小 */
.space-y-3 > :not([hidden]) + :not([hidden]) {
  margin-top: 0.25rem;
}

/* 加载动画优化 */
@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.animate-spin {
  animation: spin 0.8s linear infinite;
}

/* 空状态图标脉冲动画 */
@keyframes pulse {
  0%, 100% { opacity: 0.3; }
  50% { opacity: 0.6; }
}

.animate-ping {
  animation: ping 1.5s cubic-bezier(0, 0, 0.2, 1) infinite;
}

@keyframes ping {
  75%, 100% {
    transform: scale(2);
    opacity: 0;
  }
}

/* 确保消息容器填满高度 */
.h-full {
  height: 100%;
}

/* 毛玻璃效果 */
.backdrop-blur-sm {
  backdrop-filter: blur(4px);
  -webkit-backdrop-filter: blur(4px);
}

.backdrop-blur-md {
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
}

/* 文本阴影，提高可读性 */
.text-white\/60, .text-white\/40, .text-white\/30 {
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.3);
}

/* 平滑滚动 */
.scroll-smooth {
  scroll-behavior: smooth;
}

/* 隐藏滚动条但保留功能（如果需要） */
.hide-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}

.hide-scrollbar::-webkit-scrollbar {
  display: none;
}
</style>