---
deck_id: emerald_champagne_bp
kind: deck
category: general
summary: 翠微流金高端投研与商业计划书模板——深祖母绿缎面渐变配香槟金双线菱章，正文采用雪花白微投影卡片，适用于融资 BP、政企方案与年度经营总结。
keywords: [融资BP, 商业计划书, 翠绿流金, 政企汇报, 年度总结]
primary_color: "#062C24"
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
  04a_exec_exhibit: ["{{PAGE_TITLE}}", "{{KPI_1}}", "{{KPI_2}}", "{{KPI_3}}", "{{KEY_MESSAGE}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04b_strategic_compare: ["{{PAGE_TITLE}}", "{{LEFT_TITLE}}", "{{LEFT_CONTENT}}", "{{RIGHT_TITLE}}", "{{RIGHT_CONTENT}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  05_ending: ["{{THANK_YOU}}", "{{CLOSING_MESSAGE}}", "{{CONTACT_INFO}}"]
---

# 翠微流金商业投研（Emerald Champagne BP）— Design Specification

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | 战略融资商业计划书（BP）、董事会经营汇报、政企大客户合作方案、行业投研报告 |
| Intended audiences and outcomes | 面向投资合伙人、集团高管与政企评审专家；兼具庄重金融质感与清晰财务图表承载力 |
| Delivery and reading assumptions | 深绿流金转场建立高级仪式感，浅底微投影正文页适合高密度财务指标与多轮审阅 |
| Representative narrative/page roles | 含菱章折面封面、金轴目录页、菱章章节页、四指标+柱线双轨财务页、流金推荐方案对比页与菱章收尾页 |

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| Imperial emerald | #062C24 | 封面/章节/收尾母版底色、核心高亮指标卡与推荐表头 |
| Satin pine | #0A3D32 | 渐变中段与图表主数据柱填充 |
| Champagne gold | #D4AF37 | 双层流金画框、菱形徽章、增长折线与重点边框 |
| Pale champagne | #EED99B | 深底高亮金字与推荐栏标题 |
| Alabaster white | #F8FAF8 | 正文与目录页清爽浅底 |
| Forest ink | #0F2922 | 正文页标题与主要文字 |
| Sage muted | #5C6F68 | 坐标刻度、次要对比项与来源脚注 |

## III. Typography

| Role | Font stack | Application |
| --- | --- | --- |
| Primary CJK & Latin | `Microsoft YaHei, Calibri, Arial, sans-serif` | 商业标题、财务指标与投研正文 |

## IV. Signature Design Elements

- 母版采用双层香槟金细框嵌套与顶部金属光泽线性渐变带，右侧配多层同心菱形折面徽章。
- 正文页采用微投影纯白卡片（`emCardShadow`）配顶部翠绿/流金双色饰条，兼顾精致层次与打印友好度。

## V. Page Roster

| File | Master | Layout key | PowerPoint picker name | Visual character | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | Emerald Hero | cover | Emerald Champagne Cover | 祖母绿缎面底 + 香槟金多层菱章与经营亮点卡 | 标题、副标题、汇报方、日期、右侧亮点区 |
| `02_toc.svg` | Emerald Content | agenda | Emerald Gold Spine Agenda | 左侧金轴四卡片目录 + 右侧深绿投研摘要舱 | 页面标题、四项议程、右侧摘要区、页码 |
| `03_chapter.svg` | Emerald Hero | section_header | Emerald Crest Divider | 金边菱形序数章 + 流金横线章节过渡 | 章节号、章节标题、章节导语 |
| `04a_exec_exhibit.svg` | Emerald Content | exec_exhibit | Emerald KPI and Revenue Exhibit | 四张微投影指标卡 + 柱线双轨财务图表画布 | 页面标题、四项指标、主图表区、来源、页码 |
| `04b_strategic_compare.svg` | Emerald Content | strategic_compare | Emerald Gold Strategic Options | 常规基准卡 vs 深绿流金边框战略推荐卡 | 页面标题、左右栏标题与内容、来源、页码 |
| `05_ending.svg` | Emerald Hero | closing | Emerald Crest Closing | 居中流金菱章与双金框致谢收尾 | 致谢标题、结束寄语、联系信息 |
