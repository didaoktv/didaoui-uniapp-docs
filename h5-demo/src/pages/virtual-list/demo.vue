<template>
  <dd-top-navbar title="虚拟列表" />
  <view class="demo-page">

    <view class="demo-section">
      <text class="demo-title">基础用法</text>
      <text class="demo-note">1000 条定高数据，只渲染可视区；作用域插槽拿 { item, index }</text>
      <dd-virtual-list :items="songs" :item-height="112" :height="800" v-slot="{ item, index }">
        <view class="song">
          <text class="song__idx">{{ index + 1 }}</text>
          <text class="song__name">{{ item.name }}</text>
          <text class="song__singer">{{ item.singer }}</text>
        </view>
      </dd-virtual-list>
    </view>

    <view class="demo-section">
      <text class="demo-title">触底加载</text>
      <text class="demo-note">监听 scrolltolower 追加数据</text>
      <dd-virtual-list
        :items="rows"
        :item-height="96"
        :height="640"
        @scrolltolower="loadMore"
        v-slot="{ item }"
      >
        <view class="row">{{ item.text }}</view>
      </dd-virtual-list>
    </view>

    <demo-footer />
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { DdVirtualList, DdTopNavbar } from '@didaoktv/didaoui-uniapp'

interface Song {
  name: string
  singer: string
}

const songs = ref<Song[]>(
  Array.from({ length: 1000 }, (_, i) => ({
    name: `歌曲 ${i + 1}`,
    singer: `歌手 ${(i % 20) + 1}`,
  })),
)

interface Row {
  text: string
}

const rows = ref<Row[]>(Array.from({ length: 50 }, (_, i) => ({ text: `第 ${i + 1} 行` })))

function loadMore() {
  const start = rows.value.length
  rows.value = rows.value.concat(
    Array.from({ length: 50 }, (_, i) => ({ text: `第 ${start + i + 1} 行` })),
  )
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
.song {
  display: flex;
  align-items: center;
  gap: 24rpx;
  height: 112rpx;
  padding: 0 32rpx;
  background: var(--dd-bg-card);
  border-bottom: 1rpx solid var(--dd-rule);
  box-sizing: border-box;
}
.song__idx {
  color: var(--dd-muted);
  font-size: 24rpx;
  width: 60rpx;
  flex: none;
}
.song__name {
  flex: 1;
  color: #F5F5F5;
  font-size: 28rpx;
}
.song__singer {
  color: var(--dd-muted);
  font-size: 24rpx;
  flex: none;
}
.row {
  height: 96rpx;
  line-height: 96rpx;
  padding: 0 32rpx;
  color: #F5F5F5;
  background: var(--dd-bg-card);
  border-bottom: 1rpx solid var(--dd-rule);
  box-sizing: border-box;
}
</style>
