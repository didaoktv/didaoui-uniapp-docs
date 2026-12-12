<template>
  <dd-top-navbar title="滚动容器" />
  <view class="demo-page">
    <view class="demo-section">
      <text class="demo-title">基础滚动</text>
      <text class="demo-note">offset-top 传 0，customStyle 指定高度；内容超出即可滚动</text>
      <view class="stage">
        <dd-scroll-view :offset-top="0" customStyle="height:320px">
          <view v-for="i in 40" :key="i" class="row">列表项 {{ i }}</view>
        </dd-scroll-view>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">触底加载</text>
      <text class="demo-note">滚到底部触发 scrolltolower，lowerThreshold 为提前量（rpx）</text>
      <view class="stage">
        <dd-scroll-view :offset-top="0" :lower-threshold="80" customStyle="height:320px" @scrolltolower="onLower">
          <view v-for="i in items" :key="i" class="row">第 {{ i }} 条</view>
        </dd-scroll-view>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">下拉刷新</text>
      <text class="demo-note">refresh 复用 dd-pull-refresh；v-model:refreshing 受控收尾</text>
      <view class="stage">
        <dd-scroll-view
          :offset-top="0"
          refresh
          v-model:refreshing="refreshing"
          customStyle="height:320px"
          @refreshed="onRefreshed"
        >
          <view v-for="i in 20" :key="i" class="row">内容 {{ i }}</view>
        </dd-scroll-view>
      </view>
    </view>

    <demo-footer />
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { DdScrollView, DdTopNavbar } from '@didaoktv/didaoui-uniapp'

const items = ref(20)
const refreshing = ref(false)

function onLower() {
  items.value += 10
}
function onRefreshed() {
  setTimeout(() => {
    refreshing.value = false
  }, 1200)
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
.row {
  padding: 24rpx 32rpx;
  border-bottom: 1rpx solid #262626;
  color: #D9D9D9;
  font-size: 28rpx;
}
</style>
