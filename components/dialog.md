# 对话框 DdDialog

> 三合一浮层：居中卡片（默认）/ 底部上滑面板（placement=bottom）/ 语义告警（iconType）合为一体，吸收原 DdModal 与 DdAlert。页面级 fixed 居中，round-button 与告警模式用胶囊按钮。

## 介绍

DdDialog 是通用对话框，通过 `v-model` 控制显隐，`title` / `message` 配置内容。提供 default（分隔线按钮）与 round-button（堆叠胶囊按钮）两种主题。`placement="bottom"` 切换为底部上滑面板（自带拖拽把手 + 安全区适配，吸收原 DdModal bottom-sheet）；`iconType` 设置语义图标后转为告警式（112rpx 渐变图标圆 + 横向胶囊按钮，吸收原 DdAlert）。为兼容小程序，未使用 Teleport，采用页面级 fixed 定位。默认仅显示确认按钮，可开启取消按钮形成双按钮组合。当不传 `message` 时，body 区域渲染 default 插槽，支持自定义内容；`header`/`footer` 插槽可自定义头部与底部操作区。

## 代码演示

### 基础用法

默认 `theme="default"`，单确认按钮，`message` 配置文案。

:::demo
<DemoBlock>

```vue
<template>
  <dd-button type="primary" @click="show = true">打开</dd-button>
  <dd-dialog
    v-model="show"
    title="预订成功"
    message="请提前 15 分钟到店确认房台"
  />
</template>

<script setup>
import { ref } from 'vue'
const show = ref(false)
</script>
```

</DemoBlock>
:::

### 双按钮确认

开启 `showCancelButton`，配合 confirm/cancel 事件。

:::demo
<DemoBlock>

```vue
<template>
  <dd-button type="danger" @click="show = true">取消预订</dd-button>
  <dd-dialog
    v-model="show"
    title="提示"
    message="确认取消该预订吗？"
    show-cancel-button
    @confirm="onConfirm"
    @cancel="onCancel"
  />
</template>

<script setup>
import { ref } from 'vue'
const show = ref(false)
function onConfirm() { console.log('确认') }
function onCancel() { console.log('取消') }
</script>
```

</DemoBlock>
:::

### 圆角按钮主题

`theme="round-button"` 将底部按钮切换为堆叠胶囊，确认按钮为金色填充，适合升级提示等强 CTA 场景。

:::demo
<DemoBlock>

```vue
<template>
  <dd-button type="primary" @click="show = true">升级提示</dd-button>
  <dd-dialog
    v-model="show"
    title="升级包房"
    message="是否升级为 VIP 包房？"
    theme="round-button"
    show-cancel-button
    confirm-button-text="升级"
  />
</template>

<script setup>
import { ref } from 'vue'
const show = ref(false)
</script>
```

</DemoBlock>
:::

### 底部面板（placement="bottom"）

`placement="bottom"` 从底部上滑，自带拖拽把手与底部安全区适配，适合移动端操作列表。底部操作区可放默认按钮或 `footer` 插槽。

:::demo
<DemoBlock>

```vue
<template>
  <dd-button type="primary" @click="show = true">选择支付方式</dd-button>
  <dd-dialog v-model="show" placement="bottom" title="选择支付方式" show-cancel-button>
    <view style="padding:24rpx 0">
      <dd-cell title="微信支付" value="推荐" />
      <dd-cell title="支付宝" />
      <dd-cell title="余额支付" value="¥ 128.00" />
    </view>
  </dd-dialog>
</template>

<script setup>
import { ref } from 'vue'
const show = ref(false)
</script>
```

</DemoBlock>
:::

### 语义告警（iconType）

`icon-type` 设置后卡片转为告警式：112rpx 渐变图标圆 + 横向胶囊按钮。五种语义：info / success / warning / error / confirm。

:::demo
<DemoBlock>

```vue
<template>
  <view style="display:flex;gap:16rpx;flex-wrap:wrap">
    <dd-button type="danger" @click="del = true">删除</dd-button>
    <dd-button type="primary" @click="ok = true">提交</dd-button>
  </view>
  <dd-dialog
    v-model="del"
    icon-type="confirm"
    title="确认删除？"
    message="删除后不可恢复，请谨慎操作"
    show-cancel-button
    confirm-button-text="删除"
  />
  <dd-dialog
    v-model="ok"
    icon-type="success"
    title="预订成功"
    message="请提前 15 分钟到店确认房台"
    confirm-button-text="知道了"
  />
</template>

<script setup>
import { ref } from 'vue'
const del = ref(false)
const ok = ref(false)
</script>
```

</DemoBlock>
:::

### 关闭按钮与自定义插槽

`show-close` 显示右上角关闭按钮；`header` / `footer` 插槽可替换头部与底部操作区。

:::demo
<DemoBlock>

```vue
<template>
  <dd-button type="primary" @click="show = true">自定义弹层</dd-button>
  <dd-dialog v-model="show" show-close width="600rpx">
    <template #header>
      <text style="font-weight:700">自定义标题</text>
    </template>
    <view>这里是自定义 body 内容。</view>
    <template #footer>
      <view style="display:flex;gap:16rpx;padding-top:16rpx">
        <dd-button type="secondary" @click="show = false">取消</dd-button>
        <dd-button type="primary" @click="show = false">确定</dd-button>
      </view>
    </template>
  </dd-dialog>
</template>

<script setup>
import { ref } from 'vue'
const show = ref(false)
</script>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| modelValue | 是否显示（支持 v-model） | `boolean` | `false` |
| title | 标题（为空时不显示头部） | `string` | `''` |
| message | 文案（为空时渲染 default 插槽） | `string` | `''` |
| theme | 主题：default 分隔线按钮 / round-button 胶囊按钮 | `'default' \| 'round-button'` | `'default'` |
| placement | 展示位置：center 居中卡片 / bottom 底部上滑面板 | `'center' \| 'bottom'` | `'center'` |
| iconType | 语义图标（设置后转告警式：图标圆 + 胶囊按钮） | `'' \| 'info' \| 'success' \| 'warning' \| 'error' \| 'confirm'` | `''` |
| showClose | 是否显示右上角关闭按钮 | `boolean` | `false` |
| showConfirmButton | 是否显示确认按钮 | `boolean` | `true` |
| showCancelButton | 是否显示取消按钮 | `boolean` | `false` |
| confirmButtonText | 确认按钮文案 | `string` | `'确认'` |
| cancelButtonText | 取消按钮文案 | `string` | `'取消'` |
| confirmColor | 确认按钮颜色（default 主题为文字色，round-button 为背景色） | `string` | `''` |
| cancelColor | 取消按钮文字色（default 主题） | `string` | `''` |
| width | 卡片宽度（number 按 rpx 处理） | `string \| number` | `'640rpx'` |
| closeOnClickOverlay | 点击遮罩是否关闭（触发 cancel） | `boolean` | `false` |
| customClass | 根节点自定义类名 | `string` | `''` |
| customStyle | 根节点自定义样式 | `Record<string, string \| number> \| string` | `''` |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| update:modelValue | 显隐变化时触发 | `val: boolean` |
| confirm | 点击确认按钮时触发（触发后自动关闭） | 无 |
| cancel | 点击取消按钮 / 点击遮罩关闭时触发 | 无 |
| close | 关闭时触发 | 无 |

### Slots

| 名称 | 说明 |
|------|------|
| default | 自定义 body 内容（message 为空时渲染） |
| header | 自定义头部（覆盖 title） |
| footer | 自定义底部操作区（覆盖默认按钮） |

## 设计规范

::: tip 最佳实践
- 强 CTA 场景（如升级提示）使用 round-button 主题。
- 必须确认的场景设置 `closeOnClickOverlay=false`。
- 不传 message 时用 default 插槽自定义内容。
:::

::: warning 注意事项
- 不要使用 Teleport（与小程序不兼容，组件已用页面级 fixed 定位替代）。
- 不要期待 Esc 关闭（未实现键盘交互）。
:::
