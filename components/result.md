# 结果页 DdResult

> 语义状态（success / error / warning / info）驱动的结果反馈页：状态色图标 + 标题 + 描述 + 底部操作区，各区域插槽可覆盖。

## 介绍

DdResult 用于支付结果、提交反馈、操作成败等结果页场景。通过 `status` 切换四种语义状态，自动匹配状态色图标；`title` / `description` 提供文案，底部通过 `extra` 插槽放按钮等操作。图标、标题、描述、操作区均可通过插槽完全自定义，样式与结构对齐 dd-empty-state。

## 代码演示

### 基础用法

`status` 可选 `success` / `error` / `warning` / `info`。

:::demo
<DemoBlock>

```vue
<template>
  <dd-result status="success" title="支付成功" description="您的订单已支付完成，祝您唱得开心" />
</template>
```

</DemoBlock>
:::

### 四种状态

:::demo
<DemoBlock>

```vue
<template>
  <view>
    <dd-result status="success" title="操作成功" />
    <dd-result status="error" title="支付失败" description="余额不足，请更换支付方式" />
    <dd-result status="warning" title="待处理" description="该订单存在风险，请稍后再试" />
    <dd-result status="info" title="提示" description="这是一条普通提示信息" />
  </view>
</template>
```

</DemoBlock>
:::

### 底部操作

用 `extra` 插槽放置按钮区。

:::demo
<DemoBlock>

```vue
<template>
  <dd-result status="success" title="预订成功" description="包厢已为您锁定 30 分钟">
    <template #extra>
      <dd-button type="primary" block>查看订单</dd-button>
    </template>
  </dd-result>
</template>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| status | 结果状态 | `'success' \| 'error' \| 'warning' \| 'info'` | `'info'` |
| title | 标题 | `string` | `''` |
| description | 描述 | `string` | `''` |
| customClass | 根节点自定义类 | `string` | `''` |
| customStyle | 根节点自定义样式 | `Record<string, string>` | `{}` |

### Slots

| 名称 | 说明 |
|------|------|
| icon | 自定义状态图标 |
| title | 自定义标题 |
| description | 自定义描述 |
| extra | 底部操作区（按钮等） |

## 设计规范

::: tip 最佳实践
- 一屏只放一个结果页；主操作按钮用 `extra` 插槽放在底部。
- 描述文案控制在 2~3 行内，避免喧宾夺主。
:::

::: warning 注意事项
- 状态色由 `status` 统一驱动，不要手工覆盖图标颜色破坏语义。
- 需要列表空态请用 dd-empty-state，结果页聚焦「单次操作结果」。
:::
