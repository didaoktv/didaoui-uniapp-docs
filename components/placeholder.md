# 占位块 DdPlaceholder

> 通用占位块：自定义高度（rpx）、或一键取「导航栏整高 / 状态栏高度」自动占位。用于自绘固定头/尾后撑开文档流，避免内容被遮挡。

## 介绍

DdPlaceholder 把各库 NavBar 内部的 `placeholder` 布尔抽象成独立积木。`type="navbar"` 时高度 = `getNavBarHeight()`（状态栏 + 内容行，含原生胶囊对齐），`type="status-bar"` 仅状态栏高度，`type="custom"` 用传入的 `height`（rpx）。

## 代码演示

### 导航栏等高占位

:::demo
<DemoBlock>

```vue
<template>
  <view>
    <view class="fixed-header">自绘固定头</view>
    <dd-placeholder type="navbar" />
    <view style="padding:24rpx">内容不被固定头遮挡</view>
  </view>
</template>
```

</DemoBlock>
:::

### 自定义高度

:::demo
<DemoBlock>

```vue
<template>
  <dd-placeholder :height="120" background="#f5f6f7" />
</template>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| type | 占位类型：自定义 / 导航栏整高 / 状态栏高度 | `'custom' \| 'navbar' \| 'status-bar'` | `'custom'` |
| height | type=custom 时高度（rpx） | `number` | `0` |
| background | 背景色（不传透明） | `string` | `''` |
| customClass / customStyle | 根节点自定义类/样式 | `string` | `''` |

## 设计规范

::: tip 选型
- 固定导航栏下方占位 → `type="navbar"`（比手写固定 px 更可靠）。
- 仅状态栏占位 → `type="status-bar"` 或直接用 `dd-status-bar`。
- 任意高度间距 → `type="custom"` + `height`。
:::

::: warning 注意事项
- `type="navbar"` 高度随端变化（含胶囊对齐），不要与手写固定高度混用。
:::
