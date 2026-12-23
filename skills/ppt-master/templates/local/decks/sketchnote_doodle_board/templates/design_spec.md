---
deck_id: sketchnote_doodle_board
kind: deck
category: general
summary: 手绘视觉笔记涂鸦白板模板——米白画纸、有机微抖动圆头手绘黑框、淡紫/天蓝水彩荧光涂抹、斜线排线与手绘灯泡核心结论条，极适合 AI 原理科普、架构图解与技术内享。
keywords: [手绘风, 视觉笔记, Excalidraw, 涂鸦白板, AI科普]
primary_color: "#8B5CF6"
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
  04a_component_diagram: ["{{PAGE_TITLE}}", "{{SECTION_NAME}}", "{{KEY_MESSAGE}}", "{{PAGE_NUM}}"]
  04b_sketch_compare: ["{{PAGE_TITLE}}", "{{LEFT_TITLE}}", "{{LEFT_CONTENT}}", "{{RIGHT_TITLE}}", "{{RIGHT_CONTENT}}", "{{KEY_MESSAGE}}", "{{PAGE_NUM}}"]
  05_ending: ["{{THANK_YOU}}", "{{CLOSING_MESSAGE}}", "{{CONTACT_INFO}}"]
---

# 手绘视觉笔记涂鸦白板（Sketchnote Doodle Board）— Design Specification

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | AI Agent 原理拆解、复杂系统视觉图解、团队头脑风暴、B站/小红书技术科普与内训 |
| Intended audiences and outcomes | 面向研发工程师、产品经理与技术学习者；用亲切鲜活的手绘白板语言把抽象概念瞬间讲透 |
| Delivery and reading assumptions | 既适合演讲逐页拆解，也适合单张导出为高传播度知识图卡 |
| Representative narrative/page roles | 含火柴人思维涂鸦封面、四宫格手绘箭头目录、斜线排线章节卡、Agent 四大组件全景图解页、VS 对照卡与手绘致谢页 |

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| Primary violet | #8B5CF6 | 手绘章节序号、视觉重点标识与主题主色 |
| Sketchpad cream | #FDFCF7 | 全稿温暖素描纸感背景 |
| Marker ink | #1F1F1F | 圆头手绘外框、火柴人涂鸦、手绘箭头与主标题文字 |
| Lilac marker | #DDD6FE | 标题下划线荧光笔涂抹、Agent 顶标与核心结论高亮块 |
| Sky watercolor | #CFE8FF | 模块顶栏水彩底纹（Context / LLM / Tools / Harness） |
| Lemon highlighter | #FDE68A | 手绘小灯泡发光填充与重点便签涂抹 |
| Mint wash | #BBF7D0 | 推荐方案顶栏水彩涂抹 |
| Pencil hatch | #52525B | 容器肩部 `///` 斜线铅笔排线与辅助说明字 |

## III. Typography

| Role | Font stack | Application |
| --- | --- | --- |
| Hand-lettered Latin & CJK | `Trebuchet MS, KaiTi, sans-serif` | 楷书手写体混排人文圆润英文，跨平台 PowerPoint 零回退错位 |

## IV. Signature Design Elements

- 所有边框均采用二次贝塞尔曲线微抖动闭合路径配 `stroke-linecap="round"`，告别死板机械矩形。
- 复刻经典视觉笔记四大灵魂细节：边缘 `///` 铅笔斜排线、标题旁 `\ | /` 强调光芒线、不规则水彩马克笔刷痕，以及左下角手绘发光小灯泡配「核心结论」波浪底栏。

## V. Page Roster

| File | Master | Layout key | PowerPoint picker name | Visual character | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | Sketchnote Paper | cover | Sketchnote Doodle Cover | 左文荧光划线 + 右侧火柴人 Agent 涂鸦卡 | 标题、副标题、作者、日期、涂鸦样片区 |
| `02_toc.svg` | Sketchnote Paper | agenda | Sketchnote Roadmap | 四色马克笔编号手绘框 + 手绘连接箭头 | 页面标题、四项议程、页码 |
| `03_chapter.svg` | Sketchnote Paper | section_header | Sketchnote Chapter Cloud | 斜线排线大画框 + 淡紫手绘序数章 | 章节号、章节标题、章节导语 |
| `04a_component_diagram.svg` | Sketchnote Paper | component_diagram | Sketchnote Architecture and Takeaway | 经典大外框（眼睛/大脑/齿轮+底座）+ 底部小灯泡结论条 | 页面标题、容器顶标、图解画布、核心结论、页码 |
| `04b_sketch_compare.svg` | Sketchnote Paper | sketch_compare | Sketchnote Versus Cards | 柠檬黄 vs 薄荷绿手绘双栏对照 + 底部小灯泡结论条 | 页面标题、左右栏标题与内容、核心结论、页码 |
| `05_ending.svg` | Sketchnote Paper | closing | Sketchnote Closing Doodle | 双侧光芒线 + 淡紫刷痕致谢大画框 | 致谢标题、结束寄语、联系信息 |
