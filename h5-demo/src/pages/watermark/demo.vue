<template>
  <dd-top-navbar title="水印" />
  <view class="demo-page">
    <view class="demo-section">
      <text class="demo-title">页面级水印</text>
      <text class="demo-note">铺满视口、穿透点击；默认文字「帝到KTV」，可见本页全屏平铺</text>
    </view>

    <view class="demo-section">
      <view class="row">
        <text class="lab">显示水印</text>
        <dd-switch v-model="show" />
      </view>
      <view class="row">
        <text class="lab">不透明度</text>
        <slider class="slider" :value="opacity" :min="0" :max="100" @changing="onOpacity" />
      </view>
      <view class="row">
        <text class="lab">文案</text>
        <input class="ipt" v-model="text" placeholder="水印文字" />
      </view>
    </view>

    <demo-footer />
  </view>

  <!-- 页面级水印：放在页面最后一个元素，fixed 铺满视口 -->
  <dd-watermark v-if="show" :text="text" :opacity="opacity / 100" :rotate="-20" />
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { DdTopNavbar, DdSwitch, DdWatermark } from '@didaoktv/didaoui-uniapp'

const show = ref(true)
const text = ref('帝到KTV')
const opacity = ref(15)

function onOpacity(e: any) {
  opacity.value = e.detail.value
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
.row {
  display: flex;
  align-items: center;
  gap: 24rpx;
  padding: 16rpx 0;
}
.lab {
  font-size: 28rpx;
  color: #F5F5F5;
  width: 140rpx;
  flex-shrink: 0;
}
.slider { flex: 1; }
.ipt {
  flex: 1;
  height: 64rpx;
  padding: 0 20rpx;
  background: #171717;
  border-radius: 12rpx;
  color: #F5F5F5;
  font-size: 28rpx;
}
</style>
