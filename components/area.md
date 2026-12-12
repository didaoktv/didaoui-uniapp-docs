# 省市区选择 DdArea

> 基于 dd-cascader 封装的省市区三级联动预设，复用其逐级选择与回显逻辑；行政区划数据由使用方通过 `data` 传入，不内置全量字典（避免包体膨胀）。

## 介绍

DdArea 面向「省 / 市 / 区」三级联动选择场景，是 dd-cascader 的省市区预设封装：默认 `headerDirection="row"`、`optionsCols=2`、`autoClose=true`（选到区后自动确认关闭），并给出契合地区选择的默认键名（`label` / `value` / `children`）。数据树由使用方提供，可用 `valueKey` / `labelKey` / `childrenKey` 映射自定义字段。选中结果为省、市、区三级 value 数组，通过 `v-model` 双向绑定。

## 代码演示

### 基础用法

通过 `v-model:show` 控制弹出，`v-model` 绑定已选的三级值数组，`:data` 传入地区树。

:::demo
<DemoBlock>

```vue
<template>
  <view>
    <dd-button type="primary" @click="show = true">选择省市区</dd-button>
    <text style="margin-left: 16rpx">已选：{{ value.join(' / ') || '未选择' }}</text>
    <dd-area v-model:show="show" v-model="value" :data="areaData" />
  </view>
</template>

<script setup>
import { ref } from 'vue'

const show = ref(false)
const value = ref([])
const areaData = [
  {
    label: '广东省',
    value: '440000',
    children: [
      {
        label: '广州市',
        value: '440100',
        children: [
          { label: '天河区', value: '440106' },
          { label: '越秀区', value: '440104' }
        ]
      }
    ]
  },
  {
    label: '浙江省',
    value: '330000',
    children: [
      {
        label: '杭州市',
        value: '330100',
        children: [{ label: '西湖区', value: '330106' }]
      }
    ]
  }
]
</script>
```

</DemoBlock>
:::

### 监听确认

选到区后自动确认关闭，`@confirm` 回传完整三级值数组。

:::demo
<DemoBlock>

```vue
<template>
  <dd-area v-model:show="show" :data="areaData" @confirm="onConfirm" />
</template>

<script setup>
import { ref } from 'vue'
const show = ref(false)
const areaData = []
function onConfirm(values) {
  console.log('选中', values)
}
</script>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| show | 是否显示（配合 `v-model:show`） | `boolean` | `false` |
| modelValue | 已选省/市/区 value 数组（`v-model`） | `Array<string \| number>` | `[]` |
| data | 省市区数据树 | `AreaNode[]` | `[]` |
| valueKey | 选中值字段名 | `string` | `'value'` |
| labelKey | 展示文案字段名 | `string` | `'label'` |
| childrenKey | 子级字段名 | `string` | `'children'` |
| headerDirection | 已选项展示方向 | `'row' \| 'column'` | `'row'` |
| optionsCols | 选项区列数 | `number` | `2` |
| autoClose | 选到区（叶子）后自动确认关闭 | `boolean` | `true` |
| maskCloseAble | 点击遮罩可关闭 | `boolean` | `true` |
| closeable | 显示关闭按钮 | `boolean` | `true` |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| update:modelValue | 选中值变化 | `Array<string \| number>` |
| update:show | 显隐变化 | `boolean` |
| confirm | 确认选择 | `Array<string \| number>` |
| change | 逐级选择过程变化 | `Array<string \| number>` |
| cancel | 取消 | 无 |

### 类型

```ts
interface AreaNode {
  label?: string
  value?: string | number
  children?: AreaNode[]
  [key: string]: any
}
```

## 设计规范

::: tip 最佳实践
- 数据量较大时按需加载或裁剪 `data`，不要把全量行政区划一次性塞进包里。
- 需要「省|市|区同屏三滚轮」交互时，用 dd-picker 自行拼三列；DdArea 采用逐级点选，层级清晰、点击目标更大。
:::

::: warning 注意事项
- 必须提供至少三级的 `data` 树，否则无法选到区。
- 字段名不是 label/value/children 时，务必配置 `labelKey` / `valueKey` / `childrenKey`。
:::
