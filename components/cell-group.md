# 单元格分组 DdCellGroup

> 单元格分组容器：title 分组标题、inset 圆角卡片内嵌、border 首尾发丝线开关，同时兼容 DdCell 与 DdListCell 子项，支持 title / default 插槽。

## 介绍

DdCellGroup 用于把多个单元格组织成语义分组，子项同时兼容 **DdCell** 与 **DdListCell**（自动移除末行发丝线）。默认通栏 + 首尾外框发丝线；`inset` 切换为圆角卡片内嵌；`border=false` 去掉外框；标题与内容均支持插槽自定义。

## 代码演示

### 基础分组与内嵌

:::demo
<DemoBlock>

```vue
<template>
  <dd-cell-group title="预订信息">
    <dd-cell title="包厢类型" value="VIP大包" />
    <dd-cell title="到场时间" value="今晚 20:00" />
  </dd-cell-group>
  <dd-cell-group title="账户安全" inset>
    <dd-cell title="手机号" value="138****8888" />
    <dd-cell title="登录密码" value="已设置" is-link />
  </dd-cell-group>
</template>
```

</DemoBlock>
:::

### 标题尺寸

`size` 只调分组标题的排版（竖直 padding + 字号），不级联到子 cell —— 子项自己的 `size` 才是唯一真源。

:::demo
<DemoBlock>

```vue
<template>
  <view style="display:flex;flex-direction:column;gap:16rpx">
    <dd-cell-group title="sm 紧凑标题" size="sm">
      <dd-cell title="标题" value="值" />
    </dd-cell-group>
    <dd-cell-group title="md 默认标题">
      <dd-cell title="标题" value="值" />
    </dd-cell-group>
    <dd-cell-group title="lg 宽松标题" size="lg">
      <dd-cell title="标题" value="值" />
    </dd-cell-group>
  </view>
</template>
```

</DemoBlock>
:::

### 包裹 DdListCell

DdListCell 作为子项同样生效：末行发丝线自动去除，`inset` 圆角正常裁切。适合订单详情等密集键值行分组。

:::demo
<DemoBlock>

```vue
<template>
  <dd-cell-group title="订单信息" inset>
    <dd-list-cell size="xs" title="状态" value="进行中" />
    <dd-list-cell size="xs" title="订单号" value="KT20260303001" />
    <dd-list-cell size="xs" title="房间" value="VIP大包" />
    <dd-list-cell size="xs" title="商品金额" value="¥128.00" />
  </dd-cell-group>
</template>
```

</DemoBlock>
:::

### title 插槽

:::demo
<DemoBlock>

```vue
<template>
  <dd-cell-group inset>
    <template #title>
      <text style="color: #F5A623">自定义分组标题</text>
    </template>
    <dd-cell title="标题" value="值" />
  </dd-cell-group>
</template>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| title | 分组标题 | `string` | `''` |
| size | 标题尺寸档（只影响标题排版，不向子 cell 传递） | `'xs' \| 'sm' \| 'md' \| 'lg'` | `'md'` |
| inset | 是否圆角卡片内嵌 | `boolean` | `false` |
| border | 是否显示首尾外框发丝线 | `boolean` | `true` |
| customClass | 根节点自定义类名 | `string` | `''` |
| customStyle | 根节点自定义样式 | `Record<string, string \| number> \| string` | `''` |

### Slots

| 名称 | 说明 |
|------|------|
| title | 自定义分组标题（优先于 title prop） |
| default | 分组内容（DdCell 或 DdListCell） |

## 设计规范

::: tip 最佳实践
- 信息密集的表单/设置页用 inset 分组，视觉更聚焦。
- 一个页面的分组数控制在 2~5 组，标题用动词短语。
:::

::: warning 注意事项
- 分组的默认插槽内容应保持同质（均为 DdCell 或均为 DdListCell）。
- 不要在一个分组里混入非 Cell 组件，避免发丝线断裂。
:::
