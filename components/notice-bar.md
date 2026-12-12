# 通告栏 DdNoticeBar

> 一条横向循环滚动的通告条，用于展示公告、活动提示、系统通知。文本超宽时自动走马灯滚动，支持左侧图标与关闭按钮。

## 介绍

DdNoticeBar 只负责「一条通告」的展示与滚动，不承担数据请求与多行堆叠。`scrollable` 控制是否走马灯：开启时两份文本同宽、`translateX(-50%)` 无缝循环；关闭则静态展示，超宽被裁切。默认「琥珀警示」配色（`$dd-warning` 系），契合暗色主题下的高亮提示语气。

## 代码演示

### 基础用法

文本超一屏自动横向滚动，`speed` 控制滚动一圈的耗时（秒）。

:::demo
<DemoBlock>

```vue
<template>
  <dd-notice-bar text="本店 22:00 后包房 8 折，会员叠加满减券，欢迎咨询前台。" />
</template>
```

</DemoBlock>
:::

### 图标与关闭

`leftIcon` 传图标名（对应 `icon-svg/` 文件名），`closable` 显示右侧关闭按钮并触发 `close`。

:::demo
<DemoBlock>

```vue
<template>
  <dd-notice-bar
    text="系统将于今日凌晨 02:00 进行维护，期间暂停点歌服务。"
    left-icon="bullhorn-o"
    closable
    @close="onClose"
  />
</template>

<script setup>
function onClose() {
  uni.showToast({ title: '已关闭', icon: 'none' })
}
</script>
```

</DemoBlock>
:::

### 自定义配色

`background` / `color` 覆盖默认警示配色，用于信息、成功等其它语义。

:::demo
<DemoBlock>

```vue
<template>
  <dd-notice-bar
    text="恭喜您获得一张 50 元无门槛代金券，已存入卡包。"
    left-icon="gift-o"
    background="rgba(76, 175, 80, 0.14)"
    color="#4CAF50"
  />
</template>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| text | 通告文本 | `string` | `''` |
| scrollable | 是否走马灯滚动（关闭则静态展示，超宽裁切） | `boolean` | `true` |
| leftIcon | 左侧图标名（对应 icon-svg 文件名） | `string` | `''` |
| closable | 是否可关闭 | `boolean` | `false` |
| speed | 滚动一圈耗时（秒） | `number` | `8` |
| background | 覆盖背景色 | `string` | 琥珀警示底（`rgba($dd-warning, .14)`） |
| color | 覆盖文字色 | `string` | `$dd-warning-400`（#FDD835） |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| click | 点击通告栏 | `event` |
| close | 点击关闭按钮（关闭后组件隐藏） | 无 |

### Slots

| 名称 | 说明 |
|------|------|
| left | 自定义左侧图标区（覆盖 leftIcon） |

## 设计规范

::: tip 最佳实践
- 通告文案宜短，超过两屏建议拆成多条轮播，而不是把一条塞很长。
- 滚动速度固定为「一圈 N 秒」，文本极长时可把 `speed` 调大，否则会显得过快。
- 关闭后组件自身置为隐藏状态，需要「重新显示」由父级用 `v-if` 控制重新挂载。
:::

::: warning 注意事项
- 走马灯时长固定，不随文本长度自适应（`ponytail:` 明确简化，升级路径为按文本宽度动态算时长）。
- 非小程序端与小程序端一致，纯 CSS 动画实现，无 `#ifdef` 分支。
:::
