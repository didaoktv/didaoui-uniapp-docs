<template>
  <dd-top-navbar title="占位块" />
  <view class="demo-page">
    <view class="demo-section">
      <text class="demo-title">导航栏等高占位</text>
      <text class="demo-note">type=navbar 自动取整高（状态栏 + 内容行），用于自绘固定头下方</text>
      <view class="stage">
        <dd-placeholder type="navbar" background="#243b30" />
        <text class="stage__label">内容不被固定头遮挡</text>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">自定义高度</text>
      <text class="demo-note">type=custom（默认），height 单位 rpx</text>
      <dd-placeholder :height="120" background="#1e2a44" />
    </view>

    <view class="demo-section">
      <text class="demo-title">状态栏高度</text>
      <text class="demo-note">type=status-bar</text>
      <view class="stage stage--dark">
        <dd-placeholder type="status-bar" background="#3a2f18" />
        <text class="stage__label">状态栏高度占位</text>
      </view>
    </view>

    <demo-footer />
  </view>
</template>

<script setup lang="ts">
import { DdPlaceholder, DdTopNavbar } from '@didaoktv/didaoui-uniapp'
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
