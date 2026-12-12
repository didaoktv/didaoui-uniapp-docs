# 状态栏占位 DdStatusBar

> 仅占位「状态栏 / 刘海」高度，透明或可指定底色。高度走 JS `getStatusBarHeight()`（H5 为 0），规避小程序 `env(safe-area-inset-top)` 返回 0 的问题。

## 介绍

DdStatusBar 是最小的宿主适配积木：输出一个高度等于系统状态栏的透明（或指定背景色）块。当你自绘导航栏、又不想引入整套 DdNavbar 时，用它单独占住状态栏位置。与 `dd-navbar` 内部的状态栏占位、`dd-safe-area position="top"` 语义一致，均以 JS 读值为准。

## 代码演示

### 基础用法

:::demo
<DemoBlock>

```vue
<template>
  <view>
    <dd-status-bar background="#f5f6f7" />
    <view style="padding:24rpx">内容从状态栏下方开始</view>
  </view>
</template>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| background | 背景色（不传透明） | `string` | `''` |
| customClass / customStyle | 根节点自定义类/样式 | `string` | `''` |

## 设计规范

::: tip 与 DdSafeArea 的区别
- 只占「状态栏」一行 → 用 DdStatusBar。
- 需要兼容底部 Home 条、或一次给上下 → 用 `dd-safe-area`（`position="both"`）。
:::

::: warning 注意事项
- H5 浏览器无状态栏，组件高度为 0（不影响布局）。
- 不要在 DdNavbar 之上重复叠加，DdNavbar 已内置状态栏占位。
:::
