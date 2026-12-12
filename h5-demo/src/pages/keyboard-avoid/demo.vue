<template>
  <dd-top-navbar title="键盘避让" />
  <view class="demo-page">
    <view class="demo-section">
      <text class="demo-title">基础用法</text>
      <text class="demo-note">键盘弹起时底部补 padding，吸底条上浮（用按钮模拟高度，H5 桌面无软键盘）</text>
      <view class="stage">
        <view class="tip">键盘高度 {{ open ? 200 : 0 }}px</view>
        <view class="kb-anchor">
          <dd-keyboard-avoid :height="open ? 200 : 0" :offset="16">
            <view class="bar">
              <dd-input v-model="text" placeholder="发消息…" />
              <dd-button type="primary" size="sm">发送</dd-button>
            </view>
          </dd-keyboard-avoid>
        </view>
        <view class="ctrl">
          <dd-button size="sm" @click="open = !open">{{ open ? '收起键盘' : '弹起键盘' }}</dd-button>
        </view>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">受控输入态</text>
      <text class="demo-note">v-model:value 绑焦点态；聚焦即视为键盘弹起</text>
      <view class="stage">
        <view class="kb-anchor">
          <dd-keyboard-avoid v-model:value="focused" :height="focused ? 220 : 0">
            <view class="bar">
              <dd-input
                v-model="text2"
                placeholder="点我聚焦"
                @focus="focused = true"
                @blur="focused = false"
              />
            </view>
          </dd-keyboard-avoid>
        </view>
      </view>
    </view>

    <demo-footer />
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { DdKeyboardAvoid, DdInput, DdButton, DdTopNavbar } from '@didaoktv/didaoui-uniapp'

const open = ref(false)
const text = ref('')
const focused = ref(false)
const text2 = ref('')
</script>

<style scoped>
.demo-section { padding: 24rpx 32rpx; }
.demo-title {
  display: block;
  font-size: 30rpx;
  font-weight: 600;
  color: #F5F5F5;
  margin-bottom: 8rpx;
}
.demo-note {
  display: block;
  font-size: 24rpx;
  color: var(--dd-muted);
  margin-bottom: 24rpx;
}
.stage {
  position: relative;
  height: 360px;
  background: #171717;
  border-radius: 12rpx;
  overflow: hidden;
}
.tip {
  padding: 16rpx 24rpx;
  font-size: 24rpx;
  color: var(--dd-muted);
}
.kb-anchor {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
}
.bar {
  display: flex;
  align-items: center;
  gap: 16rpx;
  padding: 16rpx 24rpx;
  background: #1f1f1f;
  border-top: 1rpx solid #262626;
}
.bar dd-input { flex: 1; }
.ctrl {
  position: absolute;
  left: 24rpx;
  top: 72rpx;
}
</style>
