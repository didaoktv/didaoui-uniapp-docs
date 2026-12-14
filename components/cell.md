# 单元格 DdCell

> 列表单元格，支持 xs/sm/md/lg 四档尺寸、可选必填星号，isLink 或 arrow 控制箭头并门控 click 触发。

## 介绍

DdCell 是结构化的列表行，由左侧图标、中部标题 + 描述（label / subtitle）、右侧数值 + 箭头组成。支持 `xs`/`sm`/`md`/`lg` 四档尺寸（行高与字号同步缩放），`required` 显示红色星号，`isLink`（或单独 `arrow`）渲染箭头。`arrowDirection` 控制箭头朝向，`center` 控制垂直对齐，`border`（默认 `true`）控制底部分割线，设为 `false` 去除。次级描述既可用 `label` 也可用等价的 `subtitle`（兼容原列表单元格的命名）。

## 代码演示

### 基础用法

`isLink` 显示右向箭头，点击触发 click（仅 isLink 时触发）。

:::demo
<DemoBlock>

```vue
<template>
  <view style="background:#1f1f1f">
    <dd-cell title="会员等级" value="黄金会员" is-link />
    <dd-cell title="我的钱包" value="¥128.00" is-link />
    <dd-cell title="收货地址" is-link />
  </view>
</template>
```

</DemoBlock>
:::

### 带描述与必填

`label` 在标题下方补充说明；`required` 显示红色星号，适合表单展示行。

:::demo
<DemoBlock>

```vue
<template>
  <view style="background:#1f1f1f">
    <dd-cell title="包房 A01" label="当前空闲" size="sm" />
    <dd-cell title="预订人" value="张先生" required />
  </view>
</template>
```

</DemoBlock>
:::

### 尺寸档

`size` 四档 `xs`/`sm`/`md`/`lg`，同时改变竖直留白（4/8/12/16px）与字号（12/12/14/16px）。`xs` 为最低档（实测约 28px 行高），仅用于详情卡内的密集键值行——低于 44px 触控下限，不要用于可点击行；密集设置页用 `sm`，突出单行用 `lg`。

:::demo
<DemoBlock>

```vue
<template>
  <view style="background:#1f1f1f">
    <dd-cell title="最紧凑 xs" label="详情卡键值行" value="12px" size="xs" />
    <dd-cell title="紧凑 sm" label="高密度设置列表" value="12px" size="sm" />
    <dd-cell title="标准 md（默认）" label="通用列表行" value="14px" />
    <dd-cell title="宽松 lg" label="首页入口/强调行" value="16px" size="lg" />
  </view>
</template>
```

</DemoBlock>
:::

### 箭头方向

`arrow-direction` 控制箭头朝向，配合自定义右侧内容。

:::demo
<DemoBlock>

```vue
<template>
  <view style="background:#1f1f1f">
    <dd-cell title="展开详情" is-link arrow-direction="down" />
    <dd-cell title="返回上级" is-link arrow-direction="left" />
  </view>
</template>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| title | 标题文字 | `string` | `''` |
| label | 标题下方的描述文字 | `string` | `''` |
| subtitle | 标题下方的描述文字（与 label 等价，二选一即可） | `string` | `''` |
| value | 右侧数值文字 | `string` | `''` |
| icon | 左侧图标字符 | `string` | `''` |
| size | 尺寸档（竖直留白 4/8/12/16px + 字号 12/12/14/16px，实测行高约 28.4/36.4/47.8/59.2px；`xs` 低于触控下限，仅限非交互展示） | `'xs' \| 'sm' \| 'md' \| 'lg'` | `'md'` |
| isLink | 是否为导航行（渲染箭头并渲染点击反馈） | `boolean` | `false` |
| arrow | 单独显示右侧箭头（不开启 isLink 跳转语义时也可显示箭头） | `boolean` | `false` |
| arrowDirection | 箭头方向 | `'left' \| 'right' \| 'up' \| 'down'` | `'right'` |
| required | 是否必填（显示红色星号） | `boolean` | `false` |
| center | 是否垂直居中 | `boolean` | `false` |
| border | 是否显示底部分割线 | `boolean` | `true` |
| customClass | 根节点自定义类名 | `string` | `''` |
| customStyle | 根节点自定义样式 | `Record<string, string \| number> \| string` | `''` |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| click | 点击单元格时触发（仅 `isLink=true` 时触发） | `event: Event` |

### Slots

| 名称 | 说明 |
|------|------|
| icon | 自定义左侧图标（优先于 icon prop） |
| label | 自定义描述内容（优先于 label prop） |
| subtitle | 自定义描述内容（与 label 插槽等价，label 插槽优先） |
| value | 自定义右侧数值内容（优先于 value prop） |
| right-icon | 右侧图标区，位于数值与箭头之间 |

## 设计规范

::: tip 最佳实践
- 配合 `dd-cell-group` 进行分组展示。
- 导航行设置 `isLink` 以渲染箭头。
- 使用 `label` 在标题下补充次级描述。
:::

::: warning 注意事项
- 未设置 `isLink` 时 click 不会触发（handleClick 仅在 isLink 时 emit）。
- 嵌入交互控件时注意关闭 `isLink` 箭头以免误触。
:::

## 单元格组 DdCellGroup

> 最小化的分组单元格容器，裁剪为 radius-lg 圆角并去除最后一个子元素的底边框，保证圆角处干净无溢出。

DdCellGroup 用于将多个 `dd-cell` 组织为带圆角的分组区块。可选的 `title` 作为分节标题，body 区域裁剪溢出并自动隐藏最后一项的底部分割线，避免在圆角处出现多余边线。

### 代码演示

#### 基础用法

将 `dd-cell` 作为默认插槽子项，`title` 作为分节标题。

:::demo
<DemoBlock>

```vue
<template>
  <dd-cell-group title="预订信息">
    <dd-cell title="包房类型" value="大包" is-link />
    <dd-cell title="预订时间" value="19:00-21:00" is-link />
    <dd-cell title="联系人" value="张先生" is-link />
  </dd-cell-group>
</template>
```

</DemoBlock>
:::

#### 多分组

多个 cell-group 上下排列。

:::demo
<DemoBlock>

```vue
<template>
  <view style="display:flex;flex-direction:column;gap:16rpx">
    <dd-cell-group title="账户">
      <dd-cell title="会员等级" value="黄金" is-link />
      <dd-cell title="账户余额" value="¥128.00" is-link />
    </dd-cell-group>
    <dd-cell-group title="其它">
      <dd-cell title="消息通知" is-link />
      <dd-cell title="帮助中心" is-link />
    </dd-cell-group>
  </view>
</template>
```

</DemoBlock>
:::

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| title | 分组标题 | `string` | `''` |
| size | 标题尺寸档（只影响标题排版，不向子 cell 传递） | `'sm' \| 'md' \| 'lg'` | `'md'` |
| customClass | 根节点自定义类名 | `string` | `''` |
| customStyle | 根节点自定义样式 | `Record<string, string \| number> \| string` | `''` |

### Slots

| 名称 | 说明 |
|------|------|
| title | 自定义标题内容（优先于 title prop） |
| default | 分组内容，通常放置 `dd-cell` |

### 设计规范

::: tip 最佳实践
- 将 `dd-cell` 组件作为默认插槽子项放置。
- 使用 `title` 为分组设置节标题。
:::

::: warning 注意事项
- 不要混入非 cell 子元素 —— 容器仅负责清理最后一个 cell 的底边框。
:::
