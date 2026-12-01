---
brand_id: aurora_lab
kind: brand
summary: Aurora Lab 个人技术研发与产品创新视觉标识——适用于 AI 工程汇报、架构方案、开源项目演示与产品路演
primary_color: "#4F46E5"
---

# Aurora Lab Brand Specification

> Identity-only preset. No SVG page roster — pages are composed freely or paired with a Layout system under these identity constraints.

## I. Brand Overview

| Property | Value |
|---|---|
| Brand Name | Aurora Lab |
| Use Cases | AI 与软件工程方案汇报、个人技术分享、开源项目路演、产品内测演示 |
| Tone | 理性克制、结论先行、工程精确、现代清爽 |
| Sources | 本地自建个人品牌规范（2026-12-01），配套纯矢量徽标资产 |

## II. Color Scheme

| Role | HEX | Provenance | Notes |
|---|---|---|---|
| primary | `#4F46E5` | fact | 极光靛蓝（Aurora Indigo）——徽标主色、核心高亮与主强调色 |
| accent | `#06B6D4` | fact | 青色脉冲（Pulse Cyan）——辅助焦点、链路高亮与次级指标色 |
| neutral-dark | `#0F172A` | fact | 深岩黑（Slate Ink）——浅色背景下的主标题与徽标文字色 |
| bg | `#FFFFFF` | approx | 默认浅色演示画布背景 |
| surface | `#F8FAFC` | approx | 卡片、面板与信息承载底色 |
| border | `#E2E8F0` | approx | 模块边框与结构分隔细线 |
| muted-text | `#64748B` | approx | 次级说明、坐标轴标签与来源脚注文字 |

前两项与深岩黑来自配套矢量徽标的字面色值；背景与中性灰阶为演示文稿通用排版约定，可根据单项目深浅主题适度调整语义状态色。

## III. Typography

| Role | Family | Weight |
|---|---|---|
| title | `"Microsoft YaHei", "PingFang SC", Arial, sans-serif` | 700 |
| body | `"Microsoft YaHei", "PingFang SC", Arial, sans-serif` | 400 |

> 仅使用 Windows 与 macOS 原生预装的无衬线字体栈，确保生成的原生 PPTX 在任意设备上打开均不发生字体回退错位。

## IV. Logo

提供独立图形徽标与横排组合标识两款纯矢量资产，单页最多选用一种形态，不重复堆叠。

| File | Form | Usage |
|---|---|---|
| `../images/aurora_lockup.svg` | 极光图形徽标 + AURORA LAB 字标（148×32） | 封面主视觉区、结束页落款签名 |
| `../images/aurora_mark.svg` | 方形圆角极光徽标（32×32） | 内容页页眉角标、章节页编号旁点缀 |

- 封面与结束页优先使用 `aurora_lockup.svg`，保持四周至少 0.5× 徽标高度的安全留白
- 正文内容页仅在页眉网格预留角标位时可选放置 `aurora_mark.svg`，不强制每页盖章
- 深色背景下可将字标部分替换为纯白可编辑文本 `#FFFFFF`，图形徽标保持 `#4F46E5` 与 `#22D3EE` 原色不变

## V. Voice & Tone

- Formality: professional-neutral
- Person: 我们 / 你（中文），we / you（英文）
- Emoji: avoid
- Abbreviations: spell-out-first-use

## VI. Icon Style

- Preference: stroke

> 优先选用 `lucide` 或 `tabler` 线性图标族，保持整套文稿描边粗细与圆角语言一致。
