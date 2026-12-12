# 收银台支付面板 DdPaySheet

> 收银台支付面板：底部弹层，聚合「支付金额 + 支付渠道单选 + 确认按钮」，纯 UI 零件，不绑定任何支付渠道 SDK。

## 介绍

DdPaySheet 用于收银台/结算场景：底部弹层展示应付金额（`amount` 单位**分**，内部用 `dd-price` 渲染为元）、一组可单选的支付渠道（`channels`，选中项高亮并显示勾选圆点）与确认按钮（`loading` / 无水渠道时禁用）。渠道完全由使用方传入，组件不硬编码微信/支付宝等具体渠道；确认时通过 `confirm` 事件回传所选渠道的 `value`，由业务层发起下单。

::: warning 注意事项
- `amount` 单位为分（如 `6800` 渲染为 `¥68.00`）；不传（undefined）则不渲染金额区。
- `channels` 默认空数组；打开面板时若当前选中项不在列表内，自动回退选中第一个。
- 确认按钮在 `loading` 为 `true` 或无可选渠道时禁用；点击遮罩触发 `cancel`。
- 组件只负责 UI，**不接入任何渠道 SDK、不持有密钥**；签名/下单/轮询归服务端与业务 composable。
:::

## 代码演示

### 基础用法

:::demo
<DemoBlock>

```vue
<template>
  <dd-pay-sheet
    v-model="show"
    :amount="6800"
    :channels="channels"
    :loading="loading"
    confirm-text="确认支付"
    @confirm="onConfirm"
    @cancel="onCancel"
  />
</template>

<script setup lang="ts">
import { ref } from 'vue'
import type { PayChannel } from '@didaoktv/didaoui-uniapp'

const show = ref(false)
const loading = ref(false)
const channels: PayChannel[] = [
  { value: 'wx', label: '微信支付', icon: 'wechat-pay' },
  { value: 'ali', label: '支付宝', icon: 'alipay' },
  { value: 'wallet', label: '余额支付', icon: 'balance-pay' },
]

function onConfirm(value: string | number) {
  loading.value = true
  setTimeout(() => {
    loading.value = false
    show.value = false
  }, 1200)
}
function onCancel() {
  console.log('cancel')
}
</script>
```

</DemoBlock>
:::

### 无金额 / 自定义渠道

:::demo
<DemoBlock>

```vue
<template>
  <dd-pay-sheet
    v-model="show"
    title="选择结算方式"
    :channels="channels"
    @confirm="onConfirm"
  />
</template>

<script setup lang="ts">
import { ref } from 'vue'
import type { PayChannel } from '@didaoktv/didaoui-uniapp'

const show = ref(false)
const channels: PayChannel[] = [
  { value: 'stored', label: '储值卡余额' },
  { value: 'cash', label: '到店现金' },
]
function onConfirm(value: string | number) {
  console.log('pay with', value)
}
</script>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| modelValue | 面板显隐（v-model） | `boolean` | `false` |
| amount | 应付金额（单位：分），不传则不渲染金额区 | `number` | — |
| channels | 支付渠道列表 | `PayChannel[]` | `[]` |
| title | 面板标题（`header` 插槽可整体替换） | `string` | `'选择支付方式'` |
| loading | 确认按钮加载态 | `boolean` | `false` |
| confirmText | 确认按钮文案 | `string` | `'立即支付'` |
| customStyle | 自定义样式 | `CSSProperties \| string` | — |
| customClass | 自定义类名 | `string` | `''` |

### PayChannel

| 字段 | 说明 | 类型 |
|------|------|------|
| value | 渠道唯一标识，`confirm` 回传 | `string \| number` |
| label | 渠道显示名 | `string` |
| icon | 渠道图标（dd-icon name） | `string` |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| update:modelValue | 面板显隐变化 | `boolean` |
| confirm | 点击确认，回传所选渠道 value | `value: string \| number` |
| cancel | 用户主动关闭（点遮罩） | — |

### Slots

| 名称 | 说明 |
|------|------|
| header | 面板标题区（整体替换默认标题） |
| footer | 确认按钮下方附加内容 |
