---
deck_id: oriental_ink_celadon
kind: deck
category: general
summary: 新中式水墨丹青雅集模板——宣纸米白肌理、远近水墨远山曲线、天青汝窑色配朱砂篆刻方印与回纹折角画框，适用于文化人文、国潮品牌与哲学方法论演讲。
keywords: [新中式, 水墨丹青, 天青汝窑, 国潮人文, 东方美学]
primary_color: "#2C6E6A"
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
  04a_scroll_exhibit: ["{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04b_dual_pavilion: ["{{PAGE_TITLE}}", "{{LEFT_TITLE}}", "{{LEFT_CONTENT}}", "{{RIGHT_TITLE}}", "{{RIGHT_CONTENT}}", "{{PAGE_NUM}}"]
  05_ending: ["{{THANK_YOU}}", "{{CLOSING_MESSAGE}}", "{{CONTACT_INFO}}"]
---

# 新中式水墨丹青雅集（Oriental Ink Celadon）— Design Specification

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | 人文社科分享、中国传统文化/国潮品牌提案、企业经营哲学内训、高端政企文化汇报 |
| Intended audiences and outcomes | 面向注重东方审美品位与文化厚重感的受众；留白透气、清雅温润而不失结构清晰度 |
| Delivery and reading assumptions | 宣纸暖底配天青与朱砂点睛，久看不倦，兼具艺术画卷意境与现代图表可读性 |
| Representative narrative/page roles | 含远山落日封面、壹贰叁肆四卷目录、朱砂方印章节页、四重境界画卷页、双卷对照页与敬呈印章收尾页 |

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| Xuan paper | #F7F3E8 | 宣纸米白主画布底色 |
| Celadon jade | #2C6E6A | 天青山水晕染、贰肆对应主色与推荐卷头 |
| Cinnabar seal | #B91C1C | 朱砂篆刻方印、眉标短印与关键节点点睛 |
| Antique bronze | #8C7B65 | 双层中式回纹折角外框与分隔细线 |
| Pine soot ink | #1C2826 | 楷书主标题与核心正文墨色 |

## III. Typography

| Role | Font stack | Application |
| --- | --- | --- |
| Calligraphic Serif Stack | `STKaiti, KaiTi, SimSun, Georgia, serif` | 华文楷体/楷体呈现温润东方书法书卷气韵 |

## IV. Signature Design Elements

- 母版采用双层古典折角回纹边框与顶部天青水墨淡晕；封面与收尾以三次贝塞尔半透明渐变叠染出远近两重青绿山水。
- 朱砂红篆刻方印克制点缀于封面左上、章节中心与收尾顶冠，收放有度。

## V. Page Roster

| File | Master | Layout key | PowerPoint picker name | Visual character | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | Oriental Xuan Paper | cover | Celadon Ink Landscape Cover | 青绿远山两叠 + 朱砂「雅集」方印封面 | 标题、副标题、主讲人、日期 |
| `02_toc.svg` | Oriental Xuan Paper | agenda | Oriental Four Scrolls Agenda | 壹贰叁肆四幅立轴画卷并列目录 | 页面标题、四卷标题、页码 |
| `03_chapter.svg` | Oriental Xuan Paper | section_header | Oriental Seal Section | 天青圆晕托朱砂方印章节页 | 章节号、章节标题、章节导语 |
| `04a_scroll_exhibit.svg` | Oriental Xuan Paper | scroll_exhibit | Celadon Scroll and Exhibit | 左侧青绿曲线演进画卷 + 右侧天青题跋栏 | 页面标题、画卷图解区、右侧题跋、来源、页码 |
| `04b_dual_pavilion.svg` | Oriental Xuan Paper | dual_pavilion | Oriental Dual Scroll Comparison | 素绢卷 vs 天青卷左右对照 | 页面标题、左右卷标题与内容、页码 |
| `05_ending.svg` | Oriental Xuan Paper | closing | Oriental Cinnabar Seal Closing | 朱砂「敬呈」方印与远山水墨收尾 | 致谢标题、结束寄语、联系信息 |
