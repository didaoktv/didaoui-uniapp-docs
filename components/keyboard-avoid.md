# 键盘避让 DdKeyboardAvoid

> 键盘弹起时给自身底部补 padding，让内部吸底元素（输入框、发送条）上浮，而不是被软键盘盖住或整页乱跳。小程序/App 走 `uni.onKeyboardHeightChange`，H5 走 `visualViewport`。吃 `value/height/offset`。

::: tip 与 adjust-position 的关系
系统原生输入框默认 `adjust-position=true` 会自动把页面顶起，经常导致「双倍顶起」或页面整体位移。用了本容器、且内部是**原生 `input`** 时，建议设 `adjust-position=false`，由本容器统一负责底部留白。
:::

## 介绍

软键盘弹起会遮挡页面底部，常见做法是把吸底输入栏整体上移。DdKeyboardAvoid 在键盘高度变化时，给自己的 `padding-bottom` 补上键盘高度（+ 额外偏移），内部利用 flex/正常流自然上浮，不改变外层滚动位置。键盘高度来源：小程序/App 用 `uni.onKeyboardHeightChange`；H5 用 `window.visualViewport` 的 `innerHeight - visualViewport.height` 估算。也可以直接给 `height`（px）手动指定，用于受控演示或取不到键盘 API 的环境。

## 代码演示

### 基础用法

键盘弹起时容器底部补 padding，内部吸底条上浮。下方演示用按钮模拟键盘高度（H5 桌面无软键盘）。

:::demo
<DemoBlock>

```vue
<template>
  <view class="stage">
    <dd-keyboard-avoid :height="open ? 200 : 0" :offset="16">
      <view class="bar">
        <dd-input v-model="text" placeholder="发消息…" />
        <dd-button type="primary" size="sm">发送</dd-button>
      </view>
    </dd-keyboard-avoid>
    <view class="ctrl">
      <dd-button size="sm" @click="open = !open">{{ open ? '收起键盘' : '弹起键盘' }}</dd-button>
    </view>
  </view>
</template>

<script setup>
import { ref } from 'vue'
const open = ref(false)
const text = ref('')
</script>
```

</DemoBlock>
:::

### 受控输入态（v-model:value）

用 `v-model:value` 绑定输入焦点态；聚焦即视为键盘弹起。配合 `height` 指定高度可用于无键盘 API 的场景。

:::demo
<DemoBlock>

```vue
<template>
  <view class="stage">
    <dd-keyboard-avoid v-model:value="focused" :height="focused ? 220 : 0">
      <view class="bar">
        <dd-input v-model="text" placeholder="点我聚焦" @focus="focused = true" @blur="focused = false" />
      </view>
    </dd-keyboard-avoid>
  </view>
</template>

<script setup>
import { ref } from 'vue'
const focused = ref(false)
const text = ref('')
</script>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| value | 是否处于输入态（v-model:value；也可由内部监听键盘自动同步） | `boolean` | `false` |
| height | 手动指定键盘高度（px），`>0` 时优先于自动测量 | `number` | `0` |
| offset | 额外偏移（rpx），叠加在键盘高度之上 | `number` | `0` |
| customClass / customStyle | 根节点自定义类/样式 | `string` | `''` |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| update:value | 输入态变化（键盘弹起/收起时自动同步） | `val: boolean` |

## 设计规范

::: tip 最佳实践
- 把吸底输入栏整块包进 `<dd-keyboard-avoid>`；内部若用原生 `input`，设 `adjust-position="false"` 避免双倍顶起。
- 需要额外留白（如按钮与键盘之间间距）用 `offset`（rpx），不要手动改 padding。
- 无软键盘 API 的受控场景（如自定义键盘、H5 桌面）用 `height` 直接给 px 高度。
:::

::: warning 注意事项
- 容器只负责「底部留白」，不负责滚动定位；不要在内部再叠加一个 `adjust-position=true` 的输入框。
- H5 的键盘高度靠 `visualViewport` 估算，个别浏览器/输入法可能有误差，必要时用 `height` 兜底。
- 组件宽度默认 100%，一般作为整条吸底栏的包裹层使用。
:::
