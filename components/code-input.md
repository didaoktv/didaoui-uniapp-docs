# 分格验证码 DdCodeInput

> 分格验证码 / 密码输入，透明真实输入覆盖在格子上、点任意格唤起键盘；支持长度配置、密码圆点、禁用与填满回调。

## 介绍

DdCodeInput 用于验证码、支付密码等固定长度数字输入场景。渲染 `length` 个格子，内部用透明的原生 `input` 承接输入（点击任意格即可聚焦），组件自动过滤非数字并截断到 `length`。填满时触发 `finish` 事件，配合 dd-code-button 可完成「发送验证码 + 输入校验」的完整流程。

## 代码演示

### 基础用法

`v-model` 绑定输入值，填满时触发 `@finish`。

:::demo
<DemoBlock>

```vue
<template>
  <view>
    <dd-code-input v-model="code" :length="6" @finish="onFinish" />
    <text style="margin-left: 16rpx">值：{{ code }}</text>
  </view>
</template>

<script setup>
import { ref } from 'vue'
const code = ref('')
function onFinish(val) {
  console.log('填满', val)
}
</script>
```

</DemoBlock>
:::

### 密码模式

设置 `mask` 以圆点展示输入内容。

:::demo
<DemoBlock>

```vue
<template>
  <dd-code-input v-model="pwd" :length="4" mask />
</template>

<script setup>
import { ref } from 'vue'
const pwd = ref('')
</script>
```

</DemoBlock>
:::

### 自动聚焦与禁用

`focus` 初始聚焦；`disabled` 禁用输入。

:::demo
<DemoBlock>

```vue
<template>
  <view>
    <dd-code-input v-model="a" :length="6" focus />
    <dd-code-input v-model="b" :length="6" disabled style="margin-top: 24rpx" />
  </view>
</template>

<script setup>
import { ref } from 'vue'
const a = ref('')
const b = ref('1234')
</script>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| modelValue | 输入值（`v-model`） | `string` | `''` |
| length | 格子数量 | `number` | `6` |
| focus | 是否自动聚焦 | `boolean` | `false` |
| disabled | 是否禁用 | `boolean` | `false` |
| mask | 密码模式（圆点） | `boolean` | `false` |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| update:modelValue | 输入变化 | `string` |
| change | 输入变化（同 update:modelValue） | `string` |
| finish | 输入长度达到 `length` | `string` |
| focus | 聚焦 | 无 |
| blur | 失焦 | 无 |

### 方法

通过 `ref` 调用：`focus()` 聚焦、`clear()` 清空。

## 设计规范

::: tip 最佳实践
- 验证码一般 4~6 位，支付密码 6 位；`length` 与业务一致。
- 填满后自动校验用 `@finish`，失败时 `clear()` 后重新聚焦体验更好。
:::

::: warning 注意事项
- 组件仅接受数字，非数字字符会被过滤。
- 不要用 SVG 锁图标替代格子，保持分格点击区域足够大。
:::
