# 弹出层 DdPopup

> 多用途 5 位置弹出层（top/bottom/left/right/center），过渡时长由 CSS 变量驱动，可选遮罩与关闭按钮，圆角方向随位置自适应。

## 介绍

DdPopup 是通用的弹出层容器，支持 top / bottom / left / right / center 五个弹出位置，覆盖底部面板、侧边抽屉、居中对话框等场景。通过 `v-model` 控制显隐，`position` 切换弹出方向，`round` 开启方向自适应圆角。可配置遮罩、关闭按钮（4 个角位）、安全区适配。提供 open/opened/close/closed 四个时机事件，opened/closed 在过渡完成后触发。传入非空 `items` 时切换为底部动作面板预设（毛玻璃网格，吸收原 `dd-action-sheet`）。

## 代码演示

### 底部弹出

`position="bottom"`（默认）配合 `round` 圆角，是最常用的底部面板形态。

:::demo
<DemoBlock>

```vue
<template>
  <dd-button type="primary" @click="show = true">底部弹出</dd-button>
  <dd-popup v-model="show" position="bottom" round>
    <view style="padding:32rpx;color:var(--dd-text-primary)">底部面板内容</view>
  </dd-popup>
</template>

<script setup>
import { ref } from 'vue'
const show = ref(false)
</script>
```

</DemoBlock>
:::

### 居中弹出

`position="center"` 使用淡入 + 缩放动画，配合 `round` 适合对话框形态。

:::demo
<DemoBlock>

```vue
<template>
  <dd-button type="primary" @click="show = true">居中弹出</dd-button>
  <dd-popup v-model="show" position="center" round>
    <view style="padding:48rpx;width:560rpx;color:var(--dd-text-primary)">居中内容</view>
  </dd-popup>
</template>

<script setup>
import { ref } from 'vue'
const show = ref(false)
</script>
```

</DemoBlock>
:::

### 侧边弹出与关闭按钮

`position="right"` 配合 `closeable` 显示关闭按钮，`closeIconPosition` 控制角位，适合侧边筛选面板。

:::demo
<DemoBlock>

```vue
<template>
  <dd-button type="primary" @click="show = true">右侧弹出</dd-button>
  <dd-popup
    v-model="show"
    position="right"
    :duration="0.3"
    closeable
    close-icon-position="top-left"
    width="80%"
  >
    <view style="padding:32rpx;color:var(--dd-text-primary)">侧边面板内容</view>
  </dd-popup>
</template>

<script setup>
import { ref } from 'vue'
const show = ref(false)
</script>
```

</DemoBlock>
:::

### 动作面板预设（原 DdActionSheet）

传入非空 `items` 即切换为底部动作面板：毛玻璃背景 + 拖拽把手 + 网格操作项 + 取消按钮，点击项后抛 `select` 并自动关闭。`columns` 控制每行列数（默认 4），`showCancel` / `cancelText` 控制取消按钮，`item.color` / `item.iconColor` 自定义圆底与前景色。

:::demo
<DemoBlock>

```vue
<template>
  <dd-button type="primary" @click="show = true">打开动作面板</dd-button>
  <dd-popup
    v-model="show"
    title="房间操作"
    :items="items"
    @select="onSelect"
  />
</template>

<script setup>
import { ref } from 'vue'
const show = ref(false)
const items = [
  { name: '开房', icon: 'home-o' },
  { name: '续单', icon: 'clock' },
  { name: '清扫', icon: 'brush-o' },
  { name: '解锁', icon: 'lock' },
]
function onSelect(item, index) {
  console.log('选中', item.name, index)
}
</script>
```

</DemoBlock>
:::

## 原生组件覆盖兜底（nativeSafe）

`video`/`map`/`canvas` 等**原生组件**层级永远在最上层。现代微信基础库默认同层渲染已能让普通 `view` 弹层正确盖住它们；老基础库、抖音端、部分 App 仍可能露馅时，可开 `nativeSafe`：

```vue
<template>
  <dd-popup v-model="show" native-safe :native-components="['video']">
    <view style="padding:40rpx">弹层内容</view>
  </dd-popup>
</template>
```

::: warning 使用边界
- 仅小程序端遮罩改 `cover-view`；**面板内容（含图标/按钮/输入等富内容）仍依赖同层渲染**，`cover-view` 只能容纳 `cover-view`/`cover-image`，无法承载本库面板。
- 若原生组件之上必须展示富内容面板，建议：优先依赖同层渲染（默认）、弹层期间隐藏/替换原生组件，或 App 端改用 subNVue。
- 默认关闭，仅为极端端兜底。
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| modelValue | 是否显示（支持 v-model） | `boolean` | `false` |
| title | 标题行纯文字（可被 `title` 插槽覆盖） | `string` | `''` |
| items | 动作面板预设：传入非空数组即渲染 bottom 网格（吸收原 `dd-action-sheet`），忽略默认插槽 | `ActionItem[]` | `[]` |
| columns | 动作面板每行列数 | `number` | `4` |
| showCancel | 动作面板是否显示取消按钮 | `boolean` | `true` |
| cancelText | 动作面板取消按钮文案 | `string` | `'取消'` |
| position | 弹出位置 | `'top' \| 'bottom' \| 'left' \| 'right' \| 'center'` | `'bottom'` |
| round | 是否圆角（方向随位置自适应） | `boolean` | `false` |
| overlay | 是否显示遮罩 | `boolean` | `true` |
| closeable | 是否显示关闭按钮 | `boolean` | `false` |
| closeIconPosition | 关闭按钮位置 | `'top-left' \| 'top-right' \| 'bottom-left' \| 'bottom-right'` | `'top-right'` |
| safeAreaInsetBottom | 是否适配底部安全区（bottom 位置） | `boolean` | `true` |
| duration | 过渡时长（秒） | `number` | `0.3` |
| width | 面板宽度（left/right 位置生效） | `string` | `''` |
| height | 面板高度（top/bottom 位置生效） | `string` | `''` |
| closeOnClickOverlay | 点击遮罩是否关闭 | `boolean` | `true` |
| nativeSafe | 原生组件层级兜底：开启时小程序端遮罩改用 `cover-view`（面板富内容仍依赖同层渲染） | `boolean` | `false` |
| nativeComponents | 当前页存在的原生组件类型（如 `['video','map']`），非空才启用兜底 | `string[]` | `[]` |
| zIndex | 层级（遮罩为 zIndex，面板为 zIndex+1） | `number` | `2000` |
| customClass | 根节点自定义类名 | `string` | `''` |
| customStyle | 根节点自定义样式 | `Record<string, string \| number> \| string` | `''` |

ActionItem 结构（动作面板预设）：

| 字段 | 说明 | 类型 |
|------|------|------|
| name | 操作名称（必填，无 icon 时取首字作图标） | `string` |
| icon | 图标名（dd-icon 名称） | `string` |
| color | 自定义圆底底色（默认金色渐变 + glow） | `string` |
| iconColor | 圆底内图标 / 首字颜色；浅色底时需传深色避免白字看不清，默认白 | `string` |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| update:modelValue | 显隐变化时触发 | `val: boolean` |
| open | 打开时立即触发 | 无 |
| opened | 打开过渡完成后触发 | 无 |
| close | 关闭时立即触发 | 无 |
| closed | 关闭过渡完成后触发 | 无 |
| click-overlay | 点击遮罩时触发 | 无 |
| click-close-icon | 点击关闭按钮时触发 | 无 |
| select | 动作面板选中某项时触发（触发后自动关闭） | `item: ActionItem, index: number` |

### Slots

| 名称 | 说明 |
|------|------|
| title | 标题行自定义内容（覆盖 `title` prop 纯文字，带分隔线） |
| default | 弹出层内容 |

## 设计规范

::: tip 最佳实践
- bottom + round 用于底部面板。
- center 用于对话框/模态。
- bottom 弹出开启 safeAreaInsetBottom。
- 侧边面板配合 closeable 与合适的 closeIconPosition。
- 内联浮动面板设置 `overlay=false`。
:::

::: warning 注意事项
- 不要在相同 zIndex 堆叠多个 popup。
- 不要忘记处理 update:modelValue 关闭。
- opened/closed 基于 setTimeout(duration*1000)，可能有轻微漂移。
:::
