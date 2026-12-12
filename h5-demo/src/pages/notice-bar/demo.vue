<template>
  <dd-top-navbar title="通告栏" />
  <view class="demo-page">

    <view class="demo-section">
      <text class="demo-title">基础用法</text>
      <text class="demo-note">文本超一屏自动横向滚动，speed 控制一圈耗时（秒）</text>
      <dd-notice-bar text="本店 22:00 后包房 8 折，会员叠加满减券，欢迎咨询前台。" />
    </view>

    <view class="demo-section">
      <text class="demo-title">图标与关闭</text>
      <text class="demo-note">left-icon 传图标名；closable 显示关闭按钮并触发 close</text>
      <dd-notice-bar
        text="系统将于今日凌晨 02:00 进行维护，期间暂停点歌服务。"
        left-icon="bullhorn-o"
        closable
        @close="onClose"
      />
    </view>

    <view class="demo-section">
      <text class="demo-title">自定义配色</text>
      <text class="demo-note">background / color 覆盖默认警示配色</text>
      <dd-notice-bar
        text="恭喜您获得一张 50 元无门槛代金券，已存入卡包。"
        left-icon="gift-o"
        background="rgba(76, 175, 80, 0.14)"
        color="#4CAF50"
      />
      <view style="height:24rpx"></view>
      <dd-notice-bar
        text="今日新歌已更新，快去点歌台看看吧。"
        left-icon="music-o"
        background="rgba(45, 75, 160, 0.18)"
        color="#5C7CE0"
      />
    </view>

    <view class="demo-section">
      <text class="demo-title">静态不滚动</text>
      <text class="demo-note">scrollable = false，超宽裁切</text>
      <dd-notice-bar
        :scrollable="false"
        text="静态通告：超长文本会被裁切，不滚动。"
      />
    </view>

    <demo-footer />
  </view>
</template>

<script setup lang="ts">
import { DdNoticeBar, DdTopNavbar } from '@didaoktv/didaoui-uniapp'

function onClose() {
  uni.showToast({ title: '已关闭', icon: 'none' })
}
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
</style>
