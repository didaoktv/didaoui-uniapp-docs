# 水印 DdWatermark

> 页面级水印：按视口平铺倾斜文字，穿透点击不拦截交互；适合防截图、版权/内部资料标识。

## 介绍

DdWatermark 读取 `windowWidth/Height` 按 `gapX/gapY` 生成瓦片网格，把 `text` 以 `rotate` 角度平铺铺满视口，`opacity` 控制整体透明度。容器 `fixed` 铺满、`pointer-events:none`，不拦截任何触摸/点击。`zIndex` 默认取 sticky 档（低于弹层档）。

## 代码演示

### 基础用法

默认文字「帝到KTV」、15% 不透明度、-20° 倾斜。

:::demo
<DemoBlock>

```vue
<template>
  <dd-watermark text="帝到KTV" :opacity="0.15" :rotate="-20" />
</template>
```

</DemoBlock>
:::

### 自定义样式

`text` / `fontSize` / `opacity` / `rotate` / `gapX` / `gapY` 均可调。

:::demo
<DemoBlock>

```vue
<template>
  <dd-watermark
    text="内部资料 请勿外传"
    :font-size="14"
    :opacity="0.12"
    :rotate="-30"
    :gap-x="220"
    :gap-y="180"
  />
</template>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| text | 水印文字 | `string` | `'帝到KTV'` |
| fontSize | 字号（px 屏幕像素） | `number` | `16` |
| color | 文字颜色（留空用主题文本主色） | `string` | `''` |
| opacity | 整体不透明度 0~1 | `number` | `0.15` |
| rotate | 倾斜角度（度） | `number` | `-20` |
| gapX | 横向间距（px） | `number` | `180` |
| gapY | 纵向间距（px） | `number` | `140` |
| zIndex | 层级（默认取 `zIndexConfig.sticky`） | `number` | `100` |
| customClass / customStyle | 根节点自定义类/样式 | `string` | `''` |

## 设计规范

::: tip 最佳实践
- 作为页面最后一个元素放置，覆盖全页内容。
- KTV 场景用于防偷拍曲库/会员信息外泄，文字用门店名或「内部资料」。
- 不透明度建议 0.1~0.2，兼顾可见与不干扰阅读。
:::

::: warning 注意事项
- 容器 `fixed` 铺满视口、`pointer-events:none`，请勿在其中放置可点内容（点击会穿透到下层）。
- 视口尺寸只在初始化读取一次，H5 窗口 resize / 横竖屏切换后瓦片不重排（后续可接 `uni.onWindowResize`）。
- 几何单位（fontSize / gapX / gapY）为 px 屏幕像素，非 rpx；因平铺坐标按 `windowWidth/Height`(px) 计算。
:::
