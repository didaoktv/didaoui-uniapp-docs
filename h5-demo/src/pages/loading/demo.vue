<template>
  <dd-navbar title="加载" />
  <view class="demo-page">

    <view class="demo-section">
      <text class="demo-title">Type — Circular / Spinner / Dots / Pulse</text>
      <view class="demo-row">
        <view class="demo-col" style="align-items:center">
          <dd-loading type="circular" />
          <text class="demo-note">Circular</text>
        </view>
        <view class="demo-col" style="align-items:center">
          <dd-loading type="spinner" />
          <text class="demo-note">Spinner</text>
        </view>
        <view class="demo-col" style="align-items:center">
          <dd-loading type="dots" />
          <text class="demo-note">Dots</text>
        </view>
        <view class="demo-col" style="align-items:center">
          <dd-loading type="pulse" />
          <text class="demo-note">Pulse</text>
        </view>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">Size — SM / MD / LG</text>
      <view class="demo-row">
        <view class="demo-col" style="align-items:center">
          <dd-loading type="circular" size="sm" />
          <text class="demo-note">SM</text>
        </view>
        <view class="demo-col" style="align-items:center">
          <dd-loading type="circular" size="md" />
          <text class="demo-note">MD</text>
        </view>
        <view class="demo-col" style="align-items:center">
          <dd-loading type="circular" size="lg" />
          <text class="demo-note">LG</text>
        </view>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">Size × Type 组合</text>
      <view class="demo-row">
        <dd-loading type="circular" size="sm" text="小" />
        <dd-loading type="dots" size="md" text="中" />
        <dd-loading type="pulse" size="lg" text="大" />
      </view>
      <view class="demo-row" style="margin-top:20rpx">
        <dd-loading type="dots" size="sm" />
        <dd-loading type="pulse" size="sm" />
        <dd-loading type="circular" size="lg" />
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">Color — 自定义颜色</text>
      <view class="demo-row">
        <dd-loading type="circular" color="#F5A623" />
        <dd-loading type="dots" color="var(--dd-accent)" />
        <dd-loading type="pulse" color="#E53935" />
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">Text — 文字提示</text>
      <view class="demo-row">
        <dd-loading type="circular" text="加载中..." />
        <dd-loading type="dots" text="请稍候" />
        <dd-loading type="pulse" text="处理中" />
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">Fullscreen — 全屏加载</text>
      <view class="demo-row">
        <dd-button type="primary" @click="showFullscreen">全屏加载 2s</dd-button>
      </view>
      <dd-loading :fullscreen="fs" text="加载中..." size="lg" />
    </view>

    <demo-footer />
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { DdLoading, DdButton } from '@didaoktv/didaoui-uniapp'

const fs = ref(false)

function showFullscreen() {
  fs.value = true
  setTimeout(() => (fs.value = false), 2000)
}
</script>

<style scoped>
.demo-page {  }
</style>