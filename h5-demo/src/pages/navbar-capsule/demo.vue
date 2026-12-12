<template>
  <dd-top-navbar title="导航胶囊" />
  <view class="demo-page">
    <view class="demo-section">
      <text class="demo-title">双按钮（返回 + 更多）</text>
      <text class="demo-note">玻璃拟态胶囊，dd-icon 返回箭头与更多</text>
      <view class="stage stage--row">
        <dd-navbar-capsule @back="onBack" @menu="onMenu" />
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">仅返回 / 仅更多</text>
      <text class="demo-note">variant=back-only / close-only</text>
      <view class="stage stage--row">
        <dd-navbar-capsule variant="back-only" @back="onBack" />
        <dd-navbar-capsule variant="close-only" @menu="onMenu" />
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">内嵌进 navbar 的 capsule 插槽</text>
      <text class="demo-note">navbar 自动为其右侧留出原生胶囊避让宽度</text>
      <view class="stage">
        <dd-navbar :fixed="false" :safe-area-inset-top="false" title="歌单" :show-back="false">
          <template #capsule>
            <dd-navbar-capsule @back="onBack" @menu="onMenu" />
          </template>
        </dd-navbar>
      </view>
    </view>

    <demo-footer />
  </view>
</template>

<script setup lang="ts">
import { DdNavbarCapsule, DdNavbar, DdTopNavbar } from '@didaoktv/didaoui-uniapp'

function onBack() {
  uni.showToast({ title: '返回', icon: 'none' })
}
function onMenu() {
  uni.showToast({ title: '更多', icon: 'none' })
}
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
.stage--row {
  display: flex;
  align-items: center;
  gap: 24rpx;
  padding: 32rpx;
}
</style>
