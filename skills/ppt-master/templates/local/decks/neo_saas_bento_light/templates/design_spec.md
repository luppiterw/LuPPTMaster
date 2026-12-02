---
deck_id: neo_saas_bento_light
kind: deck
category: general
summary: 清透云端极简 SaaS 模板——纯白微雾底叠加粉蓝紫柔和弥散光晕、悬浮微投影大圆角 Bento 卡片与靛蓝渐变胶囊，适用于现代 SaaS 产品演示、OKR 周会与清亮技术汇报。
keywords: [极简SaaS, Stripe风, 亮色Bento, 产品演示, OKR复盘]
primary_color: "#4F46E5"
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
  04a_bento_analytics: ["{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{KPI_1}}", "{{PAGE_NUM}}"]
  04b_roadmap_compare: ["{{PAGE_TITLE}}", "{{LEFT_TITLE}}", "{{LEFT_CONTENT}}", "{{RIGHT_TITLE}}", "{{RIGHT_CONTENT}}", "{{PAGE_NUM}}"]
  05_ending: ["{{THANK_YOU}}", "{{CLOSING_MESSAGE}}", "{{CONTACT_INFO}}"]
---

# 清透云端极简 SaaS（Neo SaaS Bento Light）— Design Specification

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | 现代 SaaS 产品迭代演示、客户解决方案汇报、季度产品路线图、团队月度 OKR 复盘 |
| Intended audiences and outcomes | 面向产品团队、企业客户与管理层；清爽通透、呼吸感充足，完美兼容亮场会议室电视与投屏 |
| Delivery and reading assumptions | 白底柔光配超低透明度微投影，兼顾高颜值现代感与长期阅读舒适度 |
| Representative narrative/page roles | 含增长看板封面、四列 Bento 卡片目录、渐变方章章节页、主次分栏留存分析页、双栏工作流对比页与清爽收尾页 |

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| Mist canvas | #F8FAFC | 清透浅灰白主画布背景 |
| Pure card | #FFFFFF | 悬浮圆角 Bento 卡片填充 |
| Royal indigo | #4F46E5 | 主品牌色、核心数据柱与胶囊高亮 |
| Sky accent | #0EA5E9 | 渐变右端与突破指标柱 |
| Slate ink | #0F172A | 主标题与大号数字 |
| Muted slate | #64748B | 副标题、图注与辅助文字 |

## III. Typography

| Role | Font stack | Application |
| --- | --- | --- |
| Clean Modern Sans | `Microsoft YaHei, Segoe UI, Arial, sans-serif` | 现代清爽无衬线排版 |

## IV. Signature Design Elements

- 母版右上与左下铺设柔和低饱和粉蓝靛弥散径向光晕（`nsMesh1` / `nsMesh2`），上方浮起带 `6%` 极轻投影的纯白大圆角卡片，还原 Stripe / Notion 新一代云端界面质感。

## V. Page Roster

| File | Master | Layout key | PowerPoint picker name | Visual character | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | Neo SaaS Light | cover | SaaS Bento Hero Cover | 左文胶囊标 + 右侧悬浮 SaaS 增长小组件 | 标题、副标题、作者、日期、右侧组件区 |
| `02_toc.svg` | Neo SaaS Light | agenda | SaaS Four-Column Bento | 四列等宽悬浮圆角 Bento 目录 | 页面标题、四项议程、页码 |
| `03_chapter.svg` | Neo SaaS Light | section_header | SaaS Floating Section Card | 居中悬浮白卡配靛青渐变编号章 | 章节号、章节标题、章节导语 |
| `04a_bento_analytics.svg` | Neo SaaS Light | bento_analytics | SaaS Bento Analytics Grid | 左侧留存对比柱图大卡 + 右侧上下洞察双卡 | 页面标题、主图表区、两条核心洞察、页码 |
| `04b_roadmap_compare.svg` | Neo SaaS Light | roadmap_compare | SaaS Dual Bento Comparison | 常规白卡 vs 顶部渐变条高亮推荐白卡 | 页面标题、左右栏标题与内容、页码 |
| `05_ending.svg` | Neo SaaS Light | closing | SaaS Clean CTA Closing | 居中悬浮大白卡配渐变短条收尾 | 致谢标题、结束寄语、联系信息 |
