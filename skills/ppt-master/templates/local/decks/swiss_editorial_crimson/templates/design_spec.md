---
deck_id: swiss_editorial_crimson
kind: deck
category: general
summary: 瑞士国际主义红黑画报模板——经典包豪斯几何色块、直角建筑网格与高张力朱红黑纸白对比，适用于品牌提案、战略路演与先锋设计分享。
keywords: [瑞士国际主义, 包豪斯, 红黑画报, 品牌提案, 视觉张力]
primary_color: "#E11D48"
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
  04a_editorial_story: ["{{PAGE_TITLE}}", "{{SECTION_NAME}}", "{{KEY_MESSAGE}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04b_quadrant_matrix: ["{{PAGE_TITLE}}", "{{KPI_1}}", "{{KPI_2}}", "{{KPI_3}}", "{{KEY_MESSAGE}}", "{{PAGE_NUM}}"]
  05_ending: ["{{THANK_YOU}}", "{{CLOSING_MESSAGE}}", "{{CONTACT_INFO}}"]
---

# 瑞士红黑画报（Swiss Editorial Crimson）— Design Specification

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | 品牌全案提案、产品核心战略宣讲、设计体系复盘、高张力对外主题演讲 |
| Intended audiences and outcomes | 面向业务决策人、品牌方与创意技术团队；用极具冲击力的瑞士网格秩序建立鲜明记忆点 |
| Delivery and reading assumptions | 适合大屏演讲与 PDF/PPTX 视觉提案双场景，依靠字号反差与严密网格统御阅读视线 |
| Representative narrative/page roles | 含包豪斯几何封面、粗线索引目录、全红高冲击章节海报、黑柱左论点+右条形图页、十字四象限页与黑白红分割收尾页 |

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| Gallery paper | #F6F5F0 | 正文与封面画廊暖白纸感背景 |
| Carbon black | #111111 | 网格结构线、左栏论点黑柱与收尾海报底色 |
| Swiss crimson | #E11D48 | 顶部色带、章节页满版张力底色、包豪斯圆盘与核心数据条 |
| Warm concrete | #EAE7DF | 次级信息块与补充说明框填充 |
| Pure white | #FFFFFF | 数据证据画布与四象限底板 |
| Stone gray | #57534E | 副标题、基准对比项与来源脚注 |

## III. Typography

| Role | Font stack | Application |
| --- | --- | --- |
| Primary CJK & Latin | `Microsoft YaHei, Arial, sans-serif` | 大字报级标题、编号索引与结构化论点 |

## IV. Signature Design Elements

- 零圆角（`rx="0"`）硬朗瑞士国际主义平面网格，所有分栏均由 `1.5px–2px` 纯黑建筑实线精确咬合。
- 封面与收尾嵌入包豪斯朱红巨圆与楔形几何构成，章节页大胆采用满版朱红海报切换节奏，彻底打破传统办公模板沉闷感。

## V. Page Roster

| File | Master | Layout key | PowerPoint picker name | Visual character | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | Swiss Paper | cover | Swiss Bauhaus Cover | 包豪斯红黑几何右栏 + 瑞士网格封面 | 标题、副标题、作者、日期、宣言卡 |
| `02_toc.svg` | Swiss Paper | agenda | Swiss Index Spread | 大号朱红序数横线表 + 右侧黑底海报栏 | 页面标题、四项议程、右侧导读区、页码 |
| `03_chapter.svg` | Swiss Poster | section_header | Swiss Crimson Divider | 满版朱红海报底 + 纯黑巨型编号舱章节页 | 章节号、章节标题、章节导语 |
| `04a_editorial_story.svg` | Swiss Paper | editorial_story | Swiss Thesis and Benchmark | 左侧纯黑核心论点柱 + 右侧条形基准对比画布 | 页面标题、章节标、左侧论点、图表区、来源、页码 |
| `04b_quadrant_matrix.svg` | Swiss Paper | quadrant_matrix | Swiss Four-Pillar Grid | 十字黑线四象限矩阵配红黑角标编号 | 页面标题、四象限核心主张、页码 |
| `05_ending.svg` | Swiss Poster | closing | Swiss Split Poster Closing | 纯黑背景配朱红圆盘 + 底部暖白落款带 | 致谢标题、结束寄语、联系信息 |
