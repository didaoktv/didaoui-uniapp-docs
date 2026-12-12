# 按钮 DdButton

> 8-type 系统（default/primary/secondary/ghost/text/success/warning/danger）搭配 4 种尺寸（xs/sm/md/lg）；primary/secondary 默认圆角 var(--radius-md)，text 为零圆角自适应高度，round 可切换为胶囊圆角；plain 为线框形态，disabled 使用 opacity 0.5。

## 介绍

DdButton 是帝到 KTV 体系中的核心操作触发器，覆盖预订包房、表单提交、工具栏动作、状态确认等场景。通过 `type` 区分八种语义（默认、主操作、次操作、幽灵、文字、成功/警告/危险），配合 `size` 四档尺寸（xs ~ lg）与 `round` 胶囊形态可组合出绝大多数 CTA 需求；`plain` 提供透明底的线框形态，适合弱化操作。loading 状态会替换图标为旋转指示并阻止点击，disabled 通过半透明降低视觉权重。

## 代码演示

### 基础用法

:::demo
<DemoBlock>

```vue
<template>
  <view style="display:flex;gap:12rpx;flex-wrap:wrap">
    <dd-button type="default">默认</dd-button>
    <dd-button type="primary">主要</dd-button>
    <dd-button type="secondary">次要</dd-button>
    <dd-button type="ghost">幽灵</dd-button>
    <dd-button type="text">文字</dd-button>
  </view>
</template>
```

</DemoBlock>
:::

### 状态色与尺寸

success / warning / danger 用于状态匹配的动作；xs / sm / md / lg 对应内容密度（xs 为 26px 高紧凑档，适合表格行内/密集排序动作）。

:::demo
<DemoBlock>

```vue
<template>
  <view style="display:flex;gap:12rpx;flex-wrap:wrap;align-items:center">
    <dd-button type="success">成功</dd-button>
    <dd-button type="warning">警告</dd-button>
    <dd-button type="danger">危险</dd-button>
    <dd-button size="xs" type="primary">超小</dd-button>
    <dd-button size="sm" type="primary">小</dd-button>
    <dd-button size="lg" type="primary">大</dd-button>
  </view>
</template>
```

</DemoBlock>
:::

### 圆角、状态与图标

`round` 切换胶囊圆角；`loading` 显示旋转指示；`icon` + `iconPosition` 控制图标位置。

:::demo
<DemoBlock>

```vue
<template>
  <view style="display:flex;gap:12rpx;flex-wrap:wrap;align-items:center">
    <dd-button type="danger" round size="lg">删除订单</dd-button>
    <dd-button type="primary" loading>加载中</dd-button>
    <dd-button type="primary" disabled>禁用</dd-button>
    <dd-button type="primary" icon="＋">添加歌曲</dd-button>
    <dd-button type="secondary" icon="›" icon-position="right">下一步</dd-button>
  </view>
</template>
```

</DemoBlock>
:::

### 线框按钮

`plain` 使按钮变为透明底 + 保留 type 主题色文字/描边，适合表格行内弱化操作。

:::demo
<DemoBlock>

```vue
<template>
  <view style="display:flex;gap:12rpx;flex-wrap:wrap;align-items:center">
    <dd-button type="primary" plain>线框主按钮</dd-button>
    <dd-button type="default" plain>线框默认</dd-button>
    <dd-button type="danger" plain>线框危险</dd-button>
    <dd-button type="success" plain size="sm">线框小号</dd-button>
  </view>
</template>
```

</DemoBlock>
:::

### 小程序开放能力

设置 `open-type` 后组件渲染原生 `<button>`，用于获取手机号 / 头像 / 客服 / 分享 / 隐私授权等小程序能力；H5 / App 端自动降级为普通按钮（对应事件不触发），无需改动代码。通过配套事件回传原生 `e.detail`。

:::demo
<DemoBlock>

```vue
<template>
  <view style="display:flex;gap:12rpx;flex-wrap:wrap">
    <dd-button type="primary" open-type="getPhoneNumber" @getphonenumber="onPhone">手机号一键登录</dd-button>
    <dd-button type="secondary" open-type="chooseAvatar" @chooseavatar="onAvatar">选择头像</dd-button>
    <dd-button type="success" open-type="share">分享给好友</dd-button>
    <dd-button type="default" open-type="contact" session-from="ktv-order">联系客服</dd-button>
  </view>
</template>

<script setup>
function onPhone(e) {
  console.log('手机号', e.detail)
}
function onAvatar(e) {
  console.log('头像', e.detail)
}
</script>
```

</DemoBlock>
:::

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| type | 按钮类型 | `'default' \| 'primary' \| 'secondary' \| 'ghost' \| 'text' \| 'success' \| 'warning' \| 'danger'` | `'primary'` |
| size | 按钮尺寸 | `'xs' \| 'sm' \| 'md' \| 'lg'` | `'md'` |
| round | 是否胶囊圆角 | `boolean` | `false` |
| plain | 线框形态（透明底 + 保留 type 主题色文字/描边） | `boolean` | `false` |
| iconPosition | 图标位置 | `'left' \| 'right'` | `'left'` |
| icon | 图标字符（文本字形） | `string` | `''` |
| loading | 是否加载中（替换图标为旋转指示并阻止点击） | `boolean` | `false` |
| disabled | 是否禁用 | `boolean` | `false` |
| openType | 小程序开放能力值（`getPhoneNumber` / `chooseAvatar` / `getUserInfo` / `share` / `contact` / `openSetting` / `agreePrivacyAuthorization` 等）；设置后渲染原生 `<button>`，H5 / App 降级为普通按钮 | `string` | `''` |
| lang | 语言，openType 相关场景（如 `getRealNameAuth`）使用 | `string` | `''` |
| sessionFrom | 客服会话来源，`openType="contact"` 时生效 | `string` | `''` |
| showMessageCard | 是否展示消息卡片，`openType="contact" / "share"` 时生效 | `boolean` | `false` |
| sendMessageTitle | 分享 / 客服卡片标题 | `string` | `''` |
| sendMessagePath | 分享 / 客服卡片路径 | `string` | `''` |
| sendMessageImg | 分享 / 客服卡片图片 | `string` | `''` |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| click | 点击按钮时触发（disabled / loading 状态不触发） | `event: Event` |
| getphonenumber | 获取手机号（`open-type="getPhoneNumber"`） | `e.detail` |
| chooseavatar | 选择头像（`open-type="chooseAvatar"`） | `e.detail` |
| getuserinfo | 获取用户信息（`open-type="getUserInfo"`） | `e.detail` |
| contact | 客服会话（`open-type="contact"`） | `e.detail` |
| share | 分享（`open-type="share"`） | `e.detail` |
| opensetting | 打开设置（`open-type="openSetting"`） | `e.detail` |
| agreeprivacyauthorization | 同意隐私授权（`open-type="agreePrivacyAuthorization"`） | `e.detail` |
| error | 开放能力调用出错 | `e.detail` |

### Slots

| 名称 | 说明 |
|------|------|
| default | 按钮文字内容 |
| icon | 自定义图标内容（优先于 icon prop） |

## 设计规范

::: tip 最佳实践
- 每屏只用一个 primary 作为主 CTA。
- ghost / text 用于工具栏和取消动作。
- 表格行内弱化操作（置顶/删除等）用 plain 线框形态。
- success / warning / danger 用于状态匹配的动作。
- 需要胶囊形态时设置 round。
- 按内容密度匹配尺寸（sm caption / md body / lg lead）。
:::

::: warning 注意事项
- 不要将多个 primary 按钮并排堆叠。
- 不要用 text 类型承担主操作——它缺乏操作可见性。
- 同一操作组内不要混用多种状态色。
:::
