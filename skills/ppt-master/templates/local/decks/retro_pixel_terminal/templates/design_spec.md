---
deck_id: retro_pixel_terminal
kind: deck
category: general
summary: 复古极客像素终端模板——CRT 磷光暗绿窗口、8-Bit 像素机器人监控台、Git Diff 红绿双栏与等宽命令行进度条，极适合 AI Coding、安全极客与黑客松分享。
keywords: [像素极客, 复古终端, Hacker, AICoding, 命令行]
primary_color: "#22C55E"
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
  04a_terminal_bench: ["{{PAGE_TITLE}}", "{{KPI_1}}", "{{KPI_2}}", "{{KPI_3}}", "{{PAGE_NUM}}"]
  04b_diff_split: ["{{PAGE_TITLE}}", "{{LEFT_TITLE}}", "{{LEFT_CONTENT}}", "{{RIGHT_TITLE}}", "{{RIGHT_CONTENT}}", "{{PAGE_NUM}}"]
  05_ending: ["{{THANK_YOU}}", "{{CLOSING_MESSAGE}}", "{{CONTACT_INFO}}"]
---

# 复古极客像素终端（Retro Pixel Terminal）— Design Specification

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | AI 编程工具分享、开源 CLI 项目演示、网络安全攻防复盘、游戏与极客文化闪电演讲 |
| Intended audiences and outcomes | 面向工程师与极客开发者；纯正终端命令行与 8-Bit 像素趣味瞬间拉满技术亲切感 |
| Delivery and reading assumptions | 高对比荧光绿/琥珀橙/青色配暗底扫描线，代码与基准指标一目了然 |
| Representative narrative/page roles | 含像素机器人终端封面、四关卡选择目录、模块加载章节页、SWE-bench 终端跑分页、Git Diff 红绿对照页与通关收尾页 |

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| CRT phosphor dark | #07110C | 全稿暗绿终端底色 |
| Matrix green | #22C55E | 窗口外框、状态顶栏、像素主图形与通过进度条 |
| Bright phosphor | #4ADE80 | 主标题与高亮命令行输出 |
| Amber warning | #F59E0B | 关卡编号、关键命令提示与联系信息 |
| Cyan telemetry | #06B6D4 | 次级指标与对比条 |
| Diff red | #EF4444 | 旧代码痛点栏顶条 |

## III. Typography

| Role | Font stack | Application |
| --- | --- | --- |
| Monospace Geek Stack | `Consolas, Microsoft YaHei, monospace` | 等宽极客代码风格混排微软雅黑 |

## IV. Signature Design Elements

- 全局模拟经典终端窗口顶栏（`root@ai-kernel:~/deck$` + 右上三色像素窗口键）与水平扫描暗格线。
- 封面内置纯矩形阵列拼装的 8-Bit 像素智能体头像与 ASCII 负载监控面板；对比页采用程序员秒懂的 `git diff` 红删绿增视觉隐喻。

## V. Page Roster

| File | Master | Layout key | PowerPoint picker name | Visual character | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | Retro CRT Terminal | cover | Retro Pixel Cover | 左侧命令行大标题 + 右侧 8-Bit 像素监控窗口 | 标题、副标题、作者、日期、像素监控区 |
| `02_toc.svg` | Retro CRT Terminal | agenda | Pixel Quest Select | 四色关卡选择窗口目录 | 页面标题、四项关卡议程、页码 |
| `03_chapter.svg` | Retro CRT Terminal | section_header | Pixel Level Loading | 模块加载弹窗配琥珀序数框 | 章节号、章节标题、章节导语 |
| `04a_terminal_bench.svg` | Retro CRT Terminal | terminal_bench | Terminal Telemetry and Bars | 三项终端指标 + 命令行跑分横条面板 | 页面标题、三项KPI、跑分面板、页码 |
| `04b_diff_split.svg` | Retro CRT Terminal | diff_split | Git Diff Split Console | 红框旧实现 vs 绿框重构后新实现 | 页面标题、左右栏标题与内容、页码 |
| `05_ending.svg` | Retro CRT Terminal | closing | Retro Game Clear Closing | EXIT CODE 0 通关弹窗致谢页 | 致谢标题、结束寄语、联系信息 |
