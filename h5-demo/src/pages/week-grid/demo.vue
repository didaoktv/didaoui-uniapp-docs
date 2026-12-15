<template>
  <dd-navbar title="周视图排班网格" />
  <view class="demo-page">

    <view class="demo-section">
      <text class="demo-title">一天一行 · 行内 24h 时间轴（含休息日 / 门店默认班）</text>
      <dd-week-grid
        :days="days"
        :templates="templates"
        :default-shift="defaultShift"
        today="2026-11-25"
        @day-tap="onTap"
      />
      <text class="demo-note">day-tap 回传日期 + 时间段数组：{{ tapNote }}</text>
    </view>

    <demo-footer />
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { DdWeekGrid } from '@didaoktv/didaoui-uniapp'

const templates = [
  { id: 't1', name: '早班', color: '#f5a623' },
  { id: 't2', name: '晚班', color: '#4e6eb2' },
]
const days = [
  {
    date: '2026-11-23',
    dayType: 'SHIFT',
    shifts: [{ id: '1', startTime: '14:00', endTime: '22:00', shiftTemplateId: 't1' }],
  },
  { date: '2026-11-24', dayType: 'REST', shifts: [] },
  {
    date: '2026-11-25',
    dayType: 'SHIFT',
    shifts: [{ id: '2', startTime: '18:00', endTime: '02:00', endDayOffset: 1, shiftTemplateId: 't2' }],
  },
  { date: '2026-11-26', dayType: 'REST', shifts: [] },
  { date: '2026-11-27', dayType: 'REST', shifts: [] },
  {
    date: '2026-11-28',
    dayType: 'SHIFT',
    shifts: [{ id: '3', startTime: '13:00', endTime: '21:00', shiftTemplateId: 't1' }],
  },
  { date: '2026-11-29', dayType: 'REST', shifts: [] },
]
const defaultShift = { startMinuteOfDay: 600, endMinuteOfWeek: 1140 }

const tapNote = ref('-')
function onTap(
  day: { date: string },
  timeRanges: { startTime: string; endTime: string | null; endDayOffset: number }[],
) {
  tapNote.value = timeRanges.length
    ? `${day.date} ${timeRanges.map((r) => `${r.startTime} ~ ${r.endDayOffset ? '次日' : ''}${r.endTime}`).join('；')}`
    : `${day.date}（无时间段）`
}
</script>

<style scoped>
.demo-page { padding: 24rpx 0; }
</style>
