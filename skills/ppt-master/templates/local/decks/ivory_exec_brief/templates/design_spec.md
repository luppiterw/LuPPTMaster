---
deck_id: ivory_exec_brief
kind: deck
category: general
summary: 暖白纸感高管战略与经营简报模板，采用深黛蓝与赤陶红经典咨询配色，适用于立项审批、季度复盘、商业分析与管理层汇报。
keywords: [高管汇报, 战略咨询, 经营复盘, 暖白纸感, 决策简报]
primary_color: "#183642"
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
source_canvas_width: 1280
source_canvas_height: 720
source_viewbox: "0 0 1280 720"
replication_mode: standard
native_structure_mode: structured
page_count: 5
placeholders:
  01_cover: ["{{TITLE}}", "{{SUBTITLE}}", "{{AUTHOR}}", "{{DATE}}"]
  02_chapter: ["{{CHAPTER_NUM}}", "{{CHAPTER_TITLE}}", "{{CHAPTER_DESC}}"]
  03a_content_exhibit: ["{{SECTION_NAME}}", "{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{CONTENT_AREA}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  03b_content_comparison: ["{{PAGE_TITLE}}", "{{LEFT_TITLE}}", "{{LEFT_CONTENT}}", "{{RIGHT_TITLE}}", "{{RIGHT_CONTENT}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04_ending: ["{{THANK_YOU}}", "{{CLOSING_MESSAGE}}", "{{CONTACT_INFO}}"]
---

# 暖白高管简报（Ivory Executive Brief）— Design Specification

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | 战略规划汇报、季度经营复盘、预算立项审批、商业尽调与管理层决策简报 |
| Intended audiences and outcomes | 面向高管、业务负责人、评审委员会与外部客户；以低疲劳纸感版面突出行动标题、核心图表证据与方案选型对照 |
| Delivery and reading assumptions | 同时适配会议投屏讲演与高密度案头精读；固定预留顶部结论引述条与底部数据来源脚注位 |
| Representative narrative/page roles | 覆盖封面、章节分隔、单主图证据页、双栏方案对比页与收尾页；项目可按论证逻辑自由选取与复用各版式 |

- 视觉以暖象牙纸白（`#FAF8F5`）、深黛青蓝（`#183642`）与赤陶强调色（`#C2410C`）构建沉稳克制的管理咨询刊物气质。
- 结构采用双母版协同：`Ivory Editorial` 以深黛蓝底配左侧赤陶竖带承载封面、章节与收尾页的仪式感；`Ivory Exhibit` 以暖白纸底配顶部黛蓝细条、页眉赤陶短标与页脚基准线承载高密度正文证据。

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| Editorial slate | #183642 | 封面/章节/收尾母版底色、推荐列标题带、主品牌色 |
| Warm ivory | #FAF8F5 | 正文母版纸感背景、深底页面浅色细节线 |
| Warm stone | #F2EFE9 | 结论引述横幅与常规列标题带填充 |
| Crisp white | #FFFFFF | 图表承载面板与对比卡片主底色 |
| Terracotta accent | #C2410C | 左侧竖向装饰带、页眉短标与结论引述左边框 |
| Hairline sand | #D6D1C7 | 卡片描边、页眉页脚分隔细线 |
| Charcoal ink | #1F2937 | 正文页行动标题与主体文字 |
| Muted gray | #6B7280 | 来源脚注、页码与次级占位说明 |

## III. Typography

| Role | Font stack | Application |
| --- | --- | --- |
| Primary CJK & Latin | `Microsoft YaHei, Calibri, Arial, sans-serif` | 行动标题、核心论断、方案对比与数据脚注 |

全部采用跨平台通用系统字体，根 `<svg>` 统一声明默认字体族，保障导出 PowerPoint 后排版度量精准稳定。

## IV. Signature Design Elements

- 正文页严格区分“行动标题（`{{PAGE_TITLE}}`）→ 核心结论横幅（`{{KEY_MESSAGE}}`）→ 主证据画布（`{{CONTENT_AREA}}`）→ 来源脚注（`{{SOURCE}}`）”四层垂直阅读动线。
- 双栏对比页（`03b_content_comparison.svg`）采用不对称视觉权重：左栏暖灰表头适合呈现现状或基准方案，右栏深黛蓝表头与加深外框自然聚焦推荐方案或目标态。
- 全套模板仅用几何色带与细实线建立秩序，零位图、零阴影滤镜，长期维护体积不足 25 KB。

## V. Page Roster

| File | Master | Layout key | PowerPoint picker name | Visual character | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | Ivory Editorial | cover | Executive Cover | 深黛蓝底、赤陶竖带与右侧三格建筑感线框封面 | 标题、副标题、汇报人、日期 |
| `02_chapter.svg` | Ivory Editorial | section_header | Section Divider | 大号章节序数 + 赤陶竖向分隔线 + 章节主标题 | 章节号、章节标题、章节导语 |
| `03a_content_exhibit.svg` | Ivory Exhibit | exhibit_canvas | Action Title and Exhibit | 暖白纸底、赤陶引述条、白底主图表框与来源脚注 | 章节眉标、页面标题、关键结论、主内容对象、来源、页码 |
| `03b_content_comparison.svg` | Ivory Exhibit | split_comparison | Two-Column Comparison | 基准栏与深蓝推荐栏并列对照 + 底部来源脚注 | 页面标题、左栏标题与内容、右栏标题与内容、来源、页码 |
| `04_ending.svg` | Ivory Editorial | closing | Executive Closing | 居中赤陶短标、致谢主标题与联系信息收尾 | 致谢标题、结束寄语、联系信息 |
