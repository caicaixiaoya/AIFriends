<script setup>
import {computed, useTemplateRef, ref, nextTick} from "vue";
import InputField from "@/components/character/chat_field/input_field/InputField.vue";
import CharacterPhotoField from "@/components/character/chat_field/character_photo_field/CharacterPhotoField.vue";
import ChatHistory from "@/components/character/chat_field/chat_history/ChatHistory.vue";

const props = defineProps(['friend'])
const modelRef = useTemplateRef('model-ref')
const isOpen = ref(false)  // 控制显示状态
const inputRef = useTemplateRef('input-ref')
const history = ref([])
const chatHistoryRef = useTemplateRef('chat-history-ref')

async  function showModal() {
  isOpen.value = true
  modelRef.value.showModal()
  await nextTick()
  inputRef.value.focus()
}

function closeModal() {
  isOpen.value = false
  history.value = []
  // 等待动画完成后再关闭 dialog
  setTimeout(() => {
    modelRef.value.close()
  }, 200)
}

const modalStyle = computed(() => {
  if (props.friend && isOpen.value) {
    return {
      backgroundImage: `linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.7)), url(${props.friend.character.background_image})`,
      backgroundSize: 'cover',
      backgroundPosition: 'center',
      backgroundRepeat: 'no-repeat',
    }
  } else {
    return {}
  }
})

function handlePushBackMessage(msg) {
  history.value.push(msg)
  chatHistoryRef.value.scrollToBottom()
}

function handleAddToLastMessage(delta) {
  history.value.at(-1).content += delta
  chatHistoryRef.value.scrollToBottom()
}

function handlePushFrontMessage(msg) {
  history.value.unshift(msg)
}

defineExpose({
  showModal
})
</script>

<template>
  <dialog ref="model-ref" class="modal" @close="isOpen = false">
    <!-- 使用 Transition 包裹内容 -->

    <Transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="opacity-0 scale-95 translate-y-4"
      enter-to-class="opacity-100 scale-100 translate-y-0"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="opacity-100 scale-100 translate-y-0"
      leave-to-class="opacity-0 scale-95 translate-y-4"
    >


      <div
        v-if="isOpen"
        class="modal-box w-full max-w-md h-[600px] p-0 overflow-hidden rounded-2xl shadow-2xl"
        :style="modalStyle"
      >

        <!-- 关闭按钮 - 推荐版 -->
      <button
        @click="closeModal"
        class="
          absolute right-4 top-4 z-30
          w-10 h-10 rounded-xl
          flex items-center justify-center
          bg-black/30 backdrop-blur-md
          border border-white/15
          text-white/70
          hover:text-white
          hover:bg-white/20
          hover:border-white/30
          hover:scale-110
          hover:rotate-90
          hover:shadow-xl
          active:scale-95
          transition-all duration-300 ease-out
          focus:outline-none focus:ring-2 focus:ring-white/30
          group
          cursor-pointer
        "
        aria-label="关闭"
      >
        <!-- X 图标 -->
        <svg
          xmlns="http://www.w3.org/2000/svg"
          class="w-5 h-5 transition-transform duration-300 group-hover:scale-110"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
          stroke-width="2.5"
        >
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>

        <!-- 微光晕效果 -->
        <span class="absolute inset-0 rounded-xl opacity-0 group-hover:opacity-100 transition-opacity duration-300">
          <span class="absolute inset-0 rounded-xl bg-white/5 blur-sm"></span>
        </span>
      </button>




        <!-- 内容容器 -->
        <div class="flex flex-col h-full relative">




          <!-- 顶部渐变遮罩 -->
          <div class="absolute top-0 left-0 right-0 h-24 bg-linear-to-b from-black/50 to-transparent pointer-events-none"></div>

          <!-- 角色信息区域 -->
          <div class="flex-1 flex flex-col justify-start pt-12 px-4">
            <CharacterPhotoField
              v-if="friend"
              :character="friend.character"

              class="transform transition-transform duration-300 hover:scale-105"
            />
          </div>


              <!-- 聊天记录区域 -->
          <ChatHistory class="w-full h-108"
              v-if="friend && friend.id"
            :history="history"
            :friendId="friend.id"
            :character="friend.character"
            ref="chat-history-ref" @pushFrontMessage="handlePushFrontMessage"
          ></ChatHistory>





          <!-- 底部输入区域 -->
          <div class="relative">
            <div class="absolute bottom-full left-0 right-0 h-16 bg-linear-to-t from-black/60 to-transparent pointer-events-none"></div>
            <div class="bg-linear-to-t from-black/80 via-black/60 to-transparent backdrop-blur-sm px-4 py-6">

              <InputField v-if="friend && friend.id" class="w-full" ref="input-ref" :friendId="friend.id"
                          @pushBackMessage="handlePushBackMessage"
                          @addToLastMessage="handleAddToLastMessage"
              ></InputField>
            </div>
          </div>
        </div>
      </div>

    </Transition>

    <!-- 点击背景关闭 -->
    <form method="dialog" class="modal-backdrop" @click="closeModal">
      <button>close</button>
    </form>
  </dialog>
</template>

<style scoped>
/* 确保角色照片不会闪烁 */
:deep(.character-photo) {
  transform: translateZ(0);
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
}

/* 优化性能 */
.modal-box {
  will-change: transform, opacity;
}

/* 防止背景闪烁 */
.modal::backdrop {
  transition: opacity 0.2s ease;
}
</style>