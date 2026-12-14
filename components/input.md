# 输入框 DdInput

> 单一高度（44px）输入框基于 var(--neutral-800) 与 var(--radius-md)；5 种类型（text/password/search/number/digit）；聚焦加金色边框 + 发光，错误加红色边框 + 红色发光；clearable 与 showPassword 组合后缀；search 在小程序降级为 text。

## 介绍

DdInput 是统一的文本输入控件，支持 text、password、search、number、digit 五种类型（digit 为带小数点的数字键盘，适合金额/时长等输入）。聚焦时金色边框 + 发光形成品牌识别，错误状态以红色边框 + 红色发光提示校验失败。`clearable` 提供一键清空，`showPassword` 在密码框中提供可见性切换。password 类型使用 uni 原生 password 布尔属性以兼容多端，search 类型在小程序端降级为 text。`type="search"` 时自动前置搜索图标、自动显示清空按钮并在确认键抛 `search`，配合 `round` 即为搜索栏（吸收原 `dd-search-bar`）。

## 代码演示

### 基础用法

:::demo
<DemoBlock>

```vue
<template>
  <dd-input v-model="text" placeholder="请输入昵称" />
</template>

<script setup>
import { ref } from 'vue'
const text = ref('')
</script>
```

</DemoBlock>
:::

### 数字输入

`type="number"` 为纯数字键盘；`type="digit"` 为带小数点的数字键盘，适合金额、时长等输入。

:::demo
<DemoBlock>

```vue
<template>
  <view>
    <dd-input v-model="amount" type="digit" placeholder="请输入金额" />
    <dd-input v-model="count" type="number" placeholder="请输入数量" />
  </view>
</template>

<script setup>
import { ref } from 'vue'
const amount = ref('')
const count = ref('')
</script>
```

</DemoBlock>
:::

### 密码框与可清空

`type="password"` 搭配 `showPassword` 显示切换图标；`clearable` 显示清空按钮。

:::demo
<DemoBlock>

```vue
<template>
  <dd-input
    v-model="pwd"
    type="password"
    show-password
    clearable
    placeholder="请输入密码"
  />
</template>

<script setup>
import { ref } from 'vue'
const pwd = ref('')
</script>
```

</DemoBlock>
:::

### 错误状态

`error` 置为 true 时显示红色边框与发光。

:::demo
<DemoBlock>

```vue
<template>
  <dd-input v-model="phone" error placeholder="手机号格式错误" />
</template>

<script setup>
import { ref } from 'vue'
const phone = ref('138')
</script>
```

</DemoBlock>
:::

### 搜索栏预设（原 DdSearchBar）

`type="search"` 时自动前置搜索图标、自动显示清空按钮，点击键盘搜索键抛 `search`；搭配 `round` 得到胶囊搜索框，`autofocus` 进入即聚焦。取消按钮等外围元素由消费方在输入框外自行组合（如并排放置 `dd-button`）。

:::demo
<DemoBlock>

```vue
<template>
  <view>
    <dd-input
      v-model="keyword"
      type="search"
      round
      placeholder="搜歌名 / 歌手"
      @search="onSearch"
    />
    <dd-input
      v-model="keyword2"
      type="search"
      round
      autofocus
      placeholder="进入即聚焦"
    />
  </view>
</template>

<script setup>
import { ref } from 'vue'
const keyword = ref('')
const keyword2 = ref('')
function onSearch(val) {
  console.log('搜索', val)
}
</script>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| modelValue (v-model) | 输入值 | `string \| number` | `''` |
| type | 输入类型 | `'text' \| 'password' \| 'search' \| 'number' \| 'digit'` | `'text'` |
| placeholder | 占位提示文字 | `string` | `''` |
| disabled | 是否禁用 | `boolean` | `false` |
| clearable | 是否显示清空按钮 | `boolean` | `false` |
| showPassword | 是否显示密码可见性切换（仅 type=password 有效） | `boolean` | `false` |
| error | 是否错误状态 | `boolean` | `false` |
| maxlength | 最大输入长度，-1 为不限制 | `number` | `-1` |
| round | 胶囊圆角（搜索框常用） | `boolean` | `false` |
| autofocus | 进入即自动聚焦 | `boolean` | `false` |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| update:modelValue | 值变化时触发 | `val: string` |
| focus | 聚焦时触发 | `event: Event` |
| blur | 失焦时触发 | `event: Event` |
| clear | 点击清空按钮时触发 | — |
| confirm | 点击键盘确认键时触发 | `val: string` |
| search | type=search 时点击确认键触发 | `val: string` |

### Slots

| 名称 | 说明 |
|------|------|
| prefix | 输入框前缀内容 |
| suffix | 输入框后缀内容（位于清空/切换按钮之后） |

## 设计规范

::: tip 最佳实践
- 使用金色聚焦环（var(--didao-primary-500) + 发光）保持品牌一致。
- 可编辑/可搜索字段使用 clearable。
- 校验失败用红色边框 + 发光显示错误状态。
- 各状态保持 44px 高度统一。
:::

::: warning 注意事项
- 不要用 placeholder 替代标签。
- 不要在不同状态间改变输入框高度。
- 不要假设 type=search 在小程序端可用——它降级为 text。
:::
