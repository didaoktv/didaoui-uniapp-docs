<template>
  <dd-top-navbar title="省市区选择" />
  <view class="demo-page">
    <view class="demo-section">
      <text class="demo-title">基础用法 Basic</text>
      <dd-button type="primary" @click="show = true">选择省市区</dd-button>
      <text class="demo-value">已选：{{ value.join(' / ') || '未选择' }}</text>
      <dd-area v-model:show="show" v-model="value" :data="areaData" @confirm="onConfirm" />
    </view>

    <view class="demo-section">
      <text class="demo-title">自定义字段 Custom Keys</text>
      <dd-button @click="show2 = true">选择（name / code）</dd-button>
      <text class="demo-value">已选：{{ value2.join(' / ') || '未选择' }}</text>
      <dd-area
        v-model:show="show2"
        v-model="value2"
        :data="areaData2"
        value-key="code"
        label-key="name"
      />
    </view>

    <dd-toast />
    <demo-footer />
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { DdArea, DdButton, DdToast } from '@didaoktv/didaoui-uniapp'
import { showToast } from '@didaoktv/didaoui-uniapp/components/dd-toast/dd-toast.vue'

const show = ref(false)
const value = ref<Array<string | number>>([])
const show2 = ref(false)
const value2 = ref<Array<string | number>>([])

const areaData = [
  {
    label: '广东省',
    value: '440000',
    children: [
      {
        label: '广州市',
        value: '440100',
        children: [
          { label: '天河区', value: '440106' },
          { label: '越秀区', value: '440104' }
        ]
      },
      {
        label: '深圳市',
        value: '440300',
        children: [{ label: '南山区', value: '440305' }]
      }
    ]
  },
  {
    label: '浙江省',
    value: '330000',
    children: [
      {
        label: '杭州市',
        value: '330100',
        children: [{ label: '西湖区', value: '330106' }]
      }
    ]
  }
]

const areaData2 = [
  {
    name: '北京市',
    code: '110000',
    children: [
      {
        name: '北京市',
        code: '110100',
        children: [{ name: '朝阳区', code: '110105' }]
      }
    ]
  }
]

function onConfirm(v: Array<string | number>) {
  showToast('已选 ' + v.join(' / '))
}
</script>

<style scoped>
.demo-value {
  display: block;
  margin-top: 16rpx;
  color: var(--dd-muted);
  font-size: 26rpx;
}
</style>
