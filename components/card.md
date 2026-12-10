# 卡片 DdCard

> 通用容器卡片，支持 vertical/horizontal/compact 三种变体与 header+body+footer 插槽；选中态使用 2px 主色描边 + 可配发光（activeGlow 七色），full 通栏铺满、disabled 禁交互，支持头部/主体/底部区域点击事件。

## 介绍

DdCard 是通用的内容承载容器，覆盖列表项、特色内容、可选项等多种场景。通过 `variant` 切换纵向/横向/紧凑布局，配合 `header`、`body`、`footer`、`extra` 四个插槽实现结构化内容编排。`active` 态叠加主色描边与发光，发光颜色由 `activeGlow` 选择（gold/blue/success/warning/error/info/vip）；`hover`/`hoverable` 提供上浮与按压反馈；`full` 通栏铺满、`disabled` 禁用全部点击交互。除整体 `click` 外，还提供 `head-click`/`body-click`/`foot-click` 分区点击事件并透传 `index`，便于列表场景定位。

## 代码演示

### 基础用法

纵向卡片配合 header / body / footer 插槽展示结构化内容。

:::demo
<DemoBlock>

```vue
<template>
  <dd-card>
    <template #header>限时优惠</template>
    <view>黄金时段 19:00-22:00 大包立减 100 元</view>
    <template #footer>
      <dd-button type="primary" size="sm">立即预订</dd-button>
    </template>
  </dd-card>
</template>
```

</DemoBlock>
:::

### 横向卡片

`variant="horizontal"` 适合歌曲/房台列表，内容横向排布。

:::demo
<DemoBlock>

```vue
<template>
  <dd-card variant="horizontal">
    <template #header>
      <dd-image src="/static/room.png" width="160rpx" height="160rpx" radius="8rpx" />
    </template>
    <view>
      <view style="font-weight:600">豪华大包 A08</view>
      <view style="color:#999;font-size:24rpx">容纳 8-12 人</view>
    </view>
    <template #footer>
      <dd-tag variant="primary">热门</dd-tag>
    </template>
  </dd-card>
</template>
```

</DemoBlock>
:::

### 选中态

`active` 叠加主色描边与发光，`activeGlow` 选择发光色（gold/blue/success/warning/error/info/vip）。

:::demo
<DemoBlock>

```vue
<template>
  <view style="display:flex;gap:16rpx;flex-wrap:wrap">
    <dd-card variant="compact">未选中</dd-card>
    <dd-card variant="compact" active>默认金色</dd-card>
    <dd-card variant="compact" active active-glow="success">成功绿</dd-card>
    <dd-card variant="compact" active active-glow="vip">会员紫</dd-card>
  </view>
</template>
```

</DemoBlock>
:::

### 通栏与禁用

`full` 去除卡片外边距与圆角铺满整行；`disabled` 降低透明度并禁用所有点击交互。

:::demo
<DemoBlock>

```vue
<template>
  <view style="display:flex;flex-direction:column;gap:16rpx">
    <dd-card full variant="compact">full 通栏卡片</dd-card>
    <dd-card variant="compact" disabled>disabled 禁用卡片</dd-card>
  </view>
</template>
```

</DemoBlock>
:::

### 分区点击

头部/主体/底部各自可点，事件回传 `{ index, event }`，列表场景直接用 `index` 定位。

:::demo
<DemoBlock>

```vue
<template>
  <dd-card :index="0" @head-click="onRegion" @body-click="onRegion" @foot-click="onRegion">
    <template #header>可点的头部</template>
    <view>可点的主体</view>
    <template #footer>可点的底部</template>
  </dd-card>
</template>

<script setup>
import { showToast } from '@didaoktv/didaoui-uniapp'

function onRegion({ index, event }) {
  showToast(`区域点击 index=${index}`)
}
</script>
```

</DemoBlock>
:::

### 内边距

`padding` 与 variant 正交，统一作用于 header / body / footer：档位 `none`（贴边）/ `sm`（8px）/ `md`（12px）/ `lg`（16px），也可直接给数字（按 px）；不传沿用 variant 默认档（上下 12px / 左右 16px，compact 上下 8px / 左右 12px）。

:::demo
<DemoBlock>

```vue
<template>
  <view style="display:flex;gap:16rpx;flex-wrap:wrap">
    <dd-card variant="compact" padding="none">none 贴边</dd-card>
    <dd-card variant="compact" padding="sm">sm 8px</dd-card>
    <dd-card variant="compact" padding="md">md 12px</dd-card>
    <dd-card variant="compact" padding="lg">lg 16px</dd-card>
    <dd-card variant="compact" :padding="8">数字 8px</dd-card>
  </view>
</template>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| variant | 布局变体 | `'vertical' \| 'horizontal' \| 'compact'` | `'vertical'` |
| padding | 内边距（与 variant 正交，统一作用于 header/body/footer）：档位 `none` 贴边 / `sm` 8px / `md` 12px / `lg` 16px；也可直接给数字（按 px，如 `padding="24"`）；不传=沿用 variant 默认档（上下 12px / 左右 16px，compact 上下 8px / 左右 12px） | `'' \| 'none' \| 'sm' \| 'md' \| 'lg' \| number` | `''` |
| border | 是否显示边框 | `boolean` | `true` |
| active | 是否选中态（主色描边 + 发光） | `boolean` | `false` |
| activeGlow | 选中态发光色（复用 dd-glow 色板，可被主题 CSS 变量覆盖） | `'gold' \| 'blue' \| 'success' \| 'warning' \| 'error' \| 'info' \| 'vip'` | `'gold'` |
| hover | 是否悬停上浮态 | `boolean` | `false` |
| hoverable | 是否启用按压反馈（hover-class） | `boolean` | `false` |
| full | 通栏铺满：去除外边距与圆角 | `boolean` | `false` |
| disabled | 禁用所有点击交互（透明度降低） | `boolean` | `false` |
| index | 列表索引，分区点击事件回传 | `number \| string` | — |
| customClass | 根节点自定义类名 | `string` | `''` |
| customStyle | 根节点自定义样式 | `Record<string, string \| number> \| string` | `''` |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| click | 点击卡片时触发 | `event: Event` |
| head-click | 点击头部区域时触发（不冒泡到整体 click） | `{ index, event }` |
| body-click | 点击主体区域时触发（不冒泡到整体 click） | `{ index, event }` |
| foot-click | 点击底部区域时触发（不冒泡到整体 click） | `{ index, event }` |

### Slots

| 名称 | 说明 |
|------|------|
| header | 头部内容（与 extra 同行） |
| extra | 头部右侧附加内容 |
| default | 主体内容 |
| footer | 底部内容 |

## 设计规范

::: tip 最佳实践
- 列表场景使用 horizontal 变体，特色内容使用 vertical 变体，密集可选网格使用 compact 变体。
- 选中态叠加 `active` 以主色描边 + 发光强调，发光色用 `activeGlow` 与语义对齐（如成功绿、会员紫）。
- 通过 header / footer / extra 插槽组织结构化内容；需要分区响应点击时用 `head-click`/`body-click`/`foot-click` 配合 `index`。
- 需要调整留白时用 `padding`（与 variant 正交）：整图/贴边内容用 `none`，其余按 `sm`/`md`/`lg`（8/12/16px）择一，也可直接给数字（px）；不传则沿用 variant 默认档。
- 通栏页面区块用 `full`，不可用的卡片用 `disabled` 而不是自行置灰。
:::

::: warning 注意事项
- 不要在卡片内嵌套卡片。
- 同一列表内不要混用不同 variant。
:::
