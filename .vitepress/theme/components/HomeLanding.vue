<script setup lang="ts">
/**
 * HomeLanding — 文档站首页（整页自绘，不使用 frontmatter 的 VPHero/VPFeatures）
 * 设计主张：把「组件库」当成一件被展示的设计作品来排版——编辑风格索引页。
 * 层次靠字体与留白（大字号 + 极细分隔线 + 序号），不用满屏圆角卡片。
 * 结构：Hero(词标 + 设计语言速览) → 数据账本 → 01 三步接入 → 02 组件索引 → 结尾 CTA
 * 组件与分类数据复用 home-registry.ts（单一事实源），数量均动态计算。
 */
import { homeSections } from '../../../h5-demo/src/home-registry'

// 纯演示页（无 md 文档）不进入导航，避免死链
const EXCLUDE = new Set(['icon-usage'])
const slug = (p: string) => p.replace(/^pages\//, '').replace(/\/demo$/, '')
const link = (p: string) => `/components/${slug(p)}`

const sections = homeSections.map((s) => ({
  key: s.key,
  title: s.title,
  comps: s.comps.filter((c) => !EXCLUDE.has(slug(c.path))),
}))
const total = sections.reduce((n, s) => n + s.comps.length, 0)

const stats = [
  { num: `${total}`, label: '组件' },
  { num: `${sections.length}`, label: '大分类' },
  { num: '5', label: '端编译' },
  { num: '0', label: '构建依赖' },
]

const steps = [
  { title: '安装依赖', desc: '一条命令安装到项目根目录。', code: 'npm install @didaoktv/didaoui-uniapp' },
  { title: '注册插件', desc: 'main.ts 全量注册，模板直接可用。', code: "import ddktvUI from '@didaoktv/didaoui-uniapp'\napp.use(ddktvUI)" },
  { title: '开始使用', desc: '模板里直接书写 dd- 组件。', code: '<dd-button type="primary">点歌</dd-button>' },
]
</script>

<template>
  <div class="dd-home">
    <!-- ===== Hero ===== -->
    <header class="dd-hero">
      <div class="dd-hero__copy">
        <p class="dd-eyebrow">DidaoUI · 帝到 KTV 组件库</p>
        <h1 class="dd-hero__title">
          <span class="dd-hero__en">DidaoUI <span class="dd-hero__un">uniapp</span></span>
          <span class="dd-hero__cn">帝到 KTV 多端组件库</span>
        </h1>
        <p class="dd-hero__lead">
          覆盖表单、导航、浮层与 KTV 业务场景的多端组件库。5 端编译、TypeScript 全量类型、暗色优先，
          一套代码跑通 H5 与各家小程序。
        </p>
        <div class="dd-hero__actions">
          <a class="dd-btn dd-btn--brand" href="/guide/quick-start">快速上手</a>
          <a class="dd-btn dd-btn--ghost" href="/components/button">浏览组件</a>
          <a class="dd-hero__ghostlink" href="https://github.com/didaoktv/didaoui-uniapp" target="_blank" rel="noreferrer">GitHub ↗</a>
        </div>
      </div>

      <!-- 设计语言速览：把品牌色/字体/组件以实物样张展示 -->
      <aside class="dd-spec" aria-label="设计语言速览">
        <div class="dd-spec__head">
          <span>设计语言</span>
          <span>v1.0</span>
        </div>
        <div class="dd-spec__row">
          <div class="dd-spec__swatches">
            <div class="dd-swatch dd-swatch--gold"><span>帝王金</span><span>#F5A623</span></div>
            <div class="dd-swatch dd-swatch--blue"><span>皇家蓝</span><span>#2D4BA0</span></div>
            <div class="dd-swatch dd-swatch--black"><span>抖音黑</span><span>#0A0A0A</span></div>
          </div>
        </div>
        <div class="dd-spec__row">
          <div class="dd-spec__type">
            <span class="dd-spec__aa">Aa</span>
            <span class="dd-spec__typelabel">系统无衬线<br />PingFang SC · 600</span>
          </div>
        </div>
        <div class="dd-spec__row">
          <div class="dd-spec__sample">
            <span class="dd-pill">点歌</span>
            <span class="dd-spec__code">&lt;dd-button&gt;</span>
          </div>
        </div>
      </aside>
    </header>

    <!-- ===== 数据账本 ===== -->
    <div class="dd-ledger" role="list">
      <div v-for="s in stats" :key="s.label" class="dd-ledger__item" role="listitem">
        <span class="dd-ledger__num">{{ s.num }}</span>
        <span class="dd-ledger__label">{{ s.label }}</span>
      </div>
    </div>

    <!-- ===== 01 三步接入 ===== -->
    <section class="dd-sec">
      <div class="dd-sec__head">
        <p class="dd-eyebrow">01 — 快速上手</p>
        <h2 class="dd-sec__title">三步接入</h2>
        <p class="dd-sec__lead">安装即用，配合 easycom 无需逐个 import。</p>
      </div>
      <ol class="dd-steps">
        <li v-for="(st, i) in steps" :key="st.title">
          <span class="dd-steps__no">{{ '0' + (i + 1) }}</span>
          <div class="dd-steps__body">
            <h3 class="dd-steps__title">{{ st.title }}</h3>
            <p class="dd-steps__desc">{{ st.desc }}</p>
          </div>
          <pre class="dd-code"><code>{{ st.code }}</code></pre>
        </li>
      </ol>
      <p class="dd-note">
        完整接入与多端配置见 <a href="/guide/quick-start">快速开始</a> · <a href="/guide/install">安装</a>
      </p>
    </section>

    <!-- ===== 02 组件索引 ===== -->
    <section class="dd-sec">
      <div class="dd-sec__head">
        <p class="dd-eyebrow">02 — 组件索引</p>
        <h2 class="dd-sec__title">全部组件</h2>
        <p class="dd-sec__lead">共 {{ total }} 个组件，按 {{ sections.length }} 大分类组织；顶部搜索支持中英文名快速定位。</p>
      </div>
      <div class="dd-index">
        <div v-for="s in sections" :key="s.key" class="dd-index__cat">
          <div class="dd-index__cathead">
            <h3>{{ s.title }}</h3>
            <span class="dd-index__count">{{ s.comps.length }}</span>
          </div>
          <ul class="dd-index__links">
            <li v-for="c in s.comps" :key="c.path">
              <a :href="link(c.path)">{{ c.name }}</a>
            </li>
          </ul>
        </div>
      </div>
    </section>

    <!-- ===== 结尾 CTA ===== -->
    <section class="dd-cta">
      <span class="dd-cta__mark" aria-hidden="true">dd</span>
      <h2>准备好开始了吗？</h2>
      <p>让 {{ total }} 个组件为你的下一个多端项目加速。</p>
      <div class="dd-cta__actions">
        <a class="dd-btn dd-btn--brand" href="/guide/quick-start">快速上手</a>
        <a class="dd-btn dd-btn--ghost" href="https://github.com/didaoktv/didaoui-uniapp" target="_blank" rel="noreferrer">GitHub</a>
      </div>
    </section>
  </div>
</template>

<style scoped>
.dd-home {
  max-width: 1180px;
  margin: 0 auto;
  padding: var(--vp-nav-height) 24px 8px;
}

/* ===== 眉标 ===== */
.dd-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  margin: 0 0 18px;
  font-family: var(--vp-font-family-mono);
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--dd-accent);
}
.dd-eyebrow::before {
  content: "";
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--dd-accent);
}

/* ===== Hero ===== */
.dd-hero {
  display: grid;
  grid-template-columns: minmax(0, 1.12fr) minmax(0, 0.88fr);
  gap: clamp(32px, 5vw, 72px);
  align-items: center;
  /* 不再强行撑满一屏：内容居中对齐、按自然高度排布，避免上下一大片空白 */
  min-height: 0;
  padding: clamp(40px, 6vw, 84px) 0 clamp(36px, 5vw, 64px);
}
.dd-hero__title {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin: 0 0 24px;
  padding: 0;
  border: 0;
}
.dd-hero__en {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: clamp(44px, 6.2vw, 82px);
  line-height: 0.98;
  letter-spacing: -0.025em;
  color: var(--vp-c-text-1);
}
.dd-hero__un {
  color: var(--dd-accent);
}
.dd-hero__cn {
  font-size: clamp(19px, 2.2vw, 28px);
  font-weight: 800;
  letter-spacing: 0.01em;
  color: var(--vp-c-text-2);
}
.dd-hero__lead {
  max-width: 34em;
  margin: 0 0 32px;
  font-size: clamp(15px, 1.35vw, 17px);
  line-height: 1.75;
  color: var(--vp-c-text-2);
}
.dd-hero__actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 14px;
}

/* ===== 按钮体系（一主一辅一文字链）===== */
.dd-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 48px;
  padding: 0 26px;
  border-radius: 999px;
  font-size: 15px;
  font-weight: 700;
  text-decoration: none;
  transition: transform 0.18s ease, box-shadow 0.2s ease, background 0.2s ease,
    border-color 0.2s ease, color 0.2s ease;
}
.dd-btn--brand {
  color: #0a0a0a;
  background-image: linear-gradient(135deg, var(--didao-primary-400), var(--didao-primary-600));
  box-shadow: 0 10px 24px -10px rgba(245, 166, 35, 0.65);
}
.dd-btn--brand:hover {
  transform: translateY(-2px);
  box-shadow: 0 16px 32px -12px rgba(245, 166, 35, 0.72);
}
.dd-btn--ghost {
  color: var(--vp-c-text-1);
  border: 1px solid var(--dd-border);
  background: var(--dd-surface);
}
.dd-btn--ghost:hover {
  transform: translateY(-2px);
  border-color: var(--dd-accent);
  color: var(--dd-accent);
}
.dd-btn:active {
  transform: translateY(0) scale(0.99);
}

/* VitePress 全局 .vp-doc a:hover 会把链接染成品牌金；金底按钮悬停时就成了金底金字不可见。
   用更高优先级把主按钮文字锁定为墨色（含 hover / active）。 */
.dd-home .dd-btn--brand,
.dd-home .dd-btn--brand:hover,
.dd-home .dd-btn--brand:active {
  color: #0a0a0a;
  -webkit-text-fill-color: #0a0a0a;
}
.dd-hero__ghostlink {
  font-size: 14px;
  font-weight: 600;
  color: var(--vp-c-text-2);
  text-decoration: none;
  transition: color 0.2s ease;
}
.dd-hero__ghostlink:hover {
  color: var(--dd-accent);
}

/* ===== 设计语言速览样张 ===== */
.dd-spec {
  border: 1px solid var(--dd-border);
  border-radius: 20px;
  background: var(--dd-surface);
  box-shadow: var(--dd-shadow);
  padding: 22px;
  display: grid;
  gap: 18px;
}
.dd-spec__head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-family: var(--vp-font-family-mono);
  font-size: 11px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--vp-c-text-3);
}
.dd-spec__row {
  display: grid;
  gap: 10px;
}
.dd-spec__row + .dd-spec__row {
  border-top: 1px solid var(--dd-hair);
  padding-top: 18px;
}
.dd-spec__swatches {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}
.dd-swatch {
  height: 66px;
  border-radius: 12px;
  padding: 9px 10px;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  gap: 1px;
  font-family: var(--vp-font-family-mono);
  font-size: 10px;
  line-height: 1.2;
}
.dd-swatch--gold {
  background: #f5a623;
  color: #3a2600;
}
.dd-swatch--blue {
  background: #2d4ba0;
  color: #eaf0ff;
}
.dd-swatch--black {
  background: #0a0a0a;
  color: #f5f5f5;
  border: 1px solid rgba(255, 255, 255, 0.14);
}
.dd-spec__type {
  display: flex;
  align-items: baseline;
  gap: 14px;
}
.dd-spec__aa {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 50px;
  line-height: 0.78;
  color: var(--vp-c-text-1);
}
.dd-spec__typelabel {
  font-size: 12px;
  line-height: 1.55;
  color: var(--vp-c-text-3);
}
.dd-spec__sample {
  display: flex;
  align-items: center;
  gap: 12px;
}
.dd-pill {
  display: inline-flex;
  align-items: center;
  height: 34px;
  padding: 0 16px;
  border-radius: 999px;
  font-size: 13px;
  font-weight: 700;
  color: #0a0a0a;
  background-image: linear-gradient(135deg, var(--didao-primary-400), var(--didao-primary-600));
}
.dd-spec__code {
  font-family: var(--vp-font-family-mono);
  font-size: 11px;
  color: var(--vp-c-text-3);
}

/* ===== 数据账本 ===== */
.dd-ledger {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  border-top: 1px solid var(--dd-hair);
  border-bottom: 1px solid var(--dd-hair);
}
.dd-ledger__item {
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding: 26px 22px;
}
.dd-ledger__item + .dd-ledger__item {
  border-left: 1px solid var(--dd-hair);
}
.dd-ledger__num {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: clamp(32px, 3.4vw, 46px);
  line-height: 1;
  color: var(--vp-c-text-1);
}
.dd-ledger__label {
  font-size: 13px;
  letter-spacing: 0.02em;
  color: var(--vp-c-text-2);
}

/* ===== 区块 ===== */
.dd-sec {
  padding: clamp(56px, 7vw, 96px) 0;
  border-top: 1px solid var(--dd-hair);
}
.dd-sec:first-of-type {
  border-top: 0;
}
.dd-sec__head {
  max-width: 640px;
  margin-bottom: clamp(32px, 4vw, 48px);
}
.dd-sec__title {
  margin: 14px 0 12px;
  padding: 0;
  border: 0;
  font-family: var(--font-display);
  font-weight: 800;
  font-size: clamp(30px, 3.6vw, 44px);
  line-height: 1.05;
  letter-spacing: -0.02em;
  color: var(--vp-c-text-1);
}
.dd-sec__lead {
  margin: 0;
  font-size: 15px;
  line-height: 1.7;
  color: var(--vp-c-text-2);
}

/* ===== 三步接入：细分隔线 + 大序号，替代三张卡 ===== */
.dd-steps {
  margin: 0;
  padding: 0;
  list-style: none;
  border-top: 1px solid var(--dd-hair);
}
.dd-steps li {
  display: grid;
  grid-template-columns: 72px minmax(0, 1fr) minmax(0, 1.05fr);
  gap: clamp(16px, 3vw, 40px);
  align-items: center;
  padding: 30px 0;
  border-bottom: 1px solid var(--dd-hair);
}
.dd-steps__no {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 34px;
  line-height: 1;
  color: var(--dd-accent);
}
.dd-steps__title {
  margin: 0 0 6px;
  font-size: 18px;
  font-weight: 800;
  color: var(--vp-c-text-1);
}
.dd-steps__desc {
  margin: 0;
  font-size: 14px;
  line-height: 1.6;
  color: var(--vp-c-text-2);
}
.dd-code {
  margin: 0;
  padding: 16px 18px;
  border-radius: 12px;
  background: var(--dd-surface-2);
  border: 1px solid var(--dd-border);
  font-family: var(--vp-font-family-mono);
  font-size: 12.5px;
  line-height: 1.7;
  white-space: pre;
  overflow-x: auto;
  color: var(--vp-c-text-1);
}
.dd-note {
  margin: 26px 0 0;
  font-size: 14px;
  color: var(--vp-c-text-2);
}
.dd-note a {
  color: var(--dd-accent);
  font-weight: 600;
}
/* 同上：锁住文字链悬停色，避免被全局染成亮金 */
.dd-home .dd-note a:hover {
  color: var(--dd-accent);
}

/* ===== 组件索引：文字索引，弱化 chip 噪音 ===== */
.dd-index {
  columns: 3;
  column-gap: clamp(32px, 4vw, 56px);
}
.dd-index__cat {
  break-inside: avoid;
  margin: 0 0 34px;
}
.dd-index__cathead {
  display: flex;
  align-items: baseline;
  gap: 8px;
  padding-bottom: 8px;
  margin-bottom: 10px;
  border-bottom: 1px solid var(--dd-hair);
}
.dd-index__cathead h3 {
  margin: 0;
  font-size: 16px;
  font-weight: 800;
  color: var(--vp-c-text-1);
}
.dd-index__count {
  font-family: var(--vp-font-family-mono);
  font-size: 11px;
  color: var(--vp-c-text-3);
}
.dd-index__links {
  margin: 0;
  padding: 0;
  list-style: none;
  line-height: 1.95;
}
.dd-index__links li {
  display: inline;
}
.dd-index__links a {
  font-size: 14px;
  color: var(--vp-c-text-2);
  text-decoration: none;
  transition: color 0.15s ease;
}
.dd-index__links li:not(:last-child) a::after {
  content: " · ";
  color: var(--vp-c-text-3);
}
.dd-index__links a:hover {
  color: var(--dd-accent);
}

/* ===== 结尾 CTA：暗色陈述带 ===== */
.dd-cta {
  position: relative;
  overflow: hidden;
  margin: clamp(56px, 7vw, 96px) 0 16px;
  padding: clamp(56px, 8vw, 96px) clamp(28px, 5vw, 64px);
  border-radius: 28px;
  text-align: center;
  color: #f5f5f5;
  background-image: radial-gradient(circle at 50% -20%, rgba(245, 166, 35, 0.22), transparent 60%);
  background-color: #0a0a0a;
  border: 1px solid rgba(255, 255, 255, 0.08);
}
.dd-cta__mark {
  position: absolute;
  right: 20px;
  bottom: -46px;
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 200px;
  line-height: 1;
  color: rgba(245, 166, 35, 0.08);
  pointer-events: none;
  user-select: none;
}
.dd-cta h2 {
  margin: 0 0 12px;
  padding: 0;
  border: 0;
  font-family: var(--font-display);
  font-weight: 800;
  font-size: clamp(30px, 4vw, 52px);
  line-height: 1.05;
  letter-spacing: -0.02em;
  color: #ffffff;
}
.dd-cta p {
  margin: 0 0 28px;
  font-size: 16px;
  color: rgba(245, 245, 245, 0.72);
}
.dd-cta__actions {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  justify-content: center;
}
.dd-cta .dd-btn--ghost {
  background: transparent;
  color: #f5f5f5;
  border-color: rgba(255, 255, 255, 0.24);
}
.dd-cta .dd-btn--ghost:hover {
  border-color: var(--didao-primary-400);
  color: var(--didao-primary-400);
}

/* ===== 焦点环 ===== */
.dd-home a:focus-visible,
.dd-home a:focus-visible {
  outline: 2px solid var(--dd-accent);
  outline-offset: 3px;
  border-radius: 6px;
}

/* ===== 入场动效（仅 Hero，加载一次）===== */
@keyframes ddRise {
  from {
    opacity: 0;
    transform: translateY(16px);
  }
  to {
    opacity: 1;
    transform: none;
  }
}
.dd-hero__copy > * {
  animation: ddRise 0.7s cubic-bezier(0.2, 0.7, 0.2, 1) both;
}
.dd-hero__copy > *:nth-child(1) {
  animation-delay: 0.02s;
}
.dd-hero__copy > *:nth-child(2) {
  animation-delay: 0.1s;
}
.dd-hero__copy > *:nth-child(3) {
  animation-delay: 0.18s;
}
.dd-hero__copy > *:nth-child(4) {
  animation-delay: 0.26s;
}
.dd-spec {
  animation: ddRise 0.8s cubic-bezier(0.2, 0.7, 0.2, 1) 0.18s both;
}

/* ===== 响应式 ===== */
@media (max-width: 1024px) {
  .dd-hero {
    grid-template-columns: 1fr;
    min-height: 0;
    gap: 40px;
    padding-top: clamp(24px, 4vw, 48px);
  }
  .dd-spec {
    max-width: 540px;
  }
  .dd-steps li {
    grid-template-columns: 48px minmax(0, 1fr);
  }
  .dd-steps li .dd-code {
    grid-column: 1 / -1;
  }
  .dd-index {
    columns: 2;
    column-gap: 40px;
  }
}

@media (max-width: 640px) {
  .dd-ledger {
    grid-template-columns: repeat(2, 1fr);
  }
  .dd-ledger__item:nth-child(3) {
    border-left: 0;
  }
  .dd-ledger__item:nth-child(n + 3) {
    border-top: 1px solid var(--dd-hair);
  }
  .dd-index {
    columns: 1;
  }
  .dd-cta__mark {
    display: none;
  }
}

/* ===== 尊重减少动效 ===== */
@media (prefers-reduced-motion: reduce) {
  .dd-home * {
    animation: none !important;
    transition: none !important;
  }
}
</style>
