---
deck_id: neobrutal_pop_studio
kind: deck
category: general
summary: 新粗野主义波普贴纸模板——奶油白底、3px 纯黑粗框、硬边错位实心投影配酸性黄/电光紫/薄荷绿高饱和色块，极适合独立开发者、黑客松 Demo 与创意产品秀。
keywords: [新粗野主义, Neo-Brutalism, 波普贴纸, 独立开发, 黑客松]
primary_color: "#FACC15"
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
  04a_pop_metrics: ["{{PAGE_TITLE}}", "{{KPI_1}}", "{{KPI_2}}", "{{KPI_3}}", "{{PAGE_NUM}}"]
  04b_pop_versus: ["{{PAGE_TITLE}}", "{{LEFT_TITLE}}", "{{LEFT_CONTENT}}", "{{RIGHT_TITLE}}", "{{RIGHT_CONTENT}}", "{{PAGE_NUM}}"]
  05_ending: ["{{THANK_YOU}}", "{{CLOSING_MESSAGE}}", "{{CONTACT_INFO}}"]
---

# 新粗野主义波普贴纸（Neo-Brutal Pop Studio）— Design Specification

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | AI 独立开发产品秀、Product Hunt 发布演示、Hackathon 路演、年轻态创意营销提案 |
| Intended audiences and outcomes | 面向创客社区、开发者与早期用户；活力鲜明、拒绝千篇一律企业风，一眼抓住全场注意力 |
| Delivery and reading assumptions | 100% 实心几何错位投影无透明模糊损耗，任何投影仪与屏幕均呈现刀刻般锐利色彩 |
| Representative narrative/page roles | 含贴纸大黄卡封面、四色波普目录、电光紫章节卡、三色指标+彩色阶梯柱状图页、红绿头双栏对比页与青黄波普收尾页 |

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| Studio cream | #FFFDF5 | 温暖奶油画布基底 |
| Ink border & shadow | #111111 | 3px 粗描边、实心硬边错位投影与标题黑字 |
| Acid yellow | #FACC15 | 主视觉英雄卡、高亮数据柱与推荐对比底板 |
| Electric purple | #A855F7 | 章节大卡与右侧高光指标卡 |
| Mint pop | #34D399 | 正向增长卡片与推荐标签头 |
| Cyan pop | #67E8F9 | 次级波普卡片与收尾主面板 |
| Coral pink | #FDA4AF | 痛点提示与对比基准标签头 |

## III. Typography

| Role | Font stack | Application |
| --- | --- | --- |
| Bold Sans Stack | `Microsoft YaHei, Segoe UI, Arial, sans-serif` | 高字重醒目无衬线排版 |

## IV. Signature Design Elements

- 所有卡片均由「底层 `+7px` 纯黑同圆角实心阴影矩形 + 顶层 `3px` 纯黑描边高饱和亮色卡片」双层叠加，100% 原生矢量稳定还原 Figma / Gumroad 潮流质感。

## V. Page Roster

| File | Master | Layout key | PowerPoint picker name | Visual character | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | NeoBrutal Studio | cover | NeoBrutal Pop Cover | 酸性黄主卡 + 紫绿双叠贴纸数据封面 | 标题、副标题、作者、日期、贴纸指标区 |
| `02_toc.svg` | NeoBrutal Studio | agenda | NeoBrutal Sticker Grid | 黄青粉绿四色硬投影贴纸目录 | 页面标题、四项议程、页码 |
| `03_chapter.svg` | NeoBrutal Studio | section_header | NeoBrutal Pop Divider | 电光紫巨卡配酸性黄序数方块 | 章节号、章节标题、章节导语 |
| `04a_pop_metrics.svg` | NeoBrutal Studio | pop_metrics | NeoBrutal Metrics and Stage | 三色指标贴纸 + 五色粗黑框柱状增长舞台 | 页面标题、三项KPI、主图表区、页码 |
| `04b_pop_versus.svg` | NeoBrutal Studio | pop_versus | NeoBrutal Split Cards | 白底珊瑚头旧方案 vs 酸性黄薄荷头新方案 | 页面标题、左右栏标题与内容、页码 |
| `05_ending.svg` | NeoBrutal Studio | closing | NeoBrutal Sticker Sign-off | 亮青大卡叠酸性黄胶囊联系栏 | 致谢标题、结束寄语、联系信息 |
