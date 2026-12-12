<template>
  <dd-top-navbar title="页面骨架" />
  <view class="demo-page">
    <view class="demo-section">
      <text class="demo-title">基础三段式</text>
      <text class="demo-note">导航 + 可滚动内容 + 吸底操作栏（footer 自带底部安全区）</text>
      <view class="stage stage--tall">
        <dd-page title="包房详情" embedded customStyle="height:100%" @back="onBack">
          <view v-for="i in 30" :key="i" class="row">列表项 {{ i }}</view>
          <template #footer>
            <view class="footer-bar">
              <dd-button type="primary" block round>立即预订</dd-button>
            </view>
          </template>
        </dd-page>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">自定义导航区</text>
      <text class="demo-note">navbar=false 关闭内置导航，改用 header 插槽自绘顶部</text>
      <view class="stage stage--tall">
        <dd-page :navbar="false" embedded customStyle="height:100%">
          <template #header>
            <view class="my-header">自定义头部</view>
          </template>
          <view v-for="i in 20" :key="i" class="row">内容 {{ i }}</view>
        </dd-page>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">关掉内容滚动</text>
      <text class="demo-note">scroll=false 时内容区改由普通容器承载</text>
      <view class="stage stage--tall">
        <dd-page :scroll="false" embedded customStyle="height:100%">
          <view class="row">静态内容，不单独开滚动区</view>
        </dd-page>
      </view>
    </view>

    <demo-footer />
  </view>
</template>

<script setup lang="ts">
import { DdPage, DdButton, DdTopNavbar } from '@didaoktv/didaoui-uniapp'

function onBack() {
  uni.showToast({ title: '返回', icon: 'none' })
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
.stage--tall { height: 520px; }
.row {
  padding: 24rpx 32rpx;
  border-bottom: 1rpx solid #262626;
  color: #D9D9D9;
  font-size: 28rpx;
}
.my-header {
  padding: 24rpx 32rpx;
  background: #1f1f1f;
  color: #F5F5F5;
  font-size: 30rpx;
  font-weight: 600;
}
.footer-bar {
  padding: 16rpx 32rpx;
  background: #171717;
  border-top: 1rpx solid #262626;
}
</style>
