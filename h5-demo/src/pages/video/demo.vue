<template>
  <dd-top-navbar title="视频" />
  <view class="demo-page">
    <view class="demo-section">
      <text class="demo-title">基础用法 Basic</text>
      <dd-video :src="src" :poster="poster" />
    </view>

    <view class="demo-section">
      <text class="demo-title">自动播放 + 静音 Autoplay Muted</text>
      <dd-video :src="src" autoplay muted loop object-fit="cover" height="360rpx" />
    </view>

    <view class="demo-section">
      <text class="demo-title">自定义高度 Height</text>
      <dd-video :src="src" :poster="poster" height="480rpx" object-fit="fill" />
    </view>

    <demo-footer />
  </view>
</template>

<script setup lang="ts">
import { DdVideo } from '@didaoktv/didaoui-uniapp'

const src = 'https://qiniu-web-assets.dcloud.net.cn/unidoc/zh/2minute-demo.mp4'
const poster = 'https://picsum.photos/seed/ddvideo/750/422'
</script>
