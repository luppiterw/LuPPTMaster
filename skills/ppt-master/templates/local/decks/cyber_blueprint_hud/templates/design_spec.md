---
deck_id: cyber_blueprint_hud
kind: deck
category: general
summary: 精密工程蓝图 HUD 模板——深海 CAD 64px 坐标网格、四角准星框、45° 切角装甲多边形舱体与电光青/战术黄遥测面板，适用于底层系统架构、芯片与自动驾驶汇报。
keywords: [工程蓝图, HUD装甲, 系统架构, 云原生, 硬核研发]
primary_color: "#00E5FF"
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
  04a_system_topology: ["{{PAGE_TITLE}}", "{{KEY_MESSAGE}}", "{{SOURCE}}", "{{PAGE_NUM}}"]
  04b_pipeline_compare: ["{{PAGE_TITLE}}", "{{LEFT_TITLE}}", "{{LEFT_CONTENT}}", "{{RIGHT_TITLE}}", "{{RIGHT_CONTENT}}", "{{PAGE_NUM}}"]
  05_ending: ["{{THANK_YOU}}", "{{CLOSING_MESSAGE}}", "{{CONTACT_INFO}}"]
---

# 精密工程蓝图 HUD（Cyber Blueprint HUD）— Design Specification

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | 分布式底层架构评审、算力集群调度设计、自动驾驶/机器人控制栈、安全基础设施汇报 |
| Intended audiences and outcomes | 面向架构师、SRE 与硬核工程团队；精准传达拓扑层次、延迟预算与高可用设计边界 |
| Delivery and reading assumptions | 64px 工程坐标网格配合切角多边形容器，结构极其规整严谨 |
| Representative narrative/page roles | 含雷达准星封面、四模块切角目录、切角序数章节页、三段式网关调度架构页、双舱技术选型页与指挥台收尾页 |

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| CAD deep navy | #071324 | 工程蓝图深底 |
| Bay surface | #0C1E36 | 45° 切角多边形舱体填充 |
| Electric cyan | #00E5FF | 准星角标、主拓扑连线与推荐舱描边 |
| Tactical amber | #FBBF24 | 核心调度焦点、结论提示条与预警标注 |
| Ice white | #ECF8FF | 主标题与关键架构文字 |

## III. Typography

| Role | Font stack | Application |
| --- | --- | --- |
| Engineering Sans & Mono | `Microsoft YaHei, Consolas, Segoe UI, sans-serif` | 硬朗中文标题搭配等宽工程编号 |

## IV. Signature Design Elements

- 摒弃常规圆角框，全系采用八顶点 45° 切角多边形（`<polygon>`）构建装甲级 HUD 工程舱体，配四角 `L` 形光学准星与 `64px` 精确网格。

## V. Page Roster

| File | Master | Layout key | PowerPoint picker name | Visual character | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | Cyber Blueprint HUD | cover | Chamfered HUD Cover | 切角主舱 + 雷达十字准星拓扑封面 | 标题、副标题、作者、日期、遥测区 |
| `02_toc.svg` | Cyber Blueprint HUD | agenda | HUD Pipeline Modules | 四个切角工程模块目录 | 页面标题、四模块标题、页码 |
| `03_chapter.svg` | Cyber Blueprint HUD | section_header | Blueprint HUD Section | 切角巨舱配战术黄编号框 | 章节号、章节标题、章节导语 |
| `04a_system_topology.svg` | Cyber Blueprint HUD | system_topology | HUD Architecture Schematic | 结论条 + 三级接入/调度/校验拓扑图 | 页面标题、关键结论、拓扑区、来源、页码 |
| `04b_pipeline_compare.svg` | Cyber Blueprint HUD | pipeline_compare | HUD Dual Engineering Bays | 左右双切角工程舱架构对比 | 页面标题、左右舱标题与内容、页码 |
| `05_ending.svg` | Cyber Blueprint HUD | closing | HUD Command Closing | 居中切角指挥舱收尾页 | 致谢标题、结束寄语、联系信息 |
