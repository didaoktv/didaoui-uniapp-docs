# 可滑动标签页 DdSwipeableTab

> 底部金色渐变指示条（占激活项 60% 宽或 lineWidth prop）配 cubic-bezier 滑动；scrollable 居中激活项，fixed 等分 flex。

## 介绍

DdSwipeableTab 用于顶部内容切换的标签栏。`mode="fixed"` 等分宽度，适合 2-4 个选项（如设置页基本/音效/隐私/关于）；`mode="scrollable"` 横向可滚动并自动将激活项居中，适合 5+ 分类（如推荐/热门/新歌/经典/榜单）。激活项为金色加粗并伴随发光，底部金色渐变指示条通过 createSelectorQuery 测量后以 cubic-bezier 平滑滑动。

在基础标签栏之上，还提供一整套内容面板能力：多面板子组件 `dd-tab-pane`（保留各面板状态）、`swipeable` 左右滑动切换、`animated` 换页动画、`sticky` 标签栏吸顶、`lazyRender` 懒渲染，以及选项对象化的 `icon` / `badge` / `disabled`。

## 代码演示

### 固定等分

:::demo
<DemoBlock>

```vue
<template>
  <dd-swipeable-tab
    v-model="active"
    :options="['基本', '音效', '隐私', '关于']"
    mode="fixed"
  />
</template>

<script setup>
import { ref } from 'vue'
const active = ref(0)
</script>
```

</DemoBlock>
:::

### 可滚动

`mode="scrollable"` 用于 5+ 分类，激活项自动居中。

:::demo
<DemoBlock>

```vue
<template>
  <dd-swipeable-tab
    v-model="active"
    :options="['推荐', '热门', '新歌', '经典', '榜单', '歌手', '曲风', '主题']"
    mode="scrollable"
  />
</template>

<script setup>
import { ref } from 'vue'
const active = ref(0)
</script>
```

</DemoBlock>
:::

### 自定义指示条宽度

`line-width`（rpx）覆盖默认 60% 宽度。

:::demo
<DemoBlock>

```vue
<template>
  <dd-swipeable-tab
    v-model="active"
    :options="['点歌', '已点', '搜索']"
    mode="fixed"
    :line-width="48"
  />
</template>

<script setup>
import { ref } from 'vue'
const active = ref(0)
</script>
```

</DemoBlock>
:::

### 内容面板

传入默认插槽即可在标签栏下方渲染内容区，插槽回传 `active`（当前选中索引），可配合 `swiper` 或 `v-if` 切换面板。

:::demo
<DemoBlock>

```vue
<template>
  <dd-swipeable-tab
    v-model="active"
    :options="['基本', '音效', '隐私', '关于']"
    mode="fixed"
  >
    <template #default="{ active }">
      <view class="pane">当前第 {{ active + 1 }} 项内容</view>
    </template>
  </dd-swipeable-tab>
</template>

<script setup>
import { ref } from 'vue'
const active = ref(0)
</script>

<style scoped>
.pane { padding: 24rpx; text-align: center; }
</style>
```

</DemoBlock>
:::

### 图标 / 徽标 / 禁用

`options` 支持对象形态，可加 `icon`（dd-icon 图标名）、`badge`（数字角标 / 字符串角标 / `true` 小红点）、`disabled`（禁用点击与滑动）。

:::demo
<DemoBlock>

```vue
<template>
  <dd-swipeable-tab
    v-model="active"
    :options="[
      { label: '消息', badge: 3 },
      { label: '收藏', icon: 'star' },
      { label: '会员', badge: true },
      { label: '设置', disabled: true },
    ]"
    mode="fixed"
  />
</template>

<script setup>
import { ref } from 'vue'
const active = ref(0)
</script>
```

</DemoBlock>
:::

### 多面板 + 滑动切换

用 `dd-tab-pane` 承载各面板内容（各面板独立保留状态），开启 `swipeable` 左右滑动切换、`animated` 换页动画；`lazy-render` 让面板首次激活才渲染。

:::demo
<DemoBlock>

```vue
<template>
  <dd-swipeable-tab
    v-model="active"
    :options="['推荐', '热门', '新歌']"
    mode="fixed"
    swipeable
    lazy-render
  >
    <dd-tab-pane><view class="pane">推荐内容</view></dd-tab-pane>
    <dd-tab-pane><view class="pane">热门内容</view></dd-tab-pane>
    <dd-tab-pane><view class="pane">新歌内容</view></dd-tab-pane>
  </dd-swipeable-tab>
</template>

<script setup>
import { ref } from 'vue'
const active = ref(0)
</script>

<style scoped>
.pane { padding: 24rpx; text-align: center; }
</style>
```

</DemoBlock>
:::

### 吸顶

`sticky` 让标签栏滚动时吸顶，`sticky-offset`（rpx）设置距顶部偏移。吸顶范围限于组件自身高度，因此可滚动内容必须放在各 `dd-tab-pane` 内，滚动容器须为标签栏的祖先。

:::demo
<DemoBlock>

```vue
<template>
  <view style="height: 300px; overflow-y: auto">
    <dd-swipeable-tab
      v-model="active"
      :options="['介绍', '曲目', '评论']"
      mode="fixed"
      sticky
    >
      <dd-tab-pane>
        <view v-for="i in 30" :key="i" class="row">介绍内容第 {{ i }} 行（向上滚动，标签栏吸顶）</view>
      </dd-tab-pane>
      <dd-tab-pane>
        <view v-for="i in 30" :key="'b' + i" class="row">曲目第 {{ i }} 首</view>
      </dd-tab-pane>
      <dd-tab-pane>
        <view v-for="i in 30" :key="'c' + i" class="row">评论第 {{ i }} 条</view>
      </dd-tab-pane>
    </dd-swipeable-tab>
  </view>
</template>

<script setup>
import { ref } from 'vue'
const active = ref(0)
</script>

<style scoped>
.row { height: 44px; line-height: 44px; padding: 0 24rpx; border-bottom: 1px solid #eee; }
</style>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| modelValue (v-model) | 当前选中索引 | `number` | `0` |
| options | 选项数组，字符串或 `{ label, icon?, badge?, disabled? }` 对象 | `(string \| SwipeableTabOption)[]` | `[]` |
| mode | 模式，fixed 等分 / scrollable 可滚动 | `'fixed' \| 'scrollable'` | `'fixed'` |
| lineWidth | 指示条宽度（rpx），0 为占激活项 60% | `number` | `0` |
| animated | 内容换页动画 | `boolean` | `true` |
| swipeable | 内容区左右滑动切换标签 | `boolean` | `false` |
| sticky | 标签栏吸顶 | `boolean` | `false` |
| stickyOffset | 吸顶距顶部偏移（rpx） | `number` | `0` |
| lazyRender | 懒渲染，面板首次激活后才渲染并保留 | `boolean` | `false` |
| customClass | 根节点自定义类名 | `string` | `''` |
| customStyle | 根节点自定义样式 | `Record<string, string \| number> \| string` | `''` |

`SwipeableTabOption`：`{ label: string; icon?: string; badge?: string \| number \| boolean; disabled?: boolean }`。

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| update:modelValue | 选中变化时触发 | `val: number` |
| change | 选中变化时触发 | `val: number` |
| tab-click | 点击标签时触发（含禁用项，便于埋点） | `(index: number, option: string \| SwipeableTabOption)` |

### Slots

| 名称 | 说明 | 作用域参数 |
|------|------|------------|
| default | 标签栏下方内容面板；可放单个内容（回传 `active`）或一组 `dd-tab-pane` | `{ active: number }` |

### dd-tab-pane

内容面板子组件，放在 `dd-swipeable-tab` 默认插槽内，按书写顺序对应 `options` 索引；各面板保留自身状态（非激活时 `display:none`）。

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| lazy | 是否懒渲染，不传则跟随父级 `lazyRender` | `boolean` | `undefined` |

| 插槽 | 说明 |
|------|------|
| default | 面板内容 |

## 设计规范

::: tip 最佳实践
- 5+ 分类的主页使用 scrollable。
- 2-4 个设置页选项使用 fixed。
- 指示条默认占激活项 60% 宽，可用 lineWidth（rpx）覆盖。
- 指示条动画使用 0.3s cubic-bezier(0.4,0,0.2,1)。
- 通过 v-model（number 索引）驱动选择。
- 多面板用 `dd-tab-pane` 承载（保留各面板状态），比单插槽手写 `v-if` 更省心。
- 内容较长/需固定头部的场景开启 `sticky`，并设 `sticky-offset` 避开自定义导航栏。
- 面板较重（长列表/图表）时开 `lazyRender`，减少首屏渲染。
:::

::: warning 注意事项
- fixed 模式不要超过 4 个标签。
- 不要在同一层级混用 scrollable 与 fixed。
- 标签文字保持简短（2-4 字最佳）。
- `dd-tab-pane` 按书写顺序对应 `options` 索引，两处数量需一致。
- `swipeable` 为手势滑动切换（带滑动过渡），非 Vant 式跟手拖拽。
- `sticky` 依赖运行时初始化：不要在组件挂载后才从 `false` 动态切到 `true`。
- 吸顶范围限于组件自身高度：可滚动内容需放在各 `dd-tab-pane` 内（或面板本身足够高），滚动容器须为标签栏的祖先；不要把内容放在组件外的兄弟节点，否则标签栏一滚就走、看起来像未吸顶。
:::
