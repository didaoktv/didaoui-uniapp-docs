# 视频 DdVideo

> 对 uni 原生 video 的轻封装：src / poster / controls / autoplay / muted / loop / objectFit / live 等常用项一次配好，圆角容器 + 统一事件透出。

## 介绍

DdVideo 包裹 uni-app 原生 `video` 组件，统一常用属性默认值与圆角容器样式，并将 `play` / `pause` / `ended` / `timeupdate` / `error` 事件透出。支持普通点播与 `live` 直播模式，`width` / `height` 支持传入数字（按 rpx）或字符串。

## 代码演示

### 基础用法

:::demo
<DemoBlock>

```vue
<template>
  <dd-video
    src="https://qiniu-web-assets.dcloud.net.cn/unidoc/zh/2minute-demo.mp4"
    poster="https://picsum.photos/seed/ddvideo/750/422"
  />
</template>
```

</DemoBlock>
:::

### 自动播放 + 静音

移动端自动播放通常需配合 `muted`。

:::demo
<DemoBlock>

```vue
<template>
  <dd-video
    src="https://qiniu-web-assets.dcloud.net.cn/unidoc/zh/2minute-demo.mp4"
    autoplay
    muted
    loop
    object-fit="cover"
    height="360rpx"
  />
</template>
```

</DemoBlock>
:::

### 直播

`live` 模式隐藏进度条，适用于直播流。

:::demo
<DemoBlock>

```vue
<template>
  <dd-video src="https://example.com/live/stream.m3u8" live :controls="true" />
</template>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| src | 视频地址 | `string` | `''` |
| poster | 封面图地址 | `string` | `''` |
| controls | 显示控制条 | `boolean` | `true` |
| autoplay | 自动播放 | `boolean` | `false` |
| muted | 静音 | `boolean` | `false` |
| loop | 循环播放 | `boolean` | `false` |
| objectFit | 填充模式 | `'contain' \| 'fill' \| 'cover'` | `'contain'` |
| live | 直播模式 | `boolean` | `false` |
| initialTime | 初始播放进度（秒） | `number` | `0` |
| width | 宽度（数字按 rpx） | `string \| number` | `'100%'` |
| height | 高度（数字按 rpx） | `string \| number` | `'420rpx'` |
| customClass | 根节点自定义类 | `string` | `''` |
| customStyle | 根节点自定义样式 | `Record<string, string>` | `{}` |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| play | 开始播放 | 原生事件对象 |
| pause | 暂停 | 原生事件对象 |
| ended | 播放结束 | 原生事件对象 |
| timeupdate | 播放进度变化 | 原生事件对象 |
| error | 播放出错 | 原生事件对象 |

## 设计规范

::: tip 最佳实践
- 移动端自动播放请加 `muted`，否则多数系统会拦截。
- 列表中的视频建议给 `poster`，点击后再播放，减少流量与首屏压力。
:::

::: warning 注意事项
- 直播流请设置 `live`，普通点播不要开启。
- `<video>` 在小程序中是原生组件，层级较高，浮层覆盖请评估同层渲染限制。
:::
