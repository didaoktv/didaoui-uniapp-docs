# 周视图排班网格 DdWeekGrid

> 一天一行 + 行内 24h 时间轴的排班周视图，供店员端「我的排班」与管理层「排班管理」两页共用。组件库首个周视图；dd-calendar 是月历语义，不复用。

## 介绍

DdWeekGrid 消费统一的 `days` 契约：服务端补齐一周 7 天，休息日 `dayType='REST'` 且 `shifts` 为空数组，前端零派生。每天一行：左侧星期 + 日期（当天显示「今天」），右侧是 24h 时间轴，当天多个班次叠在同一条轴上（跨天班次的次日段画在轴左侧，半透明）。

班次名与配色只按 `shiftTemplateId` 反查 `templates`（模板缺失显示「自定」），无模板色时回落按上班时刻分档的色调。未排班日传入 `defaultShift` 时画灰色虚框「默认班」提示（仅展示不入库）；`today` 传入当天日期（YYYY-MM-DD）时高亮该行。

点击整行触发 `day-tap` 事件：回传该日数据 `day: WeekDay` 与当日**时间段数组** `timeRanges: WeekTimeRange[]`（每段 `startTime` / `endTime` / `endDayOffset`），管理层可据此打开编辑。

## 代码演示

### 只读周视图

:::demo
<DemoBlock>

```vue
<template>
  <dd-week-grid
    :days="days"
    :templates="templates"
    :default-shift="defaultShift"
    today="2026-11-25"
    @day-tap="onTap"
  />
</template>

<script setup lang="ts">
const templates = [
  { id: "t1", name: "早班", color: "#f5a623" },
  { id: "t2", name: "晚班", color: "#4e6eb2" },
];
const days = [
  {
    date: "2026-11-23",
    dayType: "SHIFT",
    shifts: [{ id: "1", startTime: "14:00", endTime: "22:00", shiftTemplateId: "t1" }],
  },
  { date: "2026-11-24", dayType: "REST", shifts: [] },
  {
    date: "2026-11-25",
    dayType: "SHIFT",
    shifts: [{ id: "2", startTime: "18:00", endTime: "02:00", endDayOffset: 1, shiftTemplateId: "t2" }],
  },
  { date: "2026-11-26", dayType: "REST", shifts: [] },
  { date: "2026-11-27", dayType: "REST", shifts: [] },
  {
    date: "2026-11-28",
    dayType: "SHIFT",
    shifts: [{ id: "3", startTime: "13:00", endTime: "21:00", shiftTemplateId: "t1" }],
  },
  { date: "2026-11-29", dayType: "REST", shifts: [] },
];
const defaultShift = { startMinuteOfDay: 600, endMinuteOfWeek: 1140 };
function onTap(day: { date: string }, timeRanges: { startTime: string; endTime: string | null; endDayOffset: number }[]) {
  console.log("点了:", day.date, timeRanges);
}
</script>
```

</DemoBlock>
:::

## API

### Props

| 参数         | 说明                                                           | 类型                      | 默认值 |
| ------------ | -------------------------------------------------------------- | ------------------------- | ------ |
| days         | 一周 7 天数据（周一在前）                                      | `WeekDay[]`               | —      |
| templates    | 班次模板（班次名 / 主色唯一来源）                             | `WeekTemplate[]`          | `[]`   |
| defaultShift | 门店默认上下班（分钟口径），未排班日画灰色虚框「默认班」提示 | `WeekDefaultShift \| null` | `null` |
| today        | 今日（YYYY-MM-DD），当天行高亮                                | `string`                  | `''`   |

`WeekDay = { date: string; dayType: 'SHIFT' | 'REST'; shifts: WeekShift[] }`；`WeekShift` 至少含 `startTime`，可选 `id` / `endTime` / `endDayOffset` / `shiftTemplateId`，其余字段透传不渲染。
`WeekTemplate = { id: string; name: string; color?: string | null }`；`WeekDefaultShift = { startMinuteOfDay: number; endMinuteOfWeek: number }`。
`WeekTimeRange = { startTime: string; endTime: string | null; endDayOffset: number }`（day-tap 回传的时间段数组元素）。

> 组件不自带周切换，周起始由业务侧决定后重新传入 `days` 即可。

### Events

| 事件    | 说明       | 回调参数                                  |
| ------- | ---------- | ----------------------------------------- |
| day-tap | 点击某日行 | `day: WeekDay, timeRanges: WeekTimeRange[]` |

## 设计规范

- 一天一行：左侧星期 + 日期，右侧 24h 时间轴（每 2h 一条短刻度，标注 0/6/12/18/24）。
- 班次块按上班时刻分色调（早/中/晚），有模板主色则实心铺色；跨天班次的次日段画在轴最左侧并半透明。
- 未排班日（REST 且有门店默认班）画灰色虚框「默认班」；休息日降权并保留「休息」文字。
- 颜色/间距/圆角/字号全部消费 DidaoUI token，不硬编码。
