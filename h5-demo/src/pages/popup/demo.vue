<template>
  <dd-navbar title="弹出层" />
  <view class="demo-page">

    <view class="demo-section">
      <text class="demo-title">Position — Top / Bottom / Left / Right / Center</text>
      <view class="demo-row">
        <dd-button size="sm" type="primary" @click="open('top')">顶部</dd-button>
        <dd-button size="sm" type="primary" @click="open('bottom')">底部</dd-button>
        <dd-button size="sm" type="primary" @click="open('left')">左侧</dd-button>
        <dd-button size="sm" type="primary" @click="open('right')">右侧</dd-button>
        <dd-button size="sm" type="primary" @click="open('center')">居中</dd-button>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">Round / Closeable</text>
      <view class="demo-row">
        <dd-button size="sm" type="primary" @click="openRounded('bottom')">圆角 + 关闭</dd-button>
        <dd-button size="sm" type="primary" @click="openRounded('center')">居中圆角</dd-button>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">CloseIconPosition</text>
      <view class="demo-row">
        <dd-button size="sm" type="primary" @click="openIcon('top-left')">左上</dd-button>
        <dd-button size="sm" type="primary" @click="openIcon('top-right')">右上</dd-button>
        <dd-button size="sm" type="primary" @click="openIcon('bottom-left')">左下</dd-button>
        <dd-button size="sm" type="primary" @click="openIcon('bottom-right')">右下</dd-button>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">Overlay / CloseOnClickOverlay</text>
      <view class="demo-row">
        <dd-button size="sm" type="primary" @click="openNoOverlay">无遮罩</dd-button>
        <dd-button size="sm" type="primary" @click="openNoClose">遮罩不关闭</dd-button>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">Width / Height 自定义</text>
      <view class="demo-row">
        <dd-button size="sm" type="primary" @click="openCustomSize">自定义尺寸</dd-button>
      </view>
    </view>

    <view class="demo-section">
      <text class="demo-title">动作面板预设 — 传 items 即启用底部网格</text>
      <view class="demo-row">
        <dd-button size="sm" type="primary" @click="showSheet4 = true">4 列</dd-button>
        <dd-button size="sm" type="primary" @click="showSheet3 = true">3 列</dd-button>
        <dd-button size="sm" type="ghost" @click="showSheetColor = true">自定义颜色</dd-button>
      </view>
    </view>

    <dd-popup v-model="show" :position="pos" round closeable>
      <view class="popup-content">弹出层内容（{{ pos }}）</view>
    </dd-popup>

    <dd-popup v-model="showRounded" :position="posRounded" round closeable>
      <view class="popup-content">圆角弹出层</view>
    </dd-popup>

    <dd-popup v-model="showIcon" :close-icon-position="iconPos" closeable>
      <view class="popup-content">关闭按钮位置：{{ iconPos }}</view>
    </dd-popup>

    <dd-popup v-model="showNoOverlay" :overlay="false" :close-on-click-overlay="false">
      <view class="popup-content">无遮罩弹出层</view>
    </dd-popup>

    <dd-popup v-model="showNoClose" :close-on-click-overlay="false" closeable>
      <view class="popup-content">
        遮罩点击不关闭
        <dd-button size="sm" type="primary" style="margin-top:20rpx" @click="showNoClose = false">关闭</dd-button>
      </view>
    </dd-popup>

    <dd-popup v-model="showCustomSize" position="left" width="400rpx" closeable round>
      <view class="popup-content">宽度 400rpx</view>
    </dd-popup>

    <dd-popup v-model="showSheet4" title="房间操作" :items="sheetItems4" @select="onSheetSelect" />
    <dd-popup v-model="showSheet3" title="快捷操作" :items="sheetItems3" :columns="3" @select="onSheetSelect" />
    <dd-popup v-model="showSheetColor" title="自定义图标颜色" :items="sheetItemsColor" @select="onSheetSelect" />

    <dd-toast />

    <demo-footer />
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { DdPopup, DdButton, DdToast } from '@didaoktv/didaoui-uniapp'
import { showToast } from '@didaoktv/didaoui-uniapp/components/dd-toast/dd-toast.vue'

const show = ref(false)
const pos = ref<'left' | 'right' | 'bottom' | 'center' | 'top'>('bottom')
const showRounded = ref(false)
const posRounded = ref<'left' | 'right' | 'bottom' | 'center' | 'top'>('bottom')
const showIcon = ref(false)
const iconPos = ref<'top-left' | 'top-right' | 'bottom-left' | 'bottom-right'>('top-right')
const showNoOverlay = ref(false)
const showNoClose = ref(false)
const showCustomSize = ref(false)

// 动作面板预设（原 dd-action-sheet）：传非空 items 即启用底部网格
const showSheet4 = ref(false)
const showSheet3 = ref(false)
const showSheetColor = ref(false)
const sheetItems4 = [
  { name: '带客' },
  { name: '开房' },
  { name: '续单' },
  { name: '清扫' },
  { name: '解锁' },
  { name: '设备' },
]
const sheetItems3 = [
  { name: '开房' },
  { name: '预订' },
  { name: '置闲' },
  { name: '解锁' },
  { name: '会员' },
]
const sheetItemsColor = [
  { name: '金色', icon: 'star', color: '#F5D76E', iconColor: '#7A5B00' },
  { name: '蓝色', icon: 'music', color: '#4e6eb2' },
  { name: '红色', icon: 'like-o', color: '#E53935' },
  { name: '绿色', icon: 'success', color: '#4CAF50' },
]
function onSheetSelect(e: { name: string }) { showToast({ message: '选择：' + e.name }) }

type PopupPos = 'left' | 'right' | 'bottom' | 'center' | 'top'
type IconPos = 'top-left' | 'top-right' | 'bottom-left' | 'bottom-right'

function open(p: PopupPos) { pos.value = p; show.value = true }
function openRounded(p: PopupPos) { posRounded.value = p; showRounded.value = true }
function openIcon(p: IconPos) { iconPos.value = p; showIcon.value = true }
function openNoOverlay() { showNoOverlay.value = true }
function openNoClose() { showNoClose.value = true }
function openCustomSize() { showCustomSize.value = true }
</script>

<style scoped>
.demo-page {  }
.popup-content {
  padding: 48rpx;
  color: var(--dd-muted);
  min-height: 200rpx;
}
</style>