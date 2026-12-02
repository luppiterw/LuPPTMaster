---
deck_id: aurora_glass_keynote
kind: deck
category: general
summary: 极光流光毛玻璃发布会模板——双径向极光光晕、对角半透明拟态玻璃卡片与三色激光束，适用于旗舰 AI 发布、产品路演与创新大会。
keywords: [极光毛玻璃, 产品发布会, AI旗舰, Keynote, 暗色流光]
primary_color: "#6366F1"
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
source_canvas_width: 1280
source_canvas_height: 720
source_viewbox: "0 0 1280 720"
replication_mode: standard
native_structure_mode: structured
page_count: 6
placeholders:
  01_cover: ["{{TITLE}}", "{{SUBTITLE}}", "{{AUTHOR}}", "{{DATE}}"]
  02_toc: ["{{PAGE_TITLE}}", "{{TOC_ITEM_1_TITLE}}", "{{TOC_ITEM_2_TITLE}}", "{{TOC_ITEM_3_TITLE}}", "{{TOC_ITEM_4_TITLE}}", "{{PAGE_NUM}}"]
  03_chapter: ["{{CHAPTER_NUM}}", "{{CHAPTER_TITLE}}", "{{CHAPTER_DESC}}"]
  04a_kpi_dashboard: ["{{PAGE_TITLE}}", "{{SECTION_NAME}}", "{{KPI_1}}", "{{KPI_2}}", "{{KPI_3}}", "{{PAGE_NUM}}"]
  04b_feature_split: ["{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{LEFT_TITLE}}", "{{RIGHT_TITLE}}", "{{PAGE_NUM}}"]
  05_ending: ["{{THANK_YOU}}", "{{CLOSING_MESSAGE}}", "{{CONTACT_INFO}}"]
---

# 极光流光发布会（Aurora Glass Keynote）— Design Specification

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | AI 大模型与软件旗舰产品发布会、创新大赛路演、开发者大会主题演讲 |
| Intended audiences and outcomes | 面向客户、开发者、投资人与媒体；以高辨识度极光流体光感与现代拟态玻璃层级强化技术领先印象 |
| Delivery and reading assumptions | 适配大型会场暗场 LED 巨幕演示与高清在线直播，同时保留清晰卡片边界支撑会后阅览 |
| Representative narrative/page roles | 含旗舰轨道封面、2×2 毛玻璃议程、流光波浪章节页、三指标+面积趋势看板页、双栏推荐对比页与光环收尾页 |

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| Cosmos midnight | #060916 | 封面与章节页深空主背景 |
| Deep stage | #090D1E | 正文与议程页画布背景 |
| Aurora indigo | #6366F1 | 顶部主极光径向光晕与高光渐变主色 |
| Pulse cyan | #22D3EE | 核心指标高亮、胶囊角标与趋势主曲线 |
| Neon rose | #F472B6 | 极光尾段渐变与对比基准虚线 |
| Frost ink | #F8FAFC | 全稿主标题与大号核心指标数字 |
| Muted slate | #94A3B8 | 副标题、图注与次级说明文字 |

## III. Typography

| Role | Font stack | Application |
| --- | --- | --- |
| Primary CJK & Latin | `Microsoft YaHei, Segoe UI, Arial, sans-serif` | 发布会大标题、拟态玻璃卡片正文与指标数字 |

## IV. Signature Design Elements

- 双径向极光聚光层（`agOrbTop` 靛青 + `agOrbBot` 洋红）叠加顶部三色渐变激光细带，纯矢量实现现代流光舞台感。
- 拟态毛玻璃容器采用 `15% → 3%` 对角白色线性渐变配 `22%` 亮边描边与单光源柔和投影，完全兼容原生 DrawingML。
- 数据看板与双栏对比页内置复合代理样片（`data-pptx-binding="proxy"`），开箱即可直观预览图表与卡片层次，生成具体项目时自动替换为真实业务内容。

## V. Page Roster

| File | Master | Layout key | PowerPoint picker name | Visual character | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | Aurora Hero | cover | Aurora Flagship Cover | 左文右毛玻璃星轨核心指标卡封面 | 标题、副标题、演讲人、日期、右侧指标样片区 |
| `02_toc.svg` | Aurora Content | agenda | Glass Bento Agenda | 左侧 2×2 发光编号玻璃卡 + 右侧总览纵卡 | 页面标题、四项议程、右侧重点对象区、页码 |
| `03_chapter.svg` | Aurora Hero | section_header | Aurora Section Wave | 双层极光三次贝塞尔波浪 + 悬浮玻璃章节牌 | 章节号、章节标题、章节导语 |
| `04a_kpi_dashboard.svg` | Aurora Content | kpi_dashboard | Aurora KPI and Trend Stage | 顶部三色进度条玻璃指标卡 + 宽幅面积趋势舞台 | 页面标题、章节名、三项KPI、主图表区、页码 |
| `04b_feature_split.svg` | Aurora Content | feature_split | Aurora Dual Comparison | 结论横幅 + 传统方案玻璃卡 vs 极光高亮推荐卡 | 页面标题、关键结论、左右栏标题与对比内容、页码 |
| `05_ending.svg` | Aurora Hero | closing | Aurora Luminous Closing | 虚线星环背景 + 居中悬浮玻璃致谢门户 | 致谢标题、结束寄语、联系信息 |
