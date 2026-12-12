<template>
  <dd-top-navbar title="安全区" />
  <view class="demo-page">

    <view class="demo-section">
      <text class="demo-title">底部安全区</text>
      <text class="demo-note">吃 env(safe-area-inset-bottom)，适配全面屏 Home 条</text>
      <view class="stage">
        <text class="stage__label">页面内容</text>
        <dd-safe-area position="bottom" background="#3a2f18" />
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">顶部安全区</text>
      <text class="demo-note">JS 读 safeAreaInsets.top 兜底小程序 env 恒 0</text>
      <view class="stage">
        <dd-safe-area position="top" background="#1e2a44" />
        <view class="nav-bar">
          <text class="nav-bar__title">自定义导航栏</text>
        </view>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">上下安全区</text>
      <text class="demo-note">position=both 一次占住顶部状态栏与底部 Home 条</text>
      <view class="stage">
        <dd-safe-area position="both" background="#243b30" />
        <text class="stage__label">全屏内容区</text>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">带背景色</text>
      <text class="demo-note">background 与容器同色，用于底部固定播放条之上</text>
      <view class="stage stage--dark">
        <text class="stage__label">播放条内容</text>
        <dd-safe-area position="bottom" background="#0A0A0A" />
      </view>
    </view>

    <demo-footer />
  </view>
</template>

<script setup lang="ts">
import { DdSafeArea, DdTopNavbar } from '@didaoktv/didaoui-uniapp'
</script>

<style scoped>
.demo-page { }
.demo-section {
  padding: 24rpx 32rpx;
}
.demo-title {
  display: block;
  font-size: 30rpx;
  font-weight: 700;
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
.nav-bar {
  height: 88rpx;
  display: flex;
  align-items: center;
  padding: 0 32rpx;
}
.nav-bar__title {
  color: #F5F5F5;
  font-size: 32rpx;
  font-weight: 600;
}
</style>
