---
deck_id: obsidian_tech_launch
kind: deck
category: general
summary: 曜石深色科技发布与架构评审整套模板，采用深海黑曜石基底与青色激光脉冲视觉，适用于 AI 产品发布、系统架构评审与开源项目路演。
keywords: [科技发布, 架构评审, 深色科技, AI, 开发者大会]
primary_color: "#38BDF8"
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
  02_toc: ["{{PAGE_TITLE}}", "{{TOC_ITEM_1_TITLE}}", "{{TOC_ITEM_2_TITLE}}", "{{TOC_ITEM_3_TITLE}}", "{{TOC_ITEM_4_TITLE}}", "{{CONTENT_AREA}}", "{{PAGE_NUM}}"]
  03_chapter: ["{{CHAPTER_NUM}}", "{{CHAPTER_TITLE}}", "{{CHAPTER_DESC}}"]
  04_content: ["{{PAGE_TITLE}}", "{{SECTION_NAME}}", "{{KEY_MESSAGE}}", "{{CONTENT_AREA}}", "{{PAGE_NUM}}"]
  05_ending: ["{{THANK_YOU}}", "{{CLOSING_MESSAGE}}", "{{CONTACT_INFO}}"]
---

# 曜石科技发布（Obsidian Tech Launch）— Design Specification

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | AI 与软件产品发布、核心系统架构评审、技术内享与开源工程路演 |
| Intended audiences and outcomes | 面向研发团队、技术决策者与开发者受众；突出架构层次、关键指标与核心结论，建立工程专业信任感 |
| Delivery and reading assumptions | 兼顾大屏暗场投影演示与桌面独立审阅；高对比度浅色字与独立核心结论条保障会后快速扫读 |
| Representative narrative/page roles | 覆盖封面、议程导航、章节过渡、带结论横幅的正文画布与终端风收尾页；具体页面组合与顺序由项目按内容自由编排 |

- 视觉以深海黑曜石底色（`#0B1120` / `#0F172A`）、青色脉冲主光束（`#38BDF8`）与琥珀色信号点（`#F59E0B`）构成现代工程秩序感，全程纯矢量零位图依赖。
- 结构上划分为双母版体系：`Obsidian Hero` 服务封面、章节过渡与结束页，承载全局外框与顶部青色光束；`Obsidian Content` 服务目录与正文内容页，承载稳定页眉指示条与页脚基线。

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| Obsidian hero bg | #0B1120 | 封面、章节与收尾页母版深色基底 |
| Slate content bg | #0F172A | 目录与正文页母版画布底色 |
| Elevated surface | #131C31 | 内容容器、议程卡片与终端面板填充 |
| Pulse cyan | #38BDF8 | 顶部母版光束、页眉指示条、主结构高亮边框 |
| Signal amber | #F59E0B | 核心结论提示点、关键里程碑与状态强调色 |
| Border slate | #1E293B | 模块外框、页眉页脚细线与次级网格 |
| Primary ink | #F8FAFC | 主标题、章节名与核心正文 |
| Muted ink | #94A3B8 | 副标题、章节导语、页码与辅助占位文字 |

## III. Typography

| Role | Font stack | Application |
| --- | --- | --- |
| Primary CJK & Latin | `Microsoft YaHei, Segoe UI, Arial, sans-serif` | 全稿标题、结论横幅、目录项与正文说明 |

统一采用 Windows 与主流办公环境预装的无衬线字体栈，根元素声明默认字体族，子文本仅保留字号、字重与对齐差异。

## IV. Signature Design Elements

- 双母版共享顶部青色激光细线（`#38BDF8`），在深色投影环境下形成干净利落的画布上边界。
- 封面右侧内置纯矢量同心轨道与信号节点几何装饰，不依赖任何外部位图即可呈现鲜明的技术架构气质。
- 正文页在页眉下方固定配置一条带琥珀信号点的核心结论横幅（`{{KEY_MESSAGE}}`），自然引导“一页一结论 + 下方主证据区”的汇报结构。
- 收尾页采用极简现代终端窗口造型（三色状态圆点 + 居中致谢与联系信息），呼应整套模板的研发工程调性。

## V. Page Roster

| File | Master | Layout key | PowerPoint picker name | Visual character | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | Obsidian Hero | cover | Tech Launch Cover | 左文右轨非对称深色科技封面 | 标题、副标题、演讲者、日期 |
| `02_toc.svg` | Obsidian Content | agenda | Roadmap Agenda | 左侧四行青色指示条目录 + 右侧总览面板 | 页面标题、四个目录项、右侧对象区、页码 |
| `03_chapter.svg` | Obsidian Hero | section_header | Section Header | 发光描边编号方章 + 琥珀短横线章节过渡 | 章节号、章节标题、章节导语 |
| `04_content.svg` | Obsidian Content | title_content | Architecture Content | 页眉章节签 + 核心结论横幅 + 宽幅主画布 | 页面标题、章节名、关键结论、主内容对象、页码 |
| `05_ending.svg` | Obsidian Hero | closing | Tech Closing | 居中工程终端卡片与联系信息栏 | 致谢标题、结束寄语、联系信息 |
