<script setup>
import { useUserStore } from "@/stores/user.js";
import { computed } from "vue";

const props = defineProps(['message', 'character'])
const user = useUserStore()

// 判断消息是否来自当前用户
const isUserMessage = computed(() => props.message.role !== 'ai')

// 格式化时间（可选，如果需要显示时间）
const formattedTime = computed(() => {
  const date = new Date()
  return `${date.getHours().toString().padStart(2, '0')}:${date.getMinutes().toString().padStart(2, '0')}`
})
</script>

<template>
  <div v-if="message.content" class="group">
    <!-- AI 消息 - 左侧 -->
    <div v-if="!isUserMessage" class="flex items-start gap-3 mb-2">
      <!-- AI 头像 -->
      <div class="relative flex-shrink-0">
        <div class="avatar">
          <div class="w-9 rounded-full ring-2 ring-white/20 ring-offset-1 ring-offset-black/20">
            <img
              :src="character.photo"
              :alt="character.name"
              class="object-cover"
            />
          </div>
        </div>
        <!-- 在线状态指示器 -->
        <div class="absolute -bottom-0.5 -right-0.5 w-2.5 h-2.5 bg-green-500 rounded-full border-2 border-black/30"></div>
      </div>

      <!-- 消息内容区域 -->
      <div class="flex-1 max-w-[calc(100%-4rem)]">
        <!-- 消息发送者名称 -->
        <div class="text-xs text-white/40 mb-1 ml-1">{{ character.name }}</div>

        <!-- 消息气泡 -->
        <div class="relative group/message">
          <div class="

            bg-gradient-to-br from-gray-700/90 to-gray-800/90
            backdrop-blur-sm
            text-white
            rounded-2xl rounded-tl-none
            px-4 py-2.5
            shadow-lg
            border border-white/10
            whitespace-pre-wrap
            break-words
            transition-all duration-300
            hover:shadow-xl
            hover:border-white/20
            hover:from-gray-600/90 hover:to-gray-700/90
          ">
            {{ message.content }}
          </div>

          <!-- 消息时间 - 悬停显示 -->
          <span class="
            absolute -bottom-5 left-2
            text-[10px] text-white/30
            opacity-0 group-hover/message:opacity-100
            transition-opacity duration-300
          ">
            {{ formattedTime }}
          </span>
        </div>
      </div>
    </div>

    <!-- 用户消息 - 右侧 -->
    <div v-else class="flex flex-row-reverse items-start gap-3 mb-2">
      <!-- 用户头像 -->
      <div class="relative flex-shrink-0">
        <div class="avatar">
          <div class="w-9 rounded-full ring-2 ring-blue-400/30 ring-offset-1 ring-offset-black/20">
            <img
              :src="user.photo"
              :alt="user.username"
              class="object-cover"
            />
          </div>
        </div>
        <!-- 用户标识 -->
        <div class="absolute -bottom-0.5 -right-0.5 w-2.5 h-2.5 bg-blue-500 rounded-full border-2 border-black/30"></div>
      </div>

      <!-- 消息内容区域 -->
      <div class="flex-1 max-w-[calc(100%-4rem)] flex flex-col items-end">
        <!-- 消息发送者名称 -->
        <div class="text-xs text-white/40 mb-1 mr-1">{{ user.username }}</div>

        <!-- 消息气泡 -->
        <div class="relative group/message">
          <div class="
             chat-bubble-success
            bg-gradient-to-br from-blue-500/90 to-purple-500/90
            backdrop-blur-sm
            text-white
            rounded-2xl rounded-tr-none
            px-4 py-2.5
            shadow-lg
            border border-white/20
            whitespace-pre-wrap
            break-words
            transition-all duration-300
            hover:shadow-xl
            hover:from-blue-600/90 hover:to-purple-600/90
            hover:border-white/30
          ">
            {{ message.content }}
          </div>

          <!-- 消息时间 - 悬停显示 -->
          <span class="
            absolute -bottom-5 right-2
            text-[10px] text-white/30
            opacity-0 group-hover/message:opacity-100
            transition-opacity duration-300
          ">
            {{ formattedTime }}
          </span>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 聊天气泡动画 */
.chat-bubble {
  animation: messagePop 0.2s ease-out;
  max-width: 280px;
  word-break: break-word;
  line-height: 1.5;
}

@keyframes messagePop {
  from {
    opacity: 0;
    transform: scale(0.95) translateY(5px);
  }
  to {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
}

/* 悬停时轻微放大效果 */
.chat-bubble:hover {
  transform: translateY(-1px);
}

/* 消息内容中的链接样式 */
.chat-bubble a {
  color: #93c5fd;
  text-decoration: underline;
  text-decoration-color: rgba(147, 197, 253, 0.3);
  transition: all 0.2s ease;
}

.chat-bubble a:hover {
  color: #bfdbfe;
  text-decoration-color: #93c5fd;
}

/* 代码块样式（如果消息中包含代码） */
.chat-bubble code {
  background: rgba(0, 0, 0, 0.3);
  padding: 0.2em 0.4em;
  border-radius: 4px;
  font-family: monospace;
  font-size: 0.9em;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

/* 多行消息的间距优化 */
.chat-bubble p {
  margin-bottom: 0.5em;
}

.chat-bubble p:last-child {
  margin-bottom: 0;
}

/* 头像悬停效果 */
.avatar {
  transition: transform 0.2s ease;
}

.avatar:hover {
  transform: scale(1.05);
}

/* 消息组之间的间距 */
.flex.items-start {
  margin-bottom: 0.75rem;
}

/* 连续消息的紧凑模式 */
.flex.items-start:has(+ .flex.items-start) {
  margin-bottom: 0.25rem;
}

/* 同一发送者的连续消息样式优化 */
.flex.items-start:has(+ .flex.items-start .chat-bubble) .chat-bubble {
  border-radius: 1rem;
}

/* 第一条消息的特殊圆角 */
.flex.items-start:first-child .chat-bubble {
  border-radius: 1rem;
}

/* 最后一条消息的特殊圆角 */
.flex.items-start:last-child .chat-bubble {
  border-radius: 1rem;
}
</style>