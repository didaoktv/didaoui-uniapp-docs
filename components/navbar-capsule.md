# 导航胶囊 DdNavbarCapsule

> 玻璃拟态胶囊容器，内含「返回 / 更多」按钮（返回箭头与「更多」均用 dd-icon 字体图标，无 SVG）。可内嵌进 `dd-navbar` 的 `capsule` 插槽，也可 `fixed` 固定到右上角自动避让状态栏与原生胶囊。

## 介绍

DdNavbarCapsule 是导航栏内的胶囊按钮组，对齐主流库 `NavbarCapsule` 语义。`variant` 控制双按钮 / 仅返回 / 仅更多；`fixed` 为 `true` 时读取 `libs/host` 计算 `top`（与原生胶囊垂直居中）与 `right`（原生胶囊间隙），在无原生导航栏的页面自绘一枚悬浮胶囊。视觉走 `$dd-glass` 玻璃拟态 + 发丝边框。

## 代码演示

### 基础用法

:::demo
<DemoBlock>

```vue
<template>
  <dd-navbar title="歌单" :show-back="false">
    <template #capsule>
      <dd-navbar-capsule @back="onBack" @menu="onMenu" />
    </template>
  </dd-navbar>
</template>

<script setup>
function onBack() { uni.navigateBack() }
function onMenu() { uni.showToast({ title: '更多', icon: 'none' }) }
</script>
```

</DemoBlock>
:::

### 悬浮胶囊（无原生导航栏）

`fixed` 让其固定右上角，自动对齐状态栏。

:::demo
<DemoBlock>

```vue
<template>
  <view>
    <dd-navbar-capsule fixed variant="back-only" @back="onBack" />
  </view>
</template>

<script setup>
function onBack() { uni.navigateBack() }
</script>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| variant | 变体：双按钮 / 仅返回 / 仅更多 | `'default' \| 'back-only' \| 'close-only'` | `'default'` |
| showBack | 显示返回 | `boolean` | `true` |
| showMenu | 显示更多 | `boolean` | `true` |
| fixed | 固定到右上角（自动避让状态栏/原生胶囊） | `boolean` | `false` |
| background | 背景色（不传走玻璃拟态） | `string` | `''` |
| customClass / customStyle | 根节点自定义类/样式 | `string` | `''` |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| back | 点击返回 | 无 |
| menu | 点击更多 | 无 |

## 设计规范

::: tip 最佳实践
- 内嵌进 `dd-navbar` 时放在 `capsule` 插槽，DdNavbar 会自动为其右侧留白。
- 无原生导航栏的沉浸页面用 `fixed` 自绘悬浮胶囊。
:::

::: warning 注意事项
- `back` 触发后默认执行 `uni.navigateBack()`；页面需自定义回退时监听 `back` 自行处理。
- `fixed` 的右侧间隙依赖 `libs/host` 经验值，非微信端不精确（ponytail 降级项）。
:::
