# 虚拟列表 DdVirtualList

> 固定行高虚拟列表：只渲染可视区 + 上下缓冲的条目，千级、万级数据也能流畅滚动。适合点歌列表、商品长列表等定高行场景。

## 介绍

DdVirtualList 内部用 `scroll-view` + 占位撑高 + `translateY` 偏移实现：容器总高 = 数据量 × 行高，可视区按 `scrollTop` 反算出应渲染的区间，仅渲染该区间。相比一次性渲染全部数据，DOM 节点数量稳定在「可视条数 + 2×buffer」，滚动帧率不受列表长度影响。

**前提**：行高必须一致（`itemHeight`），容器高度必须确定（`height`）。不定高 / 动态高度场景请改用 `dd-waterfall` 或自行实测缓存。

## 代码演示

### 基础用法

1000 条定高数据，滚动只渲染可视区。作用域插槽拿到 `{ item, index }`。

:::demo
<DemoBlock>

```vue
<template>
  <dd-virtual-list
    :items="songs"
    :item-height="112"
    :height="800"
    v-slot="{ item, index }"
  >
    <view class="song">
      <text class="song__idx">{{ index + 1 }}</text>
      <text class="song__name">{{ item.name }}</text>
      <text class="song__singer">{{ item.singer }}</text>
    </view>
  </dd-virtual-list>
</template>

<script setup>
import { ref } from 'vue'
const songs = ref(
  Array.from({ length: 1000 }, (_, i) => ({
    name: `歌曲 ${i + 1}`,
    singer: `歌手 ${(i % 20) + 1}`,
  })),
)
</script>

<style scoped>
.song { display: flex; align-items: center; gap: 24rpx; height: 112rpx; padding: 0 32rpx; background: var(--dd-bg-card); border-bottom: 1rpx solid var(--dd-rule); }
.song__idx { color: var(--dd-muted); font-size: 24rpx; width: 60rpx; }
.song__name { flex: 1; color: #F5F5F5; font-size: 28rpx; }
.song__singer { color: var(--dd-muted); font-size: 24rpx; }
</style>
```

</DemoBlock>
:::

### 触底加载

监听 `scrolltolower` 追加数据（惰性加载更大量级时使用）。

:::demo
<DemoBlock>

```vue
<template>
  <dd-virtual-list
    :items="rows"
    :item-height="96"
    :height="640"
    @scrolltolower="loadMore"
    v-slot="{ item }"
  >
    <view class="row">{{ item.text }}</view>
  </dd-virtual-list>
</template>

<script setup>
import { ref } from 'vue'
const rows = ref(Array.from({ length: 50 }, (_, i) => ({ text: `第 ${i + 1} 行` })))
function loadMore() {
  const start = rows.value.length
  rows.value = rows.value.concat(
    Array.from({ length: 50 }, (_, i) => ({ text: `第 ${start + i + 1} 行` })),
  )
}
</script>

<style scoped>
.row { height: 96rpx; line-height: 96rpx; padding: 0 32rpx; color: #F5F5F5; background: var(--dd-bg-card); border-bottom: 1rpx solid var(--dd-rule); }
</style>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| items | 全量数据 | `any[]` | — |
| itemHeight | 单行高度（rpx） | `number` | — |
| height | 容器可视高度（rpx） | `number` | — |
| buffer | 上下各多渲染的缓冲条数，防快速滚动白屏 | `number` | `3` |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| scroll | 滚动时触发（透传原生 scroll 事件） | `event` |
| scrolltolower | 滚动到底部时触发 | 无 |

### Slots

| 名称 | 说明 |
|------|------|
| default | 作用域插槽，参数 `{ item, index }`，`index` 为该项在完整列表中的真实下标 |

## 设计规范

::: tip 最佳实践
- `itemHeight` 必须与插槽内实际行高一致（rpx），否则会出现位置漂移。
- 行内不要放高度不确定的内容（如多行折行文本、图片自适应高度）；需要异高时改用 `dd-waterfall`。
- `buffer` 越大越不易白屏，但渲染成本越高，默认 3 一般够用。
:::

::: warning 注意事项
- 仅支持**等高行 + 定高容器**（`ponytail:` 明确简化）。不定高需改为「实测行高 + 位置缓存」，是后续升级路径。
- 组件内部用 `uni.upx2px()` 把 rpx 换算为 px，故 H5 / 小程序 / App 三端都能拿到正确像素高度。
:::
