# 安全区 DdSafeArea

> 独立的安全区占位组件，兜住刘海屏顶部状态栏与全面屏底部 Home 条。`bottom` 走 CSS `env(safe-area-inset-bottom)`，`top` 走 JS 读取 `safeAreaInsets` 兜底小程序端 env 恒 0 的问题。

## 介绍

DdSafeArea 只负责「占位」，不绘制任何可见 UI（背景可覆盖）。相比给每个容器手写 `padding-bottom: env(safe-area-inset-*)`，独立组件让「插在哪、占多高」更直观，也便于底部固定栏、自定义导航栏统一处理安全区。

- `bottom`：吃 `env(safe-area-inset-bottom)`，适配全面屏 Home 指示条。
- `top`：小程序 `env(safe-area-inset-top)` 常为 0，故用 `getWindowInfo()` 的 `safeAreaInsets.top`（回退 `statusBarHeight`）注入精确 `height`。
- `both`：一次给上下（顶部同上、底部吃 env），用于全屏自绘页面骨架。

## 代码演示

### 底部安全区

常用于页面底部、tabbar 之上，避免内容被 Home 条遮挡。

:::demo
<DemoBlock>

```vue
<template>
  <view class="box">
    <text class="box__label">页面内容</text>
    <dd-safe-area position="bottom" background="#171717" />
  </view>
</template>

<style scoped>
.box { background: #0A0A0A; }
.box__label { color: #F5F5F5; padding: 32rpx; }
</style>
```

</DemoBlock>
:::

### 顶部安全区

自定义导航栏场景，在导航栏上方留出状态栏高度。

:::demo
<DemoBlock>

```vue
<template>
  <view class="nav-wrap">
    <dd-safe-area position="top" background="#171717" />
    <view class="nav-bar">
      <text class="nav-bar__title">自定义导航栏</text>
    </view>
  </view>
</template>

<style scoped>
.nav-wrap { background: #171717; }
.nav-bar { height: 88rpx; display: flex; align-items: center; padding: 0 32rpx; }
.nav-bar__title { color: #F5F5F5; font-size: 32rpx; font-weight: 600; }
</style>
```

</DemoBlock>
:::

### 上下安全区

全屏自绘页面骨架，一次占住顶部与底部。

:::demo
<DemoBlock>

```vue
<template>
  <view class="full">
    <dd-safe-area position="both" background="#171717" />
    <view class="full__body">全屏内容区</view>
  </view>
</template>

<style scoped>
.full { background: #0A0A0A; }
.full__body { padding: 32rpx; color: #F5F5F5; }
</style>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| position | 占位方向：`top` 顶部（状态栏/刘海）/ `bottom` 底部（Home 条）/ `both` 上下一次给 | `'top' \| 'bottom' \| 'both'` | `'bottom'` |
| background | 可选背景色（如与自定义导航栏同色） | `string` | `''` |

### Events

无。

### Slots

无。

## 设计规范

::: tip 最佳实践
- 底部固定栏（提交栏 / tabbar / 播放条）在其最外层追加 `<dd-safe-area position="bottom" />` 即可，无需改组件内部。
- `top` 场景多与自定义导航栏配合：安全区在导航栏之上，导航栏内容在安全区之下。
- 非全面屏设备 `env` 为 0，组件自动占 0 高，不产生额外空隙。
:::

::: warning 注意事项
- `top` 的高度依赖运行时 `getWindowInfo()`，故 H5 端若模拟器不给 `safeAreaInsets`，会回退 `statusBarHeight` 或 0。
- `bottom` 依赖 CSS 环境变量，仅 H5 / App / 支持 `env` 的小程序生效；极旧基础库不识别时退化为 0（可接受）。
:::
