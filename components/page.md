# 页面骨架 DdPage

> 三段式页面骨架：内置导航区（dd-navbar）+ 可滚动内容区（dd-scroll-view）+ 吸底区（footer，内置底部安全区）。自身不重复计算状态栏/胶囊，全部转交宿主收口。吃 `navbar/embedded/scroll`，槽 `header/default/footer/nav-left/nav-right/nav-title/nav-below`。

::: tip 与 dd-navbar / dd-scroll-view 的关系
DdPage 是**组合容器**，不是新的导航实现：导航区默认直接渲染 `dd-navbar`，内容区滚动直接渲染 `dd-scroll-view`，吸底区末尾追加 `dd-safe-area position="bottom"`。所以状态栏、胶囊避让、安全区这些宿主数值仍由 `libs/host` 统一驱动。
:::

## 介绍

DdPage 用 flex 纵向布局：`height: 100vh`，导航区 `flex:none` 停留在顶部，内容区 `flex:1` 占据剩余空间并内部滚动，footer `flex:none` 吸底。这样无需手写 `calc(100vh - navbar)`，也不会出现内容被固定栏盖住的问题。`embedded` 用于页面已被外层导航包裹的场景（去掉内置状态栏占位）。

## 代码演示

### 基础三段式

导航 + 可滚动内容 + 吸底操作栏；footer 自动带底部安全区占位。

:::demo
<DemoBlock>

```vue
<template>
  <dd-page title="包房详情" @back="onBack">
    <view v-for="i in 30" :key="i" class="row">列表项 {{ i }}</view>

    <template #footer>
      <view class="footer-bar">
        <dd-button type="primary" block round>立即预订</dd-button>
      </view>
    </template>
  </dd-page>
</template>

<script setup>
function onBack() { uni.navigateBack() }
</script>
```

</DemoBlock>
:::

### 自定义导航区

`navbar=false` 关闭内置 dd-navbar，改用 `header` 插槽自绘顶部；`embedded` 去掉状态栏占位。

:::demo
<DemoBlock>

```vue
<template>
  <dd-page :navbar="false" embedded>
    <template #header>
      <view class="my-header">自定义头部</view>
    </template>
    <view v-for="i in 20" :key="i" class="row">内容 {{ i }}</view>
  </dd-page>
</template>
```

</DemoBlock>
:::

### 关掉内容滚动

`scroll=false` 时内容区改由普通容器承载（适合内容本身不需要内部滚动的场景）。

:::demo
<DemoBlock>

```vue
<template>
  <dd-page :scroll="false" title="不滚动">
    <view class="row">静态内容，页面整体高度自适应</view>
  </dd-page>
</template>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| navbar | 是否用内置 dd-navbar 作导航区 | `boolean` | `true` |
| embedded | 嵌入模式：去掉状态栏占位 | `boolean` | `false` |
| scroll | 内容区是否用 dd-scroll-view 包裹滚动 | `boolean` | `true` |
| title | 透传 dd-navbar 标题 | `string` | `''` |
| showBack | 透传 dd-navbar 返回按钮 | `boolean` | `true` |
| border | 透传 dd-navbar 底部分割线 | `boolean` | `true` |
| navProps | 其余任意 dd-navbar props（如 transparent/backText） | `Record<string, any>` | `{}` |
| customClass / customStyle | 根节点自定义类/样式 | `string` | `''` |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| back | 导航区返回按钮触发 | 无 |
| scroll | 内容区滚动 | `ev: Event` |
| scrolltolower | 内容区触底 | 无 |
| scrolltoupper | 内容区触顶 | 无 |

### Slots

| 名称 | 说明 |
|------|------|
| default | 内容区主体 |
| header | 自定义顶部（`navbar=false` 时生效） |
| footer | 吸底区内容（内置底部安全区） |
| nav-left / nav-right / nav-title / nav-below | 透传 dd-navbar 对应插槽 |

### Methods

| 方法名 | 说明 | 参数 |
|--------|------|------|
| scrollTo | 内容区滚动到指定位置 | `top: number`（px） |

## 设计规范

::: tip 最佳实践
- 整页布局直接用 `<dd-page>` 包住内容，页面 `navigationStyle` 设 `custom`。
- 已有外层导航（如 H5 文档外壳）时用 `embedded`。
- 吸底按钮/合计栏放 `footer` 插槽，安全区自动处理，不要再自己加 `dd-safe-area`。
- 回顶按钮（dd-backtop）可通过 ref 调 `scrollTo(0)`。
:::

::: warning 注意事项
- 内容区有且只有一块滚动区；不要在 default 里再套一层整页 scroll-view。
- 页面根节点需要明确高度（默认 `100vh`）；嵌在受限高度容器内时用 `customStyle` 覆盖为 `height:100%`。
- 导航区为静态流内布局（非 fixed），依赖 flex 高度分配，不要给 `.dd-page` 根再加 margin。
:::
