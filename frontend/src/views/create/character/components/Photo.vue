<script setup>

import {nextTick, onBeforeUnmount, ref, useTemplateRef, watch} from "vue";
import CameraIcon from "@/views/user/profile/components/icon/CameraIcon.vue";
import Croppie from "croppie";

const props = defineProps(['photo'])
const myPhoto = ref(props.photo)
watch(()=>props.photo, newVal=>{
  myPhoto.value = newVal
})

const fileInputRef = useTemplateRef('file-input-ref')
const modelRef = useTemplateRef('model-ref')
const croppieRef = useTemplateRef('croppie-ref')
let croppie = null;

async function openModel(photo) {
  modelRef.value.showModal()
  await nextTick()
  if(!croppie){
    croppie = new Croppie(croppieRef.value, {  // 创建croppie对象
    viewport: {width: 200, height: 200, type: 'square'},
    boundary: {width: 400, height: 400},
    enableOrientation: true,
    enforceBoundary: true,
    })

  }

  croppie.bind({
    url: photo,
  })
}

async function crop() {
  if(!croppie)  return
  myPhoto.value = await croppie.result({  // 获取裁剪结果
  type: 'base64',
  size: 'viewport',
  })
  modelRef.value.close()
}

async function onFileChange(e) {
  const file = e.target.files[0]
  e.target.value = ''
  if(!file) return

  const reader = new FileReader()
  reader.onload = ()=> {
    openModel(reader.result)
  }
  reader.readAsDataURL(file)
}

onBeforeUnmount(() => {  // 释放croppie对象，防止内存泄漏
  croppie?.destroy()
})

defineExpose({
  myPhoto,
})
</script>

<template>
  <div class="flex justify-center">
    <div class="avatar relative">
      <div v-if="myPhoto" class="w-28 rounded-full">
        <img :src="myPhoto" alt="">
      </div>
      <div v-else class="w-28 h-28 rounded-full bg-base-200"></div>
      <div @click="fileInputRef.click()" class="absolute left-0 top-0 w-28 h-28 flex justify-center items-center bg-black/30 rounded-full cursor-pointer">
        <CameraIcon></CameraIcon>
      </div>
    </div>
  </div>

  <input ref="file-input-ref" type="file" accept="image/*" class="hidden" @change="onFileChange">

  <dialog ref="model-ref" class="modal">
    <div class="modal-box transition-none">
      <button @click="modelRef.close()" class="btn btn-circle btn-sm btn-ghost absolute right-2 top-2 focus:outline-none focus:ring-0">✕</button>

      <div ref="croppie-ref" class="=flex flex-col my-4">

      </div>

      <div class="modal-action">
        <button @click="modelRef.close()" class="btn btn-primary">取消</button>
        <button @click="crop" class="btn btn-primary">保存</button>
      </div>

    </div>
  </dialog>

</template>

<style scoped>

</style>