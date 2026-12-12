<template>
  <dd-top-navbar title="导航栏" />
  <view class="demo-page">
    <view class="demo-section">
      <text class="demo-title">基础（返回 + 标题）</text>
      <text class="demo-note">left 返回箭头 / 居中标题 / 右侧自动避让胶囊</text>
      <view class="stage">
        <dd-navbar :fixed="false" :safe-area-inset-top="false" title="包房详情" @back="onBack" />
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">自定义右侧</text>
      <text class="demo-note">right 插槽放操作；无需自己算胶囊宽度</text>
      <view class="stage">
        <dd-navbar :fixed="false" :safe-area-inset-top="false" title="会员中心" :show-back="false">
          <template #right>
            <text class="act">编辑</text>
          </template>
        </dd-navbar>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">透明 + 下方扩展</text>
      <text class="demo-note">transparent 关闭毛玻璃；below 插槽追加搜索区</text>
      <view class="stage stage--color">
        <dd-navbar :fixed="false" :safe-area-inset-top="false" transparent :border="false" title="发现">
          <template #below>
            <view class="below">
              <dd-search-bar placeholder="搜索歌曲、歌手" />
            </view>
          </template>
        </dd-navbar>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">禁用左右</text>
      <text class="demo-note">left-disabled / right-disabled</text>
      <view class="stage">
        <dd-navbar
          :fixed="false"
          :safe-area-inset-top="false"
          title="禁用态"
          left-disabled
          right-disabled
        />
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">大标题压缩（large-title）</text>
      <text class="demo-note">拖动滑杆模拟滚动：大标题压缩淡出，居中标题随之淡入</text>
      <view class="stage stage--color stage--tall">
        <dd-navbar
          :fixed="false"
          :safe-area-inset-top="false"
          mode="large-title"
          :scroll-top="largeScroll"
          title="大标题导航"
          :show-back="false"
        />
      </view>
      <view class="row">
        <text class="lab">滚动</text>
        <slider class="slider" :value="largeScroll" :min="0" :max="60" @changing="largeScroll = $event.detail.value" />
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">磨砂压缩（frosted）</text>
      <text class="demo-note">拖动滑杆：导航栏由透明渐显毛玻璃，并轻微压缩内容行</text>
      <view class="stage stage--color stage--tall">
        <dd-navbar
          :fixed="false"
          :safe-area-inset-top="false"
          mode="frosted"
          :scroll-top="frostScroll"
          title="磨砂导航"
          :show-back="false"
        />
      </view>
      <view class="row">
        <text class="lab">滚动</text>
        <slider class="slider" :value="frostScroll" :min="0" :max="60" @changing="frostScroll = $event.detail.value" />
      </view>
    </view>

    <demo-footer />
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { DdNavbar, DdTopNavbar, DdSearchBar } from '@didaoktv/didaoui-uniapp'

const largeScroll = ref(0)
const frostScroll = ref(0)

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
.stage--color {
  background: linear-gradient(135deg, #3a2f18, #1e2a44);
}
.stage--tall {
  height: 200rpx;
}
.row {
  display: flex;
  align-items: center;
  gap: 24rpx;
  padding: 16rpx 0;
}
.lab {
  font-size: 28rpx;
  color: var(--dd-muted);
  width: 120rpx;
  flex-shrink: 0;
}
.slider { flex: 1; }
.act {
  color: var(--dd-primary-400);
  font-size: 28rpx;
}
.below {
  padding: 16rpx;
}
</style>
