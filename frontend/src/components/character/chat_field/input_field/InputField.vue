<script setup>
import SendIcon from "@/components/character/icons/SendIcon.vue";
import MicIcon from "@/components/character/icons/MicIcon.vue";
import {ref, nextTick, useTemplateRef, onBeforeUnmount, onMounted, onUnmounted} from 'vue'
import api from "@/js/http/api.js";
import streamApi from "@/js/http/streamApi.js";
import {MicVAD} from "@ricky0123/vad-web";

const props = defineProps(['friendId'])
const emit = defineEmits(['pushBackMessage','addToLastMessage'])
const inputValue = ref('')
const isRecording = ref(false)
const textareaRef = ref(null)
const inputRef = useTemplateRef('textareaRef')
let processId = 0
const showMic = ref(false)
const isSpeaking = ref(false)

let mediaSource = null;
let sourceBuffer = null;
let audioPlayer = new Audio(); // 全局播放器实例
let audioQueue = [];           // 待写入 Buffer 的二进制队列
let isUpdating = false;        // Buffer 是否正在写入

const initAudioStream = () => {
    audioPlayer.pause();
    audioQueue = [];
    isUpdating = false;

    mediaSource = new MediaSource();
    audioPlayer.src = URL.createObjectURL(mediaSource);

    mediaSource.addEventListener('sourceopen', () => {
        try {
            sourceBuffer = mediaSource.addSourceBuffer('audio/mpeg');
            sourceBuffer.addEventListener('updateend', () => {
                isUpdating = false;
                processQueue();
            });
        } catch (e) {
            console.error("MSE AddSourceBuffer Error:", e);
        }
    });

    audioPlayer.play().catch(e => console.error("等待用户交互以播放音频"));
};

const processQueue = () => {
    if (isUpdating || audioQueue.length === 0 || !sourceBuffer || sourceBuffer.updating) {
        return;
    }

    isUpdating = true;
    const chunk = audioQueue.shift();
    try {
        sourceBuffer.appendBuffer(chunk);
    } catch (e) {
        console.error("SourceBuffer Append Error:", e);
        isUpdating = false;
    }
};

const stopAudio = () => {
    audioPlayer.pause();
    audioQueue = [];
    isUpdating = false;

    if (mediaSource) {
        if (mediaSource.readyState === 'open') {
            try {
                mediaSource.endOfStream();
            } catch (e) {
            }
        }
        mediaSource = null;
    }

    if (audioPlayer.src) {
        URL.revokeObjectURL(audioPlayer.src);
        audioPlayer.src = '';
    }
};

const handleAudioChunk = (base64Data) => {  // 将语音片段添加到播放器队列中
    try {
        const binaryString = atob(base64Data);
        const len = binaryString.length;
        const bytes = new Uint8Array(len);
        for (let i = 0; i < len; i++) {
            bytes[i] = binaryString.charCodeAt(i);
        }

        audioQueue.push(bytes);
        processQueue();
    } catch (e) {
        console.error("Base64 Decode Error:", e);
    }
};

onUnmounted(() => {
    audioPlayer.pause();
    audioPlayer.src = '';
});

let vadInstance = null;

const startRecording = async () => {
  const baseUrl = "http://127.0.0.1:8000/static/frontend/vad/";
  try {
    vadInstance = await MicVAD.new({
      baseAssetPath: baseUrl,
      onSpeechStart: () => {
        isSpeaking.value = true;
        handleStop()
      },
      onSpeechEnd: (audio) => {
        isSpeaking.value = false;
        const pcm16 = float32ToInt16(audio);
        sendToBackend(pcm16);
      },
      ortConfig: (ort) => {
        ort.env.wasm.wasmPaths = baseUrl;
        ort.env.logLevel = "error";
      },
      positiveSpeechThreshold: 0.8,
      negativeSpeechThreshold: 0.65,
      minSpeechFrames: 5,
      redemptionFrames: 5,
    });

    await vadInstance.start();
  } catch (e) {
    console.error("VAD 初始化失败:", e);
  }
};

const stopRecording = async () => {
  if (vadInstance) {
    try {
      // 先暂停再销毁
      //stopAudio()
      if (vadInstance.pause) {
        await vadInstance.pause();
      }
      vadInstance.destroy();
      vadInstance = null;
      isSpeaking.value = false;
    } catch (e) {
      console.error("停止录音失败:", e);
    }
  }
};

// 将 Float32 转 PCM 16-bit
const float32ToInt16 = (float32Array) => {
  const buffer = new Int16Array(float32Array.length);
  for (let i = 0; i < float32Array.length; i++) {
    let s = Math.max(-1, Math.min(1, float32Array[i]));
    buffer[i] = s < 0 ? s * 0x8000 : s * 0x7fff;
  }
  return buffer.buffer;
};

const sendToBackend = async (arrayBuffer) => {
  // 将音频发送到后端
  const blob = new Blob([arrayBuffer], { type: 'audio/pcm' });
  const formData = new FormData();
  formData.append('audio', blob, 'voice.pcm');

  try{
    const res = await api.post('/api/friend/message/asr/asr/', formData)
    const data = res.data
    if(data.result === 'success'){
      await handleSend(null, data.text)
    }
  }
  catch(error){
    console.error("发送音频失败:", error);
  }

};

function handleStop() {
  ++ processId
  stopAudio()
}


function focus(){
  inputRef.value.focus()
}

async function handleSend(event,audio_msg){

  let content
  if(audio_msg){
    content = audio_msg.trim()
  }
  else {
      content = inputValue.value.trim()
  }


  if(!content) return

  initAudioStream()

  const curId = ++ processId

  inputValue.value = ''
  resetTextareaHeight()

  emit('pushBackMessage', {role: 'user', content: content,id:crypto.randomUUID()})
  emit('pushBackMessage',{role: 'ai', content: '',id:crypto.randomUUID()})
  try{
    await streamApi('/api/friend/message/chat/',{
      body:{
        friend_id: props.friendId,
        message: content
      },
      onmessage(data,isDone){

        if(curId !== processId) return

        if (data.content){
          emit('addToLastMessage',data.content)
        }
        if(data.audio){
          handleAudioChunk(data.audio)
        }
      },
      onerror(error){
      }
    })
  }
  catch(error){
  }
}

function resetTextareaHeight() {
  nextTick(() => {
    if (textareaRef.value) {
      textareaRef.value.style.height = 'auto'
      textareaRef.value.style.height = '56px' // 恢复到初始高度
    }
  })
}

function toggleRecording() {
  if (!isRecording.value) {
    // 打开麦克风
    isRecording.value = true
    startRecording()
  } else {
    // 关闭麦克风
    isRecording.value = false
    stopRecording()
  }
}

function handleKeydown(e) {
  if (e.key === 'Enter' && !e.shiftKey) {
    e.preventDefault()
    handleSend()
  }
  // Shift+Enter 会自然换行，不需要额外处理
}

// 自动调整 textarea 高度
function autoResize() {
  const textarea = textareaRef.value
  if (textarea) {
    textarea.style.height = 'auto'
    textarea.style.height = Math.min(textarea.scrollHeight, 150) + 'px' // 最大高度 150px
  }
}

defineExpose({
  focus,
})

</script>

<template>
  <div class="absolute bottom-6 left-1/2 -translate-x-1/2 w-[calc(100%-2rem)] max-w-2xl">
    <!-- 输入框容器 -->
    <div class="relative group">
      <!-- 背景光晕效果 -->
      <div class="absolute -inset-0.5 bg-gradient-to-r from-blue-500/20 to-purple-500/20 rounded-2xl opacity-0 group-hover:opacity-100 blur-xl transition-opacity duration-500"></div>

      <!-- 输入框主体 -->
      <div class="relative flex items-start bg-gray-800/40 backdrop-blur-xl rounded-2xl border border-white/10 shadow-2xl transition-all duration-300 hover:border-white/20 hover:bg-gray-800/50">

        <!-- 左侧装饰 -->
        <div class="absolute left-3 top-1/2 -translate-y-1/2 w-8 h-8 flex items-center justify-center">
          <div class="w-1.5 h-6 bg-gradient-to-b from-blue-400 to-purple-400 rounded-full"></div>
        </div>

        <!-- 文本输入区域 - 改用 textarea -->
        <textarea
          ref="textareaRef"
          v-model="inputValue"
          class="w-full bg-transparent text-white text-base pl-12 pr-28 py-3.5 focus:outline-none placeholder:text-gray-400/70 transition-all duration-300 resize-none overflow-y-auto min-h-[56px] max-h-[150px] leading-relaxed"
          :placeholder="isRecording ? '录音中...' : '输入消息...'"
          :disabled="isRecording"
          @keydown="handleKeydown"
          @input="autoResize"
          rows="1"
        ></textarea>

        <!-- 操作按钮组 -->
        <div class="absolute right-2 top-1/2 -translate-y-1/2 flex items-center gap-1">
          <!-- 麦克风按钮 -->
          <button
            @click="toggleRecording"
            class="relative w-10 h-10 flex items-center justify-center rounded-xl transition-all duration-300 group/btn"
            :class="[
              isRecording
                ? 'bg-red-500/20 text-red-400 hover:bg-red-500/30'
                : 'hover:bg-white/10 text-gray-300 hover:text-white'
            ]"
          >
            <!-- 录音波纹效果 -->
            <span
              v-if="isRecording"
              class="absolute inset-0 rounded-xl animate-ping bg-red-500/20"
            ></span>
            <MicIcon class="w-5 h-5 relative z-10 transition-transform duration-300 group-hover/btn:scale-110" />
          </button>

          <!-- 发送按钮 -->
          <button
            @click="handleSend"
            :disabled="!inputValue.trim() || isRecording"
            class="w-10 h-10 flex items-center justify-center rounded-xl transition-all duration-300"
            :class="[
              inputValue.trim() && !isRecording
                ? 'bg-gradient-to-r from-blue-500 to-purple-500 text-white shadow-lg hover:shadow-xl hover:scale-105 cursor-pointer'
                : 'bg-gray-700/50 text-gray-400 cursor-not-allowed'
            ]"
          >
            <SendIcon class="w-5 h-5 transition-transform duration-300 group-hover:scale-110" />
          </button>
        </div>
      </div>

      <!-- 输入提示 -->
      <div class="absolute -bottom-6 left-4 text-xs text-gray-400/50">
        <span v-if="!isRecording">Enter 发送 · Shift + Enter 换行</span>
        <span v-else class="text-red-400/70">正在录音，点击麦克风停止</span>
      </div>
    </div>

        <!-- 录音状态提示 - 精致版 -->
    <div
      v-if="isRecording"
      class="absolute -top-8 left-1/2 -translate-x-1/2 bg-gradient-to-r from-red-500/20 to-red-400/20 backdrop-blur-md rounded-full px-4 py-1.5 border border-red-500/30 shadow-lg"
    >
      <!-- 没说话时 -->
      <div v-if="!isSpeaking" class="flex items-center gap-2 text-red-400">
        <span class="relative flex h-2 w-2">
          <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-red-400 opacity-75"></span>
          <span class="relative inline-flex rounded-full h-2 w-2 bg-red-500"></span>
        </span>
        <span class="text-xs font-medium">正在录音...</span>
      </div>

      <!-- 说话时 -->
      <div v-else class="flex items-center gap-3">
        <!-- 左侧文字 -->
        <span class="text-xs font-medium text-red-400">说话中</span>

        <!-- 中间波浪 -->
        <div class="flex items-center justify-center gap-[3px] h-6">
          <div
            v-for="i in 24"
            :key="i"
            class="w-[2px] bg-linear-to-t from-red-400 to-red-500 rounded-full animate-wave"
            :style="{
              animationDelay: `${i * 0.04}s`,
              animationDuration: `${0.6 + Math.sin(i) * 0.2}s`,
              height: `${Math.abs(Math.sin(i * 0.8)) * 16 + 8}px`
            }"
          ></div>
        </div>

        <!-- 右侧红点 -->
        <span class="relative flex h-2 w-2">
          <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-red-400 opacity-75"></span>
          <span class="relative inline-flex rounded-full h-2 w-2 bg-red-500"></span>
        </span>
      </div>
    </div>

  </div>
</template>

<style scoped>
/* textarea 滚动条样式 */
textarea::-webkit-scrollbar {
  width: 4px;
}

textarea::-webkit-scrollbar-track {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 2px;
}

textarea::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.3);
  border-radius: 2px;
}

textarea::-webkit-scrollbar-thumb:hover {
  background: rgba(255, 255, 255, 0.5);
}

/* 输入框自动填充样式 */
textarea:-webkit-autofill,
textarea:-webkit-autofill:hover,
textarea:-webkit-autofill:focus {
  -webkit-text-fill-color: white;
  -webkit-box-shadow: 0 0 0px 1000px rgba(0, 0, 0, 0.3) inset;
  transition: background-color 5000s ease-in-out 0s;
}

/* 自定义占位符样式 */
textarea::placeholder {
  color: rgba(156, 163, 175, 0.5);
  font-weight: 300;
  transition: color 0.3s ease;
}

textarea:focus::placeholder {
  color: rgba(156, 163, 175, 0.3);
}

/* 按钮点击效果 */
button:active:not(:disabled) {
  transform: scale(0.95);
}

/* 发送按钮禁用状态 */
button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* 光标颜色 */
textarea {
  caret-color: #8b5cf6;
  scrollbar-width: thin;
  scrollbar-color: rgba(255, 255, 255, 0.3) rgba(255, 255, 255, 0.1);
}

/* 选择文本颜色 */
textarea::selection {
  background: rgba(139, 92, 246, 0.3);
  color: white;
}

/* 波浪动画 - 增强版 */
@keyframes wave {
  0% {
    transform: scaleY(0.4);
    opacity: 0.6;
  }
  25% {
    transform: scaleY(1);
    opacity: 1;
  }
  50% {
    transform: scaleY(0.7);
    opacity: 0.8;
  }
  75% {
    transform: scaleY(1.1);
    opacity: 1;
  }
  100% {
    transform: scaleY(0.4);
    opacity: 0.6;
  }
}

.animate-wave {
  animation: wave 0.8s ease-in-out infinite;
  transform-origin: center;
  will-change: transform, opacity;
}

/* 波浪条基础样式 */
.w-\[2px\] {
  width: 2px;
  border-radius: 1px;
  transition: height 0.2s ease;
}

/* 容器样式 */
.gap-\[3px\] {
  gap: 3px;
}

/* 确保波浪动画性能优化 */
.animate-wave {
  backface-visibility: hidden;
  perspective: 1000px;
}
</style>