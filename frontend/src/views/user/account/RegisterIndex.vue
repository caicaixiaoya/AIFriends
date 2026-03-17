<script setup>
import {ref} from "vue";
import {useUserStore} from "@/stores/user.js";
import api from "@/js/http/api.js";
import {useRouter} from "vue-router";

const user = useUserStore()

const username = ref('')
const password = ref('')
const passwordConfirmed = ref('')
const errorMessage = ref('')
const router = useRouter()

async function handleRegister() {
  errorMessage.value = ''
  if(!username.value.trim()){
    errorMessage.value = '用户名不能为空'
  }
  else if(!password.value.trim()){
    errorMessage.value = '密码不能为空'
  }
  else if(password.value !== passwordConfirmed.value){
    errorMessage.value = '两次输入的密码不一致'
  }
  else{
    try{
      const res = await api.post('/api/user/account/register/', {
        username: username.value,
        password: password.value,
        password_confirmed: passwordConfirmed.value,
      })
      const data = res.data
      if(data.result === 'success'){
        user.setAccessToken(data.access)
        user.setUserInfo(data)
        await router.push({name: 'homepage-index'})
      }
      else {
        errorMessage.value = data.result
      }
    }
    catch (err){
    }
  }
}

</script>

<template>
  <div class="min-h-screen flex items-center justify-center bg-gradient-to-br from-blue-50 to-indigo-50 p-4">
    <!-- 卡片容器 -->
    <div class="card w-full max-w-md bg-white shadow-xl rounded-2xl overflow-hidden border border-gray-100">
      <div class="card-body p-8">

        <!-- 标题区域 -->
        <div class="text-center mb-8">
          <div class="inline-flex items-center justify-center w-24 h-24 mb-4 rounded-2xl bg-gradient-to-br from-blue-500 to-indigo-500 overflow-hidden rounded-full">
            <img
              src="../../../assets/images/logo.png"
              alt="AI Friend Logo"
              class="w-20 h-20 rounded-full"
            >
          </div>
          <h2 class="text-2xl font-bold text-gray-800">用户登录</h2>
          <p class="text-gray-500 mt-4">请输入您的账户信息</p>
        </div>

        <!-- 登录表单 -->
        <form @submit.prevent="handleRegister" class="space-y-6">
          <!-- 用户名输入 -->
          <div class="form-control">
            <label class="label">
              <span class="label-text font-medium text-gray-700 mb-2 ml-2">用户名</span>
            </label>
            <input v-model="username"
              type="text"
              class="input input-bordered w-full py-4 rounded-xl border-gray-300 focus:border-blue-400 focus:ring-2 focus:ring-blue-100 transition-all duration-200"
              placeholder="请输入用户名"
            />
          </div>

          <!-- 密码输入 -->
          <div class="form-control">
            <label class="label">
              <span class="label-text font-medium text-gray-700 mb-2 ml-2">密码</span>
            </label>
            <input v-model="password"
              type="password"
              class="input input-bordered w-full py-4 rounded-xl border-gray-300 focus:border-blue-400 focus:ring-2 focus:ring-blue-100 transition-all duration-200"
              placeholder="请输入密码"
            />
          </div>


          <!-- 再次确认密码输入 -->
          <div class="form-control">
            <label class="label">
              <span class="label-text font-medium text-gray-700 mb-2 ml-2">确认密码</span>
            </label>
            <input v-model="passwordConfirmed"
              type="password"
              class="input input-bordered w-full py-4 rounded-xl border-gray-300 focus:border-blue-400 focus:ring-2 focus:ring-blue-100 transition-all duration-200"
              placeholder="请确认密码"
            />
          </div>

          <p v-if="errorMessage" class="text-red-500 text-sm mt-1">{{errorMessage}}</p>

          <!-- 注册按钮 -->
          <button class="btn w-full py-2 rounded-xl bg-gradient-to-r from-blue-500 to-indigo-500 hover:from-blue-600 hover:to-indigo-600 border-0 text-white font-medium shadow-md hover:shadow-lg transition-all duration-300">
            注册
          </button>

          <!-- 登录链接 -->
          <div class="text-center pt-2">
            <RouterLink
              :to="{name:'login-index'}"
              class="btn w-full py-2 rounded-xl bg-gradient-to-r from-blue-500 to-indigo-500 hover:from-blue-600 hover:to-indigo-600 border-0 text-white font-medium shadow-md hover:shadow-lg transition-all duration-300"
            >
              登录
            </RouterLink>
          </div>
        </form>

      </div>
    </div>
  </div>
</template>

<style scoped>

</style>