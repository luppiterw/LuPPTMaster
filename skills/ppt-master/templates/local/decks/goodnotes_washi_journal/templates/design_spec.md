---
deck_id: goodnotes_washi_journal
kind: deck
category: general
summary: 手账胶带水彩知识卡模板——点阵方格手账本、右侧四色分隔书签、倾斜和纸胶带贴条与马卡龙荧光便签，极适合小红书/B站知识拆解、读书笔记与实战教程。
keywords: [手账风, GoodNotes, 和纸胶带, 知识卡片, 教程分享]
primary_color: "#F59E0B"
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
  04a_study_card: ["{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{KPI_1}}", "{{PAGE_NUM}}"]
  04b_two_notes: ["{{PAGE_TITLE}}", "{{LEFT_TITLE}}", "{{LEFT_CONTENT}}", "{{RIGHT_TITLE}}", "{{RIGHT_CONTENT}}", "{{PAGE_NUM}}"]
  05_ending: ["{{THANK_YOU}}", "{{CLOSING_MESSAGE}}", "{{CONTACT_INFO}}"]
---

# 手账胶带水彩知识卡（GoodNotes Washi Journal）— Design Specification

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | 知识博主干货拆解、论文/读书精读笔记、AI 提示词与工作流实战教程、新员工培训课件 |
| Intended audiences and outcomes | 面向学习型受众与年轻团队；用温暖治愈的纸质手账与彩色胶带便签降低硬核知识阅读门槛 |
| Delivery and reading assumptions | 适配视频录屏讲解与图文卡片传播，色彩明快柔和且重点一目了然 |
| Representative narrative/page roles | 含胶带便签封面、四色便利贴目录、圆章书签章节页、左拆解+右双便签知识页、双色便签对比页与胶带封底页 |

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| Primary amber | #F59E0B | 琥珀黄胶带标签与手账重点强调主色 |
| Desk linen | #EFEAE1 | 桌面衬底背景 |
| Cream grid page | #FFFDF9 | 点阵方格手账内页主底色 |
| Butter sticky | #FEFCE8 | 主便签卡片底色 |
| Coral washi | #FCA5A5 | 珊瑚粉和纸胶带与书签标签 |
| Mint washi | #86EFAC | 薄荷绿和纸胶带与重点便利贴 |
| Sky note | #E0F2FE | 天空蓝知识便签底色 |
| Warm ink | #292524 | 手账主标题与正文书写墨色 |

## III. Typography

| Role | Font stack | Application |
| --- | --- | --- |
| Casual Journal Stack | `Calibri, STKaiti, KaiTi, sans-serif` | 圆润亲切的手写楷体手账字体组合 |

## IV. Signature Design Elements

- 母版自带实体手账本右侧四色分类索引耳标（珊瑚红、柠檬黄、薄荷绿、晴空蓝）与柔和虚线方格内页。
- 卡片顶部饰以微倾角（`rotate(-3deg)` / `rotate(2deg)`）半透明和纸胶带贴条，营造真实拼贴质感。

## V. Page Roster

| File | Master | Layout key | PowerPoint picker name | Visual character | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | GoodNotes Page | cover | Washi Tape Journal Cover | 奶油主卡 + 倾斜天蓝便利贴手账封面 | 标题、副标题、作者、日期、重点贴 |
| `02_toc.svg` | GoodNotes Page | agenda | Sticky Notes Agenda | 黄绿蓝粉四色胶带便利贴目录 | 页面标题、四项议程、页码 |
| `03_chapter.svg` | GoodNotes Page | section_header | Journal Chapter Bookmark | 大号奶油胶带卡配圆环章节号 | 章节号、章节标题、章节导语 |
| `04a_study_card.svg` | GoodNotes Page | study_card | Journal Knowledge Card and Notes | 左侧三步拆解大白卡 + 右侧绿粉双便利贴 | 页面标题、拆解区、两条侧栏提示、页码 |
| `04b_two_notes.svg` | GoodNotes Page | two_notes | Journal Dual Sticky Comparison | 奶油黄 vs 晴空蓝双胶带大便签对照 | 页面标题、左右栏标题与内容、页码 |
| `05_ending.svg` | GoodNotes Page | closing | Journal Washi Sign-off | 双角斜贴和纸胶带与荧光划线致谢卡 | 致谢标题、结束寄语、联系信息 |
