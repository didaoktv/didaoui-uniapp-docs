<template>
  <dd-top-navbar title="结果页" />
  <view class="demo-page">
    <view class="demo-section">
      <text class="demo-title">状态 Status</text>
      <dd-result status="success" title="操作成功" description="您的操作已成功完成" />
      <dd-result status="error" title="支付失败" description="余额不足，请更换支付方式" />
      <dd-result status="warning" title="待处理" description="该订单存在风险，请稍后再试" />
      <dd-result status="info" title="提示" description="这是一条普通提示信息" />
    </view>

    <view class="demo-section">
      <text class="demo-title">底部操作 Extra</text>
      <dd-result status="success" title="预订成功" description="包厢已为您锁定 30 分钟">
        <template #extra>
          <dd-button type="primary" @click="tip('查看订单')">查看订单</dd-button>
        </template>
      </dd-result>
    </view>

    <dd-toast />
    <demo-footer />
  </view>
</template>

<script setup lang="ts">
import { DdResult, DdButton, DdToast } from '@didaoktv/didaoui-uniapp'
import { showToast } from '@didaoktv/didaoui-uniapp/components/dd-toast/dd-toast.vue'

function tip(m: string) {
  showToast(m)
}
</script>
