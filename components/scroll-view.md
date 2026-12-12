# 滚动容器 DdScrollView

> 把「导航栏之下的一块滚动区」封装好：高度按 CSS 变量 `--dd-scroll-h` 注入，`offsetTop="navbar"` 时自动取导航整高，省去手写 `calc(100vh - navbar)`。非刷新模式直接透传原生 `<scroll-view>`，刷新模式复用 `dd-pull-refresh`。吃 `scrollY/scrollX/offsetTop/lowerThreshold/refresh`。

::: tip 与原生 scroll-view / dd-pull-refresh 的关系
DdScrollView 不是新的滚动实现：普通滚动就是原生 `<scroll-view>` 加了一层高度计算；下拉刷新则直接复用 `dd-pull-refresh`（touch 实现，跨端可靠）。所以它的滚动事件、`scrollTo` 语义与原生一致，只是免去手动算高度。
:::

## 介绍

原生 `<scroll-view>` 需要明确高度才能滚动，实际项目里这个高度往往是 `100vh` 减去导航栏、状态栏，手写容易算错。DdScrollView 用 `offsetTop` 参数统一收口：传 `'navbar'`（默认）走 `libs/host` 的 `getNavBarHeight()` 自动取导航整高，传数字则按 rpx 计。高度以 `calc(100vh - N px)` 写进 `--dd-scroll-h`，并在根节点 `height: var(--dd-scroll-h)`；嵌在 flex 父级（如 dd-page）时用 `customStyle="height:100%"` 覆盖即可填满。

## 代码演示

### 基础滚动

`scrollY` 默认开启；`offsetTop` 默认取导航整高，可传数字（rpx）自定义让位。

:::demo
<DemoBlock>

```vue
<template>
  <dd-scroll-view :offset-top="0" customStyle="height:320px">
    <view v-for="i in 40" :key="i" class="row">列表项 {{ i }}</view>
  </dd-scroll-view>
</template>
```

</DemoBlock>
:::

### 触底加载

滚动到底部触发 `scrolltolower`，配合 `lowerThreshold` 提前的量（rpx）。

:::demo
<DemoBlock>

```vue
<template>
  <dd-scroll-view :offset-top="0" :lower-threshold="80" customStyle="height:320px" @scrolltolower="onLower">
    <view v-for="i in items" :key="i" class="row">第 {{ i }} 条</view>
  </dd-scroll-view>
</template>

<script setup>
import { ref } from 'vue'
const items = ref(20)
function onLower() {
  items.value += 10
}
</script>
```

</DemoBlock>
:::

### 下拉刷新

`refresh` 开启下拉刷新（复用 dd-pull-refresh）；拉下即 emit `update:refreshing=true`，使用方数据回来后置 `refreshing=false` 收起。

:::demo
<DemoBlock>

```vue
<template>
  <dd-scroll-view
    :offset-top="0"
    refresh
    v-model:refreshing="refreshing"
    customStyle="height:320px"
    @refreshed="onRefreshed"
  >
    <view v-for="i in 20" :key="i" class="row">内容 {{ i }}</view>
  </dd-scroll-view>
</template>

<script setup>
import { ref } from 'vue'
const refreshing = ref(false)
function onRefreshed() {
  setTimeout(() => { refreshing.value = false }, 1200)
}
</script>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| scrollY | 纵向滚动 | `boolean` | `true` |
| scrollX | 横向滚动 | `boolean` | `false` |
| offsetTop | 顶部让位：数字(rpx) 或 `'navbar'`（自动取导航整高） | `number \| 'navbar'` | `'navbar'` |
| lowerThreshold | 触底阈值（rpx） | `number` | `50` |
| refresh | 启用下拉刷新（复用 dd-pull-refresh，纵向） | `boolean` | `false` |
| refreshing | 刷新中（受控，配 refresh，负责收起刷新态） | `boolean` | `false` |
| enhanced | 开启原生增强特性 | `boolean` | `false` |
| showScrollbar | 显示滚动条 | `boolean` | `true` |
| scrollWithAnimation | 滚动动画（配合 scrollTo 回顶） | `boolean` | `false` |
| customClass / customStyle | 根节点自定义类/样式 | `string` | `''` |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| scroll | 滚动中 | `ev: Event` |
| scrolltolower | 滚动到底部 | 无 |
| scrolltoupper | 滚动到顶部 | 无 |
| refreshed | 下拉刷新触发（refresh 模式） | 无 |
| update:refreshing | 刷新态变化（v-model:refreshing） | `val: boolean` |

### Methods

| 方法名 | 说明 | 参数 |
|--------|------|------|
| scrollTo | 滚动到指定位置 | `top: number`（px） |

## 设计规范

::: tip 最佳实践
- 页面里整块内容滚动用 `<dd-scroll-view>`，不要再手写 `calc(100vh - navbar)`，交给 `offsetTop`。
- 放在 flex 布局（如 dd-page 内容区）内用 `customStyle="height:100%"` 让它填满父级。
- 触底加载用 `scrolltolower` + `lowerThreshold` 提前量，避免用户真的滑到底才加载。
- 回顶按钮（dd-backtop）通过 ref 调 `scrollTo(0)`。
:::

::: warning 注意事项
- 组件根节点默认高度为 `calc(100vh - offsetTop)`，父级需是确定高度；否则滚动区高度不受控。
- `refresh` 模式仅支持纵向下拉刷新；且需绑定 `v-model:refreshing` 在数据回来后置 `false`，否则会停在下拉 loading。
- 与原生 `<scroll-view>` 一样，内部不要再嵌套同方向滚动区，会造成滚动冲突。
:::
