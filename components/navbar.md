# 导航栏 DdNavbar

> 自定义导航栏：状态栏占位 + 内容行 + 可选下方扩展槽；自动读取原生胶囊信息做右侧避让，`fixed` 时输出等高占位块。吃 `safeAreaInsetTop`、`transparent`、`border`，槽 `left/default/right/capsule/below`；`mode` 支持 `ios` 居中标题 / `large-title` 大标题滚动压缩 / `frosted` 磨砂压缩。

::: tip 与系统导航栏的关系
DdNavbar 是**自定义导航栏**，需页面在 `pages.json` 设置 `navigationStyle: "custom"`（隐藏原生导航栏后自行绘制）。状态栏高度与胶囊信息由 `libs/host` 统一收口：微信小程序读真实 `getMenuButtonBoundingClientRect`，其余端降级为 44 / 96 经验值。
:::

## 介绍

DdNavbar 由 `libs/host` 提供的 `getStatusBarHeight()` / `getCapsuleInfo()` 驱动：状态栏占位高度动态获取，内容行高度对齐原生胶囊垂直居中，右侧根据 `reserveRight` 自动避让胶囊，避免自定义右侧内容被遮挡。返回箭头用 dd-icon 字体图标渲染（无 SVG，小程序兼容）。`fixed` 为 `true` 时默认追加一个等高的 `.dd-navbar__placeholder` 占位块，防止页面内容被固定栏盖住。

## 代码演示

### 基础用法

`title` + 默认返回按钮；`fixed` 默认固定顶部并输出占位块。

:::demo
<DemoBlock>

```vue
<template>
  <dd-navbar title="包房详情" @back="onBack" />
</template>

<script setup>
function onBack() { uni.navigateBack() }
</script>
```

</DemoBlock>
:::

### 自定义左右与标题

用 `left` / `default` / `right` 插槽完全自定义内容；`back-text` 追加返回文字。

:::demo
<DemoBlock>

```vue
<template>
  <dd-navbar title="会员中心" back-text="返回" @back="onBack">
    <template #right>
      <text style="color:var(--dd-primary-400,#F5A623)">编辑</text>
    </template>
  </dd-navbar>
</template>

<script setup>
function onBack() { uni.navigateBack() }
</script>
```

</DemoBlock>
:::

### 下方扩展 + 透明模式

`below` 插槽在内容行下方追加搜索/操作区；`transparent` 用于沉浸式页面（关闭毛玻璃与底部线）。

:::demo
<DemoBlock>

```vue
<template>
  <dd-navbar title="发现" transparent :border="false">
    <template #below>
      <view style="padding:16rpx">
        <dd-input type="search" placeholder="搜索歌曲、歌手" />
      </view>
    </template>
  </dd-navbar>
</template>
```

</DemoBlock>
:::

### 大标题 / 磨砂压缩（mode）

`mode="large-title"` 大标题随页面滚动压缩并淡出，居中标题随之淡入；`mode="frosted"` 上滑时导航栏由透明渐显毛玻璃并轻微压缩内容行。折叠进度由页面把 `onPageScroll` 的 `scrollTop` 传入驱动（下方用滑杆模拟）。

:::demo
<DemoBlock>

```vue
<template>
  <view style="position:relative;height:180rpx;overflow:hidden;background:linear-gradient(135deg,#3a2f18,#1e2a44)">
    <dd-navbar
      :fixed="false"
      :safe-area-inset-top="false"
      mode="large-title"
      :scroll-top="scrollTop"
      title="大标题导航"
      :show-back="false"
    />
  </view>
  <slider :value="scrollTop" :min="0" :max="60" @changing="onScroll" />
</template>

<script setup>
import { ref } from 'vue'
const scrollTop = ref(0)
function onScroll(e) { scrollTop.value = e.detail.value }
</script>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| title | 标题（可被默认插槽覆盖） | `string` | `''` |
| fixed | 是否固定顶部 | `boolean` | `true` |
| placeholder | fixed 后是否输出等高占位块 | `boolean` | `true` |
| border | 底部分割线 | `boolean` | `true` |
| transparent | 透明导航栏（沉浸式） | `boolean` | `false` |
| mode | 导航栏样式模式：`ios` 居中标题 / `large-title` 大标题滚动压缩 / `frosted` 磨砂压缩 | `'ios' \| 'large-title' \| 'frosted'` | `'ios'` |
| scrollTop | 页面滚动距离（px），由页面 `onPageScroll` 传入驱动折叠进度 | `number` | `0` |
| collapseDistance | 折叠完成所需滚动距离（px） | `number` | `60` |
| safeAreaInsetTop | 是否自动加状态栏高度 | `boolean` | `true` |
| showBack | 是否显示返回 | `boolean` | `true` |
| backText | 返回文字 | `string` | `''` |
| leftDisabled | 禁用左侧点击 | `boolean` | `false` |
| rightDisabled | 禁用右侧点击 | `boolean` | `false` |
| zIndex | 层级（默认取 `zIndexConfig.sticky`） | `number` | `100` |
| fallbackPath | 返回栈为空时重定向地址 | `string` | `''` |
| customClass / customStyle | 根节点自定义类/样式 | `string` | `''` |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| back | 点击返回且返回栈可回退/兜底时触发 | 无 |
| click-left | 点击左侧区域时触发 | `ev: Event` |
| click-right | 点击右侧区域时触发 | `ev: Event` |

### Slots

| 名称 | 说明 |
|------|------|
| default | 标题区内容（覆盖 title） |
| left | 左侧区域（覆盖默认返回） |
| right | 右侧区域（自动留出胶囊避让宽度） |
| capsule | 自定义胶囊（贴右显示，非微信端无原生胶囊时用） |
| below | 内容行下方扩展区域 |
| large | 大标题区内容（`large-title` 模式，覆盖默认 `title` 大标题） |

## 设计规范

::: tip 最佳实践
- 页面 `pages.json` 设为 `navigationStyle: "custom"`，并让 DdNavbar 作为页面第一个元素。
- 需要内容滚动到栏下时用 `fixed`（默认带占位块）。
- 右侧内容放 `right` 插槽即可，无需自己算胶囊宽度。
- 沉浸式页面用 `transparent` + 页面自绘底色。
:::

::: warning 注意事项
- 不要再嵌套原生 `navigation-bar` 或重复设置状态栏占位（`safeAreaInsetTop` 默认已加）。
- `zIndex` 应低于浮层档（overlay/popup 为 2000 档），默认 sticky 档已保证。
- 非微信端无原生胶囊，`capsule` 插槽会贴右显示，避让宽度为 0。
:::
