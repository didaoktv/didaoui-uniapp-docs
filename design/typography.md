# 排版

帝到 KTV 的排版体系**厚重、果断、可读**，对齐抖音设计语言的字体规范：全部使用**系统字体栈**（跟随设备渲染，iOS 走 PingFang SC、Android 走系统默认），**不打包、不联网加载任何品牌字体**，因此首屏无字体请求、跨端一致、无 FOUT。

字重只用 **400 / 500 / 600** 三档，去掉 700/800/900 的伪加粗糊字；字号全部为偶数；行高为**固定值**并统一对齐 4px 栅格，保证多行排版的节奏稳定。

::: tip 设计哲学
标题与正文同族（系统无衬线），层级靠**字号 + 字重**拉开，不靠字体族切换。金额、序号等需要列对齐的数字启用等宽数字（tabular-nums），滚动与刷新时不跳动。
:::

::: tip 单位换算
组件库 SCSS token 以 `rpx` 定义（750 设计宽，**1px = 2rpx**）。本页为便于阅读按 `px` 展示设计值；代码中取 `rpx` 值（= px × 2）。
:::

---

## 字体族

四个字体 token 共用同一系统栈，等宽单独一支。**全部为系统字体，无需引入 Google Fonts 或任何 `@font-face`**。

| Token | 字体栈 | 用途 |
| --- | --- | --- |
| `--dd-font-display` | system-ui 无衬线（见下） | 装饰大号标题、英雄数字 |
| `--dd-font-heading` | system-ui 无衬线（同 display） | UI 标题：H1-H4 |
| `--dd-font-body` | system-ui 无衬线（同 display） | 正文、Lead、Caption、Overline |
| `--dd-font-mono` | `ui-monospace, "SF Mono", Menlo, Consolas, monospace` | 等宽：数值、技术标签、代码 |

`display` / `heading` / `body` 三者的完整栈：

```
-apple-system, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "Helvetica Neue", Arial, sans-serif
```

根节点（`theme.scss` 的 `:root` 与 `page`）已统一声明 `font-family: $dd-font-body`，组件继承即可，无需逐个设置。

---

## 字号阶梯

10 级字号，从 Display 32px 到 Overline 10px。均匀、偶数，避免奇数字号带来的半像素模糊。

| Token | 字号 (px) | 代码值 (rpx) | 用途 |
| --- | --- | --- | --- |
| `--dd-font-size-display` | `32px` | `64rpx` | 装饰大号标题、英雄数字 |
| `--dd-font-size-h1` | `24px` | `48rpx` | 页面主标题 |
| `--dd-font-size-h2` | `20px` | `40rpx` | 区块标题 |
| `--dd-font-size-h3` | `18px` | `36rpx` | 卡片标题 |
| `--dd-font-size-h4` | `16px` | `32rpx` | 小标题 |
| `--dd-font-size-lead` | `16px` | `32rpx` | 引导段落 |
| `--dd-font-size-body` | `14px` | `28rpx` | **正文默认** |
| `--dd-font-size-mono` | `14px` | `28rpx` | 等宽数值 / 代码 |
| `--dd-font-size-caption` | `12px` | `24rpx` | 辅助说明、标签 |
| `--dd-font-size-overline` | `10px` | `20rpx` | 眉标、全大写小标签 |

---

## 字重

仅 **400 / 500 / 600** 三档。标题统一 600，正文 400，引导段落与眉标 500。

| Token | 字重 | 用途 |
| --- | --- | --- |
| `--dd-font-weight-display` | `600` | Display 装饰 |
| `--dd-font-weight-h1` | `600` | H1 |
| `--dd-font-weight-h2` | `600` | H2 |
| `--dd-font-weight-h3` | `600` | H3 |
| `--dd-font-weight-h4` | `600` | H4 |
| `--dd-font-weight-body` | `400` | 正文 |
| `--dd-font-weight-lead` | `500` | 引导段落 |
| `--dd-font-weight-caption` | `400` | 辅助说明 |
| `--dd-font-weight-overline` | `500` | 眉标 |
| `--dd-font-weight-mono` | `600` | 等宽 |

---

## 行高

固定值（非倍率），全部为 **4px 栅格倍数**（即 8rpx 倍数），保证多行文本的垂直节奏稳定、不同字号块之间能对齐到统一基线网格。

| Token | 行高 (px) | 代码值 (rpx) | 对应字号 |
| --- | --- | --- | --- |
| `--dd-line-height-display` | `44px` | `88rpx` | 32px |
| `--dd-line-height-h1` | `32px` | `64rpx` | 24px |
| `--dd-line-height-h2` | `28px` | `56rpx` | 20px |
| `--dd-line-height-h3` | `24px` | `48rpx` | 18px |
| `--dd-line-height-h4` | `24px` | `48rpx` | 16px |
| `--dd-line-height-body` | `20px` | `40rpx` | 14px |
| `--dd-line-height-lead` | `24px` | `48rpx` | 16px |
| `--dd-line-height-caption` | `16px` | `32rpx` | 12px |
| `--dd-line-height-overline` | `16px` | `32rpx` | 10px |
| `--dd-line-height-mono` | `20px` | `40rpx` | 14px |

---

## 排版组合速查

字号 / 字重 / 行高由 mixin `dd-text-style($tier, $family)` 一次绑定。SCSS 中推荐直接 `@include`，避免手写字号字重行高三者错配：

```scss
@include dd-text-style;               // 正文（body / 400 / 20px）
@include dd-text-style(h3);           // 三级标题
@include dd-text-style(display, display); // 装饰大标题，切 display 字体族
@include dd-text-style(mono, mono);   // 等宽数字，切 mono 字体族
```

对应到文档站的工具类（按 px 设计值）：

```css
.d-display { font-family: var(--font-display); font-size: 32px; font-weight: 600; line-height: 44px; }
.d-h1      { font-family: var(--font-heading); font-size: 24px; font-weight: 600; line-height: 32px; }
.d-h2      { font-family: var(--font-heading); font-size: 20px; font-weight: 600; line-height: 28px; }
.d-h3      { font-family: var(--font-heading); font-size: 18px; font-weight: 600; line-height: 24px; }
.d-h4      { font-family: var(--font-heading); font-size: 16px; font-weight: 600; line-height: 24px; }
.d-body    { font-family: var(--font-body);    font-size: 14px; font-weight: 400; line-height: 20px; }
.d-lead    { font-family: var(--font-body);    font-size: 16px; font-weight: 500; line-height: 24px; }
.d-caption { font-family: var(--font-body);    font-size: 12px; font-weight: 400; line-height: 16px; }
.d-overline{ font-family: var(--font-body);    font-size: 10px; font-weight: 500; line-height: 16px; letter-spacing: 0.08em; text-transform: uppercase; }
.d-mono    { font-family: var(--font-mono);    font-size: 14px; font-weight: 600; line-height: 20px; }
```

### 组合示例

<div class="typography-demo">
  <p class="d-display">快乐驾到 32 / 600</p>
  <p class="d-h1">歌曲排行 24 / 600</p>
  <p class="d-h2">会员中心 20 / 600</p>
  <p class="d-h3">我的订单 18 / 600</p>
  <p class="d-h4">订房记录 16 / 600</p>
  <p class="d-lead">帝到 KTV 为您呈现皇室级欢唱体验。</p>
  <p class="d-body">正文默认 14px / 400，行高 20px，暗底长文可读。</p>
  <p class="d-caption">辅助说明 12px / 400</p>
  <p class="d-overline">Now Playing</p>
  <p class="d-mono">¥128.00 · #A12</p>
</div>

```vue
<template>
  <p class="d-display">快乐驾到</p>
  <p class="d-h1">歌曲排行</p>
  <p class="d-body">正文默认 14px / 400。</p>
  <p class="d-mono">¥128.00 · #A12</p>
</template>
```

---

## 金额与数字对齐

金额、序号、时长等需要**竖向对齐**的数字，启用等宽数字，避免数值变化时宽度跳动。以下组件已内置 `font-variant-numeric: tabular-nums`：

| 组件 | 场景 |
| --- | --- |
| `dd-price` | 商品价格 |
| `dd-bill-detail` | 账单明细 / 合计 |
| `dd-goods-card` | 商品卡价格 |
| `dd-cart-bar` | 购物车底栏合计 |
| `dd-order-list` | 订单金额 |

自定义场景可直接 `@include dd-num-tabular;`，等价于：

```css
font-variant-numeric: tabular-nums;
font-feature-settings: "tnum";
```

---

## 使用准则

- **只用系统字体**：不引入 Google Fonts、`@font-face` 或品牌字体（Noto / Playfair / JetBrains 等一律不用），跨端跟随系统渲染。
- **字重只用 400 / 500 / 600**：标题 600、正文 400、引导与眉标 500；不要再出现 700/800/900。
- **字号用偶数档**：从 10px 到 32px 的 10 个档位里选，不自造奇数字号。
- **行高用固定值**：一律走 token（对齐 4px 栅格），不写 `1.6` 之类无单位倍率。
- **金额用等宽数字**：价格、房号、订单号、时间戳等列对齐数据启用 `tabular-nums`。
- **优先用 mixin**：新增文本样式用 `@include dd-text-style(...)`，一处绑定字号/字重/行高，避免手写错配。
