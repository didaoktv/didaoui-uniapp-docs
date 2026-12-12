<template>
  <dd-top-navbar title="状态栏占位" />
  <view class="demo-page">
    <view class="demo-section">
      <text class="demo-title">基础用法</text>
      <text class="demo-note">高度 = 系统状态栏（JS 读取）；background 可指定底色</text>
      <view class="stage">
        <dd-status-bar background="#243b30" />
        <text class="stage__label">内容从状态栏下方开始</text>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">透明（不传背景）</text>
      <text class="demo-note">不设 background 时透明，交给页面底色</text>
      <view class="stage stage--dark">
        <dd-status-bar />
        <text class="stage__label">透明占位</text>
      </view>
    </view>

    <demo-footer />
  </view>
</template>

<script setup lang="ts">
import { DdStatusBar, DdTopNavbar } from '@didaoktv/didaoui-uniapp'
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
  background: #171717;
  border-radius: 12rpx;
  overflow: hidden;
}
.stage--dark {
  background: #0A0A0A;
  border: 1rpx solid var(--dd-rule);
}
.stage__label {
  display: block;
  padding: 32rpx;
  color: #F5F5F5;
  font-size: 28rpx;
}
</style>
