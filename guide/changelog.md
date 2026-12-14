# 更新日志

本页面记录帝到 KTV UI（`@didaoktv/didaoui-uniapp`）的版本变更。

---

## v2.21.0

发布日期：2026-12-13

### ✨ 新增组件

- `dd-page` 页面骨架：统一页面容器，减少各页重复搭建顶部导航与内容结构。
- `dd-scroll-view` 滚动容器：封装滚动区域，支持横向/纵向滚动与触底事件。
- `dd-keyboard-avoid` 键盘避让：输入聚焦时自动上抬内容，规避软键盘遮挡。
- `dd-navbar` 导航栏：支持 `large-title`（大标题滚动联动收缩）与 `frosted`（磨砂压缩）两种模式。
- `dd-navbar-capsule` 导航胶囊：对齐小程序右上角胶囊尺寸与位置的占位/操作区。
- `dd-status-bar` 状态栏占位：按系统状态栏高度自适应占位，兼容各端。
- `dd-placeholder` 占位块：通用占位骨架，支持自定义尺寸与内容。
- `dd-watermark` 水印：在页面/容器上叠加平铺水印，支持自定义内容与层级。
- `dd-tab-pane` 标签内容面板：`dd-swipeable-tab` 的内容面板子组件（provide/inject 注册，`v-show` 切换 + 懒渲染），配合标签栏实现多面板切换。

### 💄 视觉调整

- `dd-navbar` 新增大标题模式（`mode="large-title"`，滚动联动收缩）与磨砂压缩模式（`mode="frosted"`）。

### 🚀 组件增强

- `dd-tabbar` 新增 `round`（胶囊外壳，自动去顶线）、`floating`（悬浮留白 + 投影，安全区计入底部偏移）、`activeBg`（选中项整项托底底色），可还原悬浮胶囊式底部导航；不传则保持原贴边样式。
- `dd-swipeable-tab` 对齐主流 Tabs 能力：options 支持对象化（`label` / `icon` / `badge` / `disabled`）；新增 `animated`（内容面板进入滑动过渡）、`swipeable`（手势左右切换）、`sticky` / `stickyOffset`（吸顶）、`lazyRender`（面板懒渲染）、`customStyle` / `customClass`；新增 `tab-click` 事件；并新增 `dd-tab-pane` 子组件承载内容面板。均为增量能力，默认值保持原有行为。

### 🎨 样式

- 全组件图标统一走 `dd-icon`，禁用字符图标与 CSS 绘制图标；`dd-navbar` / `dd-navbar-capsule` / `dd-calendar` / `dd-workorder-card` / `dd-champion-card` 等完成替换（如冠军卡片皇冠改用 `medal` 图标）。

### 💥 移除组件

- 移除 `dd-capsule-button`（由 `dd-navbar-capsule` 取代）。
- 移除 `dd-mini-program-navbar`（由 `dd-navbar` 取代）。

### 📝 文档

- 组件总数 110 → 117（新增 9、移除 2）；同步 `index.ts` / `llms.txt` / `README` 及文档站各计数。

---

## v2.20.0

发布日期：2026-12-12

### ✨ 新增组件

- `dd-area` 省市区三级联动：`dd-cascader` 预设封装，`data`（`AreaNode[]` 树由使用方自备）配 `valueKey` / `labelKey` / `childrenKey`；不内置全量行政区划字典（避免包体膨胀）。
- `dd-code-input` 分格验证码 / 密码输入：`v-model`、`length` / `focus` / `disabled` / `mask`，填满 emit `finish`；配合 `dd-code-button` 组成验证码流程。
- `dd-result` 结果页：`status` success/error/warning/info，`title` / `description` / `customStyle` / `customClass`，插槽 icon/title/description/extra。
- `dd-video` 视频：封装 uni `video`，`src` / `poster` / `controls` / `autoplay` / `muted` / `loop` / `objectFit` / `live` / `initialTime`，emit `play` / `pause` / `ended` / `timeupdate` / `error`。

### 🚀 组件增强

- `dd-image` 新增点击全屏预览 `preview` / `previewList`（走 `uni.previewImage`，默认关闭以保持后向兼容）。
- `dd-virtual-list` 支持变高行：不传 `itemHeight` 时按实测高度渲染，新增 `estimatedItemHeight` 估算初始位置。

### 📝 文档

- 组件总数 106 → 110；同步 `index.ts` / `llms.txt` / `README` 及文档站各计数。

### 🎨 样式

- **排版规范对齐抖音设计语言**：字体族全面改为系统字体栈（`-apple-system, "PingFang SC", ... sans-serif`；等宽为 `ui-monospace, "SF Mono", Menlo, Consolas, monospace`），不再打包/联网加载 Noto / Playfair / JetBrains 等品牌字体。
- 字重收敛为 400 / 500 / 600 三档，去掉 700/800/900 伪加粗；字重档位补齐 `overline`，`body` 改为 400、`lead` 500。
- 行高改为固定值并统一对齐 4px 栅格（`88/64/56/48/48/40/48/32/32/40rpx`）；`dd-text` 默认字号 15 → 14。
- 金额/序号组件（`dd-price`、`dd-bill-detail`、`dd-goods-card`、`dd-cart-bar`、`dd-order-list`）启用 `tabular-nums` 等宽数字，数值变化不跳动。
- 新增排版 mixin `dd-text-style($tier, $family)` 与 `dd-num-tabular`；根节点 `:root` / `page` 统一声明 `font-family: $dd-font-body`。

### 🧹 规范符合性整改（组件级）

- 容器组件统一补齐 `customClass` / `customStyle` 并绑定根节点（`dd-cell`、`dd-cell-group`、`dd-list-cell`、`dd-feature-grid`、`dd-sticky`、`dd-form`、`dd-collapse`、`dd-sidebar`、`dd-popup`、`dd-drawer`、`dd-dialog`、`dd-modal`、`dd-action-sheet`、`dd-popover`、`dd-overlay`、`dd-submit-bar`、`dd-tabbar`、`dd-top-navbar`、`dd-navigation`、`dd-search-bar`、`dd-room-card`、`dd-goods-card`）。
- 组件内硬编码色值（hex / 裸 `rgba()` / `hsl()`）改为主题 token（`var(--dd-*, #{$dd-*})` 或 `rgba($dd-*)`），覆盖 20 余个组件；条形码 / 二维码等画布相关配色按可扫描性白名单保留。
- 行高去除无单位倍率改固定 rpx、字重收敛为 400/500/600、清理冗余 `font-family`，逐组件对齐规范（详见上「🎨 样式」）。
- 几何尺寸 px→rpx：`dd-card` / `dd-drawer` / `dd-signature` 描边 `2px→4rpx`、`dd-markdown` 引用左边框 `4px→8rpx`；`dd-code-input` 层级改取 `libs/config/zIndex.js`，去除魔法值。
- 文档站各组件 Props 表同步补齐 `customClass` / `customStyle`。

---

## v2.19.1

发布日期：2026-12-12

### 📝 文档

- `llms.txt` 补充 `dd-button` 的 `openType` 开放能力透传与 `requestSubscribeMessage` 订阅消息索引。

---

## v2.19.0

发布日期：2026-12-12

### ✨ 新增组件

- `dd-pay-sheet` 收银台支付面板：金额 + 渠道单选 + 确认，底部弹层，复用 `dd-popup`。
- `dd-notice-bar` 通告栏：横向循环滚动，支持左侧图标、可关闭、自定义配色；`scrollable` 关闭时静态展示。
- `dd-virtual-list` 虚拟列表：固定行高 + 定高容器，只渲染可视区 + 缓冲条数，支持千级数据流畅滚动；作用域插槽 `{ item, index }`，`scroll` / `scrolltolower` 事件。
- `dd-safe-area` 安全区占位：`bottom` 走 `env(safe-area-inset-bottom)`，`top` 用 JS 读取 `safeAreaInsets.top`（兜底 `statusBarHeight`，解决小程序端 env 恒 0）。

### 🚀 小程序专属能力加强

- `dd-button` 新增 `openType` 及开放能力透传：`openType` 有值时渲染原生 `<button>`，`open-type` / `lang` / `session-from` / `show-message-card` / `send-message-*` 全透传，并转发 `getphonenumber` / `chooseavatar` / `getuserinfo` / `contact` / `share` / `opensetting` / `agreeprivacyauthorization` / `error` 事件；无 `openType` 时仍为原 `<view>`，老用法零改动，H5/App 自动降级为普通按钮。
- `libs/utils` 新增 `requestSubscribeMessage(tmplIds)`：订阅消息授权轻封装，返回 `{ result, accepted }`，非小程序端返回安全兜底。

---

## v2.18.1

发布日期：2026-12-10

### 💄 视觉调整

- `dd-toast` 恢复主题自适应毛玻璃：浅色主题为白色玻璃 + 深色文字，深色主题为深色玻璃 + 浅色文字（不再固定深色底）。浅色下背景改用 `--dd-glass-bg-strong`（85% 白）并配 `--dd-border-strong`（12% 黑）描边 + `--dd-shadow-3` 阴影划出边界；loading spinner 轨道改用 `--dd-border-default`，H5 保留背景模糊滤镜。

---

## v2.18.0

发布日期：2026-12-10

### ✨ 新增 / 组件增强

- `dd-card` 新增 `activeGlow`（gold/blue/success/warning/error/info/vip 七色发光，走 `--dd-shadow-glow-*-lg` 主题变量）、`full` 通栏铺满、`disabled` 禁用交互、`index` 列表索引透传、`customClass`/`customStyle` 根节点自定义。
- `dd-card` 新增 `head-click` / `body-click` / `foot-click` 分区点击事件，回传 `{ index, event }`；原 `click` 保持 `Event` 签名不变，分区点击不冒泡到整体 `click`。
- `dd-stat-card` 新增 `info`（青）/ `vip`（紫）两个渐变变体，与首页 Bento 快捷入口色位对齐。

### 💄 视觉调整

- `dd-card` 默认内边距整体收紧一档：header/body/footer 上下 12px / 左右 16px，`padding` 档位同步下调为 `sm` 8px / `md` 12px / `lg` 16px；`hover` 永久上浮态（4rpx）与按压反馈（2rpx）分离，过渡仅保留 transform/box-shadow/border-color。
- `dd-toast` 改为深色毛玻璃卡片（圆角 `radius-xl`），纯文字提示为紧凑胶囊；修复语义色图标被 `dd-icon` 默认行内 `color: inherit` 覆盖的问题（改走 `color` 属性传色），loading spinner 改为白色半透明轨道 + 主色顶部弧线。

---

## v2.17.0

发布日期：2026-11-27

### ✨ 新增

- 新组件 `dd-week-grid` 周视图排班网格：7 列（周一~周日）表头展示星期与日期，格内按 `shifts` 渲染班次时段（`startTime`~`endTime`），休息日 `dayType=REST` 显示「休」。输入统一 `days` 契约（`WeekDay[]`），日期取自 `days`，组件零派生；点击格子触发 `day-tap` 事件回传当日数据。组件库首个周视图组件，`dd-calendar` 为月历语义，两者不复用。
- 新增 mint 薄荷绿色阶（`--didao-mint-50` ~ `--didao-mint-900`）及配套发光阴影（`--dd-shadow-glow-mint-{sm,md,lg}`），用于状态点、标记、徽标、图标底等无文字场合的高亮需求。

### 💄 视觉调整

- success-500 基准色回退为 `#4CAF50`：v2.16.1 引入的霓虹绿 `#32F08C` 在暗底上对比度不足（白字仅 1.5:1），不适合承载文字。霓虹绿整体迁移至 mint 色阶，高亮标记场景改用 mint；关联的成功态发光阴影（`--dd-shadow-glow-success-*`）、`dd-alert` 成功态光晕与 `dd-bill-detail` 已支付标签底色同步回归标准绿。mint-500 不提供白字 contrast，需文字底时使用 mint-700（3.59:1）或 mint-800（6.34:1）。

---

## v2.16.1

发布日期：2026-11-23

### 💄 视觉调整

- success-500 基准色由 `#4CAF50` 调整为更明亮的霓虹绿 `#32F08C`，与「帝王金 × 皇家蓝」霓虹体系更协调；关联的成功态发光阴影（`--dd-shadow-glow-success-*`）、`dd-alert` 成功态光晕与 `dd-bill-detail` 已支付标签底色同步收敛到新色值。success-400 等浅色阶保持不变，不影响现有成功文字/图标配色。

---

## v2.16.0

发布日期：2026-11-19

### ✨ 新增 / 组件增强

- `dd-action-sheet` 的 `ActionItem` 新增 `iconColor`：自定义圆形图标内图标 / 首字的颜色。此前 `color` 只染文字、图标底仍是默认金色渐变，浅色 `color` 文字与白图标都不清晰；现在 `color` 同时作为圆形图标实心底，浅色底（金 / 黄等）配 `iconColor` 深色图标即可保证辨识。不传时保持默认金色渐变 + glow。

### 🐛 修复

- `dd-card` 横向卡片（horizontal）相邻区块间距双倍：收窄 header/body/footer 内侧 padding，外缘与区块间统一 32rpx；移除 horizontal + active 下重复的 2px 描边覆盖（基础 `--active` 规则已覆盖）。
- `dd-sticky` H5 吸顶检测失效：uni H5 模板 ref 拿到的是组件实例包装，真实 DOM 在 `$el` 上，IntersectionObserver 取节点改为 `$el ?? ref`，并加 `Element` 类型守卫。

---

## v2.13.0

发布日期：2026-10-30

### ✨ 新增

- 新组件 `dd-fold` 定高折叠容器：`max-height`（rpx）裁切内容，底部叠一层渐变把内容渐隐到所在区域底色，并给出「展开 / 收起」入口。展开态 `v-model:expanded` 受控，组件不持有状态，列表逐条展开互不影响。
- `dd-fold` 自行量内容自然高度决定是否折叠（不按条数估算，长备注、多行文本也能正确折叠）；未超高时不折叠、不显示渐变与入口。`fade-color` 用于内容与所在区域底色不一致时衔接渐变，插槽内容异步变化后可调 `measure()` 重量。

---

## v2.12.0

发布日期：2026-10-30

### ✨ 新增

- `dd-cell` / `dd-list-cell` / `dd-cell-group` / `dd-field` 新增最低档 `size="xs"`，用于详情卡内的密集键值行与元信息展示：
  - `dd-cell`：竖直留白 4px、字号 12px，实测行高约 28.4px；
  - `dd-list-cell`：行高 32px、竖直留白 4px、字号 12px；
  - `dd-field`：行高 36px、竖直留白 4px（输入内容字号不变）；
  - `dd-cell-group`：标题上边距 8px、下边距 0、字号 10px，仍不级联子 cell。
- `xs` 明确低于 44px 触控下限，仅用于非交互展示；可点击 / 可编辑场景仍用 `sm` 起。

---

## v2.11.0

发布日期：2026-10-30

### 💥 破坏性变更

- `dd-cell` / `dd-field` 的 `size` 由 `'normal' | 'large'` 改为 `'sm' | 'md' | 'lg'`：`normal` → `md`（默认值不变）、`large` → `lg`。旧枚举值不再生效，需同步改调用处。

### ✨ 新增 / 组件增强

- `dd-cell` / `dd-list-cell` / `dd-cell-group` / `dd-field` 统一 `size` 三档（`sm` 紧凑 / `md` 默认 / `lg` 宽松）：
  - `dd-cell`：竖直 padding 8 / 12 / 16px，根字号 12 / 14 / 16px 同步缩放，子元素字号统一改 `em` 跟随；
  - `dd-list-cell`：行高定档 44 / 48 / 56px（`md` 48px 与原值一致），同套 padding 与字号；
  - `dd-cell-group`：`size` 只作用于分节标题排版，不级联子 cell；
  - `dd-field`：竖直 padding 8 / 12 / 16px，`md` 由 10px 调为 12px 与 `dd-cell` 对齐。
- `dd-step` 新增默认插槽：传入内容即整体接管标题 / 描述区（可放 tag、右对齐时间等富文本行），不传仍回退 `title` / `description`。
- `dd-price` 新增 `prefixColor` / `suffixColor`：前后缀单独配色，不传时跟随 `color`（`color` 也不传则保持次级灰）。

---

## v2.10.0

发布日期：2026-10-29

### ✨ 新增

- `dd-step` 新增 `icon` 属性：圆点内可传任意 `dd-icon` 图标名，替代默认序号与完成对勾（颜色仍随圆点状态）。
- `dd-steps` 新增 `size` 尺寸档位（`sm` / `md` / `lg`）：圆点 16/20/24px，圆点数字、标题、描述同步 10/12/14px，水平与垂直布局均生效。

### 🐛 修复

- `dd-steps` 横向最后一段连接线缺失：连接线改为由本圆点圆心延伸至下一个圆点圆心。
- `dd-steps` 垂直布局文字与连接线并排：圆点+连接线收进左侧固定列，文字移到右侧；最后一步无连线时圆点改为顶部对齐，末段连接线不再断在中间。
- `dd-steps` 去掉组件内硬编码色值，`activeColor` / `inactiveColor` 默认改取主题 token（`--dd-primary` / `--dd-step-inactive-color`）。

---

## v2.9.0

发布日期：2026-10-29

### ✨ 新增

- `dd-button` 新增 `xs` 尺寸档（52rpx 高、caption 字号），适合表格行内与密集排序动作。
- `dd-price` 新增 `xxs` 尺寸档（整数 22rpx，对齐正文，房态卡片等紧凑行使用）与 `color` 主色：整数、货币符、小数统一起色，不传仍 `inherit`（货币符/小数保持次级灰）。
- `dd-card` 新增 `padding` 内边距属性：档位 `none` / `sm` / `md` / `lg` 或直接给数字（px），与 `variant` 正交，统一作用于 header / body / footer。
- `dd-goods-card` 新增 `price` 插槽（整块替换价格位，如赠品改「赠送」标签）与 `title-suffix` 插槽（名称行贴右后缀，如只读 `×N`）。

### 🐛 修复

- `dd-picker` / `dd-date-picker` 遮罩层级改为 `popup + 1`：修复在 `dd-popup` 面板内打开时遮罩被父面板压住、点面板无法关闭。
- `dd-date-picker` `datetime` 模式日期联动列索引修正（日列取第 2 列）。
- `dd-cart-bar` / `dd-submit-bar` 占位块高度对齐真实固定栏（原固定 100rpx，比真实栏矮约 16px，底部内容被遮挡）。
- `dd-order-list` 商品横向滚动隐藏滚动条（保留滚动能力）。

---

## v2.8.0

发布日期：2026-10-25

### ✨ 新增

- 新组件 `dd-order-list` 订单列表：外卖平台式订单卡片（头部多选圈+标题+时间+状态、品项行名称×数量+小计、底部件数+合计），`v-model:selected` 多选受控，选中态主色描边；适配收银页待结算订单多选合并收款。

---

## v2.7.0

发布日期：2026-10-23

### ✨ 组件增强

- `dd-goods-card` 新增 `size` 档位（`sm` / `md`）：横向小号适配购物车列表行（96rpx 紧凑图、不渲染描述），竖向小号适配一行三列宫格。
- `dd-price` 新增 `size` 三档（`sm` / `md` / `lg`）。

### 🎨 样式与重构

- `dd-cart-bar` 弹层商品行复用 `dd-goods-card` 小号横卡；清空二次确认由 `uni.showModal` 改库内 `dd-dialog`（H5 端恒在弹层之上）；`label` 默认值改为空；入口圆钮与栏体对齐。
- `theme.scss` 新增 H5 平台弹层补丁：`uni.showModal` / `showToast` / `showActionSheet` 层级抬到 2050，底色 / 文字 / 按钮跟随库内明暗主题换肤。
- 弹层打开时底栏抬升保持到关闭动画结束，修复关闭瞬间下滑面板盖住栏体。

---

## v2.6.0

发布日期：2026-10-22

### ✨ 新增

- 新组件 `dd-cart-bar` 购物车栏：外卖式入口圆钮 + 数量角标弹跳 → 弹出已选商品弹层（复用 `dd-popup`），减到 0 移除、清空二次确认、空车自动禁结算；弹层打开时栏抬升至 popup+1 档保持可点。
- `dd-package-sku` 支持 `perQty` 单次选中份数：加价合计按份 ×N、摘要名称 ×N，与 `qty` 库存语义正交（ADR-0026）。

### ✨ 组件增强

- `dd-goods-sku` / `dd-package-sku` 新增划线原价展示；库存取值改 `??` 兜底（0 为合法值）并禁用售罄规格。
- `dd-goods-card` `price-right` 插槽布局优化（单行省略 + flex 收缩防挤出）。

---

## v2.5.0

发布日期：2026-10-21

### ✨ 组件增强

- `dd-goods-card` / `dd-goods-sku` / `dd-package-sku` 缺图时渲染文字占位（主题随机底色 + 名称前 2 字）。
- `dd-package-sku` 单选组点击直接替换选中项。

---

## v2.4.0

发布日期：2026-10-21

### ✨ 组件增强

- `dd-goods-card` 新增 `price-right` 插槽（价格与操作同排）。

---

## v2.3.0

发布日期：2026-10-19

### ✨ 新增

- 新组件 `dd-package-sku` 套餐可选组弹层（N 选 M / 加价合计 / 售罄置灰 / FIXED 只读）。

---

## v2.2.0

发布日期：2026-10-15

### 🎨 样式与重构

- 控件高度统一 rpx 档位体系，输入框与默认按钮同档等高。

---

## v2.1.0

发布日期：2026-10-14

### ✨ 组件增强

- `dd-popup` 新增标题行（`title` prop + `#title` 插槽）。

---

## v2.0.1

发布日期：2026-10-14

### 🐛 问题修复

- `dd-icon` 默认 `size` 置空，避免 fontSize 误设 `inherit`；`dd-poster` 合并重复 style 绑定修复 z-index 丢失。

---

## v2.0.0

发布日期：2026-10-10

### 💥 破坏性变更

- z-index 收编为唯一档位真源（ADR 0013，`libs/config/zIndex.js`）：组件只准选档或档内 +1 派生，禁止手写魔数。

### 📦 打包 / 依赖

- bump-consumers 脚本移除已弃用的 uniapp-boss，消费方措辞更新为两端。

---

## v1.4.3

发布日期：2026-09-28

### ✨ 新增

- 新组件 `dd-goods-card` 商品卡片，并登记首页引入版本徽标规则。

---

## v1.4.2

发布日期：2026-09-28

### 🎨 样式与重构

- `dd-sidebar` 导航徽标内联贴文字并淡化禁用态；`dd-tree-select` 回退金色选中背景；主题 `bg-section` 加深以区分左右栏。

---

## v1.4.1

发布日期：2026-09-28

### 🎨 样式与重构

- `dd-tree-select` 选中项改为金色背景反白展示。

### 📝 文档

- 全库清除存量 Vant 指涉表述，统一为中性描述。

---

## v1.4.0

发布日期：2026-09-27

### ✨ 新增

- 新组件 `dd-tree-select` / `dd-sidebar` / `dd-submit-bar` / `dd-price`。

---

## v1.3.9

发布日期：2026-09-07

### ✨ 组件增强

- `dd-icon` 新增 `iconLabels` 导出与图标中文名映射。

### 🎨 样式与重构

- 图标库切换至 iconfont 项目 5222155 并校正字形编码；统一弹窗类组件背景色变量与样式写法。

---

## v1.3.8

发布日期：2026-09-04

### ✨ 组件增强

- 新增 digit 输入类型与按钮 `plain` 样式。

### 📦 打包 / 依赖

- 新增 bump-consumers 脚本，发版后对齐消费方依赖版本。

---

## v1.3.7

发布日期：2026-09-01

### 🎨 样式与重构

- 统一空状态、分段选项卡、弹窗组件样式与功能；优化 `dd-cell` 布局对齐与行高。

---

## v1.3.6

发布日期：2026-08-30

### 🐛 问题修复

- `dd-number-keyboard` 修复退格键重复触发及按键布局问题。

### 🎨 样式与重构

- `dd-car-keyboard` 改用 `dd-popup` 封装键盘弹窗；移除 `dd-cell-group` 冗余内缩外边距。

---

## v1.3.5

发布日期：2026-08-30

### 🎨 样式与重构

- 全局弹窗适配 `dd-portal` 组件；重构键盘组件与配置；`dd-car-keyboard` 重构为 TS + 组合式 API。

---

## v1.3.4

发布日期：2026-08-30

### ✨ 组件增强

- `dd-picker` 新增 `defaultIndexes` prop。

### 🐛 问题修复

- 修复 picker 指示条高度。

---

## v1.3.3

发布日期：2026-08-28

### ✨ 新增

- 新组件 `dd-code-button` 代码按钮。

### 🎨 样式与重构

- `dd-input` 简化 inputType 计算逻辑，移除 number 类型降级。

### 📝 文档

- 新增 `llms.txt` 组件索引；AGENTS.md 增补组件同步规则。

---

## v1.3.2

发布日期：2026-08-28

### 🐛 问题修复

- `dd-parse` 修复模块顶层调用 uni 导致的未定义错误。

### 📝 文档

- 新增 AGENTS.md 编码守则。

---

## v1.3.1

发布日期：2026-08-27

### 🎨 样式与重构

- 替换存量硬编码颜色为 CSS 变量。

---

## v1.3.0

发布日期：2026-08-26

### ✨ 新增

- 主题系统：全量组件切换为 CSS 变量主题方案（编译期 SCSS 覆盖 → 运行时 CSS 变量 → `.dark` / `.light` 类 delta 覆盖）。

---

## v1.2.3

发布日期：2026-08-25

### 🐛 问题修复

- `dd-cropper` 修复 2D 画布拖动残影和透明像素透出问题。

---

## v1.2.2

发布日期：2026-08-25

### 🎨 样式与重构

- 移除 i18n 模块，文案统一硬编码中文；优化 `dd-coupon` 与 `dd-cropper` 组件。

---

## v1.2.1

发布日期：2026-08-23

### 🐛 问题修复

- `dd-badge` 修复徽章显示逻辑与内容处理问题。

---

## v1.2.0

发布日期：2026-08-22

### ✨ 新增

#### 组件（新增 17 个，总数 84）

面向三端页面（customer / staff / boss）补齐文本/富媒体、键盘输入、商城规格与 canvas 绘制能力，新组件统一参考 **mp-html 等主流组件库**同名组件 API、符合 uni-app 多端规范，并同步进设计系统（消费 `scss/_variables.scss` 既有 `$dd-*` token）。文档站新增「Canvas 绘制」分类。

| 组件 | 类型 | 用途 | 参考基准 |
|------|------|------|---------|
| `dd-text` | 数据展示 | 文本（主题色 / 价格 / 手机号 / 姓名脱敏 / 日期 / 超链接模式、图标、行数省略） | 主流组件库同名组件 |
| `dd-link` | 数据展示 | 超链接（H5 新窗口 / APP 内置浏览器 / 小程序复制到剪贴板） | 主流组件库同名组件 |
| `dd-copy` | 数据展示 | 点击复制到剪贴板（toast / modal 两种提示） | 主流组件库同名组件 |
| `dd-album` | 数据展示 | 相册（单图自适应 / 多图九宫 / 行数 / 超出 +N / 点击预览） | 主流组件库同名组件 |
| `dd-parse` | 数据展示 | 富文本解析（mp-html v2.5.1 内核，图片懒加载 / 预览 / 视频 / 表格） | mp-html |
| `dd-markdown` | 数据展示 | Markdown 渲染（marked 解析 → dd-parse 渲染，代码块行号、明暗主题） | mp-html + marked |
| `dd-keyboard` | 表单输入 | 键盘面板（数字 / 身份证 / 车牌三模式，乱序、工具条、安全区适配） | 主流组件库同名组件 |
| `dd-number-keyboard` | 表单输入 | 数字键盘（数字 / 身份证、小数点、乱序、长按连删） | 主流组件库同名组件 |
| `dd-car-keyboard` | 表单输入 | 车牌键盘（省份简称 / 字母切换、中→英自动切换、乱序） | 主流组件库同名组件 |
| `dd-cascader` | 表单输入 | 级联选择器（多级联动、单/双列布局、垂直步骤头部、v-model 回显） | 主流组件库同名组件 |
| `dd-goods-sku` | 表单输入 | 商品规格选择（SKU 树 / 无效组合置灰 / 库存联动 / 步进器） | 主流商城 SKU 组件 |
| `dd-coupon` | 数据展示 | 优惠券（券 / 红包 / 卡片三形状、尺寸、内置渐变主题） | 主流组件库同名组件 |
| `dd-avatar-group` | 数据展示 | 头像组（maxCount / 遮挡比例 / +N 更多提示） | 主流组件库同名组件 |
| `dd-barcode` | Canvas 绘制 | 条形码（CODE128 / CODE39 / EAN / UPC 系列，canvas 或图片输出） | JsBarcode 同族 API |
| `dd-cropper` | Canvas 绘制 | 图片裁剪（拖拽 / 双指缩放旋转 / 固定裁剪框 / 导出指定尺寸） | 社区裁剪方案 |
| `dd-signature` | Canvas 绘制 | 签名板（笔画粗细 / 8 色画笔 / 撤销清空 / 导出 PNG） | 社区 canvas 签名方案 |
| `dd-poster` | Canvas 绘制 | 海报生成（JSON 配置 text / image / qrcode / view，渐变背景，导出图片） | uni 插件市场 poster |

### 💥 破坏性变更

- **`dd-avatar` API 重构**：`size` 改为数值（默认 `40`），移除旧 `vip` / `online` 属性与 `xs/sm/md/lg/xl` 尺寸枚举；新增 `text` / `icon` / `bgColor` / `color` / `fontSize` / `mpAvatar` / `randomBgColor` / `defaultUrl` / `colorIndex` / `name` 等属性与 `click` 事件，图片加载失败自动回退内置默认头像。

### ✨ 组件增强

- `dd-tag` 新增 `bgColor` / `color` 属性：`bgColor` 自定义背景（outlined 时覆盖边框色），`color` 自定义文字颜色，兼容明暗主题。

### 📝 文档

- 文档站同步 17 篇新组件文档（Props / Events / Slots 表格均按源码对齐），`avatar.md` 按新 API 重写；侧边栏新增「Canvas 绘制」分类，首页分类网格计数更新为 84。

---

## v1.1.0

发布日期：2026-08-22

### ✨ 新增

#### 组件（新增 4 个，总数 67）

基于三端页面（customer / staff / boss）承接性评估补齐，新组件统一参考 **主流组件库**同名组件 API、符合 uni-app 多端规范，并同步进设计系统（消费 `scss/_variables.scss` 既有 `$dd-*` token）。

| 组件 | 类型 | 用途 | 参考基准 |
|------|------|------|---------|
| `dd-bill-detail` | 布局/业务卡片 | 账单明细（商品项/小计/合计/状态/操作插槽） | 卡片 + 底部操作条聚合 |
| `dd-workorder-card` | 布局/业务卡片 | 工单条目（类型/状态/进度/布置 checklist/完成确认） | 卡片 + 标签 + 清单聚合 |
| `dd-calendar` | 布局/业务卡片 | 月历 + 时段（日期单选/区间/禁选/时段格） | 主流日历组件 |
| `dd-qrcode` | 布局/业务卡片 | canvas 二维码（无三方依赖，本地生成矩阵） | 主流二维码组件 API |

`dd-qrcode` 默认前景/背景为黑白，是保证可扫描性的刻意例外（仅此组件一处）。

#### 能力说明

- 二维码由库内 `libs/utils` 的 QR 编码器本地生成（移植自 Project Nayuki，含 Reed-Solomon 纠错、8 掩码择优与自动版本选择），不发起网络请求，H5 / 微信 / 抖音通用。
- 新增日期工具与 QR 工具（`pad2` / `dateFormat` / `generateQR` 等）随 `libs/utils` 一同具名导出。

满足三端缺口：账单明细（C端 `order/bill`、店员 `room-bill`）、工单（店员 todo/布置工单）、日历（排班 / 预订时段价目）、二维码（收款码 / 会员码 / 连房贴码 / 邀请函 / 开票码）。

---

## v1.0.1

发布日期：2026-08-20

### 📝 文档

- README 精简冗余标语描述。

---

## v1.0.0

发布日期：2026-08-10

### 🎉 首次发布

帝到 KTV UI 首个正式版本。基于 uni-app + Vue 3 构建，专为暗色移动端 KTV 娱乐场景设计，融合帝王金 + 皇家蓝品牌色彩与抖音商城式柔和圆角。

### ✨ 新增

#### 组件（61 个）

覆盖 7 大类别，全面满足点歌、订房、会员管理等 KTV 核心业务流程：

| 类别 | 数量 | 组件 |
| --- | --- | --- |
| 表单输入 | 12 | Button, Input, Switch, Checkbox, Radio, Search Bar, Slider, Stepper, Date Picker, Field, Picker, Rate, Upload |
| 导航 | 10 | Bottom Tab Navigation, Top NavBar, Segmented Tab, Swipeable Tab, Drawer, Tabbar, Tabbar Item, Backtop, Collapse, Collapse Item, Dropdown Menu, Dropdown Item |
| 布局 | 4 | Card, Room Card, Feature Grid, Sticky |
| 数据展示 | 15 | Tag, Stat Card, Champion Card, Avatar, Badge, List Cell, Cell, Cell Group, Count Down, Divider, Image, Progress, Skeleton, Empty State, Step, Steps |
| 浮层反馈 | 8 | Modal, Action Sheet, Toast, Alert, Loading/Spinner, Dialog, Overlay, Popup, Popover, Popover Item |
| 交互 | 4 | Swipe Action, Swipe, Swipe Item, Pull Refresh |
| 小程序专属 | 2 | Capsule Button, Mini Program NavBar |

#### 设计系统

- **色彩**：8 色彩组（primary 帝王金 / accent 皇家蓝 / success / warning / error / info / neutral 纯黑系 / vip 紫），完整 50-950 色阶
- **排版**：4 字体族（Playfair Display / Noto Sans SC / JetBrains Mono），9 字号 / 9 字重 / 9 行高
- **间距**：8 级（4-64px），4px 栅格基础
- **圆角**：6 级（sm 2px - full 9999px），克制小圆角 + 抖音商城风柔和
- **阴影**：5 层（Card → Overlay）+ 13+ 发光变体（金/蓝/绿/黄/红/青/紫 × sm/md/lg）
- **玻璃拟态**：3 档透明度（72% / 85% / 95%）+ 20px 模糊，含小程序降级方案

#### 多端支持

一次开发，五端编译：

| 端 | 状态 |
| --- | --- |
| H5 | ✅ 完整支持 |
| 微信小程序 | ✅ 完整支持（玻璃拟态降级） |
| 抖音小程序 | ✅ 完整支持（玻璃拟态降级） |
| Android | ✅ 完整支持（backdrop-filter 部分降级） |
| iOS | ✅ 完整支持 |

#### 主题能力

- 暗色优先，亮色模式镜像支持
- SCSS 变量编译期覆盖
- CSS 变量运行时切换
- `.dark` / `.light` 主题类切换
- 跟随系统主题偏好

### 🎨 设计风格

- **暗色优先**：纯黑背景（`#0A0A0A`）+ 卡片表面（`#171717`）
- **金色霓虹**：主操作金色发光，模拟夜街霓虹招牌
- **金色签名渐变**：卡片媒体与品牌渐变统一采用 primary-400 → primary-600 金色对角渐变
- **柔和圆角**：克制小圆角 + 抖音商城式容器大圆角
- **厚重排版**：标题 700-800 字重，正文 500 中等字重

### 📦 安装

```bash
npm install @didaoktv/didaoui-uniapp
```

### 🔗 链接

- [安装指南](./install.md)
- [快速开始](./quick-start.md)
- [设计系统](../design/color.md)

---

## 版本规范

本项目遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)：

- **主版本号**：不兼容的 API 变更
- **次版本号**：向下兼容的功能新增
- **修订号**：向下兼容的 bug 修复

### 变更类型标记

| 标记 | 含义 |
| --- | --- |
| 🎉 | 重大发布 / 里程碑 |
| ✨ | 新增功能 |
| 🎨 | 设计 / 样式调整 |
| 🐛 | Bug 修复 |
| ⚡ | 性能优化 |
| 💥 | 破坏性变更 |
| 📦 | 打包 / 依赖变更 |
| 📝 | 文档变更 |
| 🗑️ | 废弃功能 |
