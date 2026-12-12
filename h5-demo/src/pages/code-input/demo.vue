<template>
  <dd-top-navbar title="分格验证码" />
  <view class="demo-page">
    <view class="demo-section">
      <text class="demo-title">基础用法 Basic</text>
      <dd-code-input v-model="code" :length="6" @finish="onFinish" />
      <text class="demo-value">值：{{ code }}</text>
    </view>

    <view class="demo-section">
      <text class="demo-title">密码模式 Mask</text>
      <dd-code-input v-model="pwd" :length="4" mask />
    </view>

    <view class="demo-section">
      <text class="demo-title">自动聚焦 Focus</text>
      <dd-code-input v-model="focusVal" :length="6" focus />
    </view>

    <view class="demo-section">
      <text class="demo-title">禁用 Disabled</text>
      <dd-code-input v-model="disabledVal" :length="6" disabled />
    </view>

    <dd-toast />
    <demo-footer />
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { DdCodeInput, DdToast } from '@didaoktv/didaoui-uniapp'
import { showToast } from '@didaoktv/didaoui-uniapp/components/dd-toast/dd-toast.vue'

const code = ref('')
const pwd = ref('')
const focusVal = ref('')
const disabledVal = ref('1234')

function onFinish(v: string) {
  showToast('校验 ' + v)
}
</script>

<style scoped>
.demo-value {
  display: block;
  margin-top: 16rpx;
  color: var(--dd-muted);
  font-size: 26rpx;
}
</style>
