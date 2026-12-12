<template>
  <dd-top-navbar title="收银台支付面板" />
  <view class="demo-page">

    <view class="demo-section">
      <text class="demo-title">基础用法（金额 + 渠道单选 + 确认）</text>
      <dd-button type="primary" @click="open('wx')">打开收银台（¥68.00）</dd-button>
      <text class="demo-note">点遮罩关闭触发 cancel；确认后按钮进入 loading，模拟支付完成收起</text>
    </view>

    <view class="demo-section">
      <text class="demo-title">无金额 / 自定义渠道</text>
      <dd-button @click="open('settle')">打开（选择结算方式）</dd-button>
    </view>

    <view class="demo-section">
      <text class="demo-title">事件回显</text>
      <text class="demo-log">confirm：{{ lastConfirm }}</text>
      <text class="demo-log">cancel：{{ lastCancel }}</text>
    </view>

    <demo-footer />

    <dd-pay-sheet
      v-model="show"
      :amount="amount"
      :channels="channels"
      :loading="loading"
      :title="title"
      confirm-text="确认支付"
      @confirm="onConfirm"
      @cancel="onCancel"
    />
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import type { PayChannel } from '@didaoktv/didaoui-uniapp'

const show = ref(false)
const amount = ref<number | undefined>(6800)
const loading = ref(false)
const title = ref('选择支付方式')
const lastConfirm = ref('—')
const lastCancel = ref('—')

const payChannels: PayChannel[] = [
  { value: 'wx', label: '微信支付', icon: 'wechat-pay' },
  { value: 'ali', label: '支付宝', icon: 'alipay' },
  { value: 'wallet', label: '余额支付', icon: 'balance-pay' },
]
const settleChannels: PayChannel[] = [
  { value: 'stored', label: '储值卡余额' },
  { value: 'cash', label: '到店现金' },
]
const channels = ref<PayChannel[]>(payChannels)

function open(kind: 'wx' | 'settle') {
  if (kind === 'wx') {
    amount.value = 6800
    channels.value = payChannels
    title.value = '选择支付方式'
  } else {
    amount.value = undefined
    channels.value = settleChannels
    title.value = '选择结算方式'
  }
  show.value = true
}

function onConfirm(value: string | number) {
  lastConfirm.value = String(value)
  loading.value = true
  setTimeout(() => {
    loading.value = false
    show.value = false
  }, 1200)
}

function onCancel() {
  lastCancel.value = new Date().toLocaleTimeString()
}
</script>

<style scoped>
.demo-page {
  padding: 24rpx;
}
.demo-section {
  display: flex;
  flex-direction: column;
  gap: 16rpx;
  margin-bottom: 40rpx;
}
.demo-title {
  font-size: 28rpx;
  font-weight: 600;
  color: var(--dd-text-primary);
}
.demo-note {
  font-size: 24rpx;
  color: var(--dd-text-secondary);
}
.demo-log {
  font-size: 24rpx;
  color: var(--dd-text-secondary);
}
</style>
