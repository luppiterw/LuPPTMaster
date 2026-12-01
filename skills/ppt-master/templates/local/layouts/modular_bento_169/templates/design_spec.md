---
layout_id: modular_bento_169
kind: layout
category: general
summary: Brand-neutral 16:9 Bento modular grid layout system with five reusable PowerPoint Layouts for covers, sections, asymmetric insights, KPI strips, and closings.
keywords: [bento, modular, grid, asymmetric, kpi, neutral]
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
page_types:
  - cover
  - chapter
  - bento_asymmetric
  - bento_kpi_grid
  - ending
placeholders:
  01_cover: ["{{TITLE}}", "{{SUBTITLE}}", "{{AUTHOR}}", "{{DATE}}"]
  02_chapter: ["{{CHAPTER_NUM}}", "{{CHAPTER_TITLE}}", "{{CHAPTER_DESC}}"]
  03a_bento_asymmetric: ["{{PAGE_TITLE}}", "{{CONTENT_AREA}}", "{{KEY_MESSAGE}}", "{{SIDE_NOTE}}", "{{PAGE_NUM}}"]
  03b_bento_kpi_grid: ["{{PAGE_TITLE}}", "{{KPI_1}}", "{{KPI_2}}", "{{KPI_3}}", "{{CONTENT_AREA}}", "{{PAGE_NUM}}"]
  04_ending: ["{{THANK_YOU}}", "{{CLOSING_MESSAGE}}", "{{CONTACT_INFO}}"]
---

# Modular Bento 16:9 — Design Specification

## IV. Signature Design Elements

Modular Bento 16:9 provides a brand-neutral architectural grid organized around rounded Bento containers with consistent 20 px inter-card gutters. Neutral grayscale fills in the prototype exist solely to reveal container hierarchy and slot boundaries; downstream Brand, Style, or project-specific palettes supply final color, typography, and icon identity.

| Element | Template-specific behavior |
|---|---|
| Outer structural frame | One shared Master canvas (`#F8FAFC`) with a subtle 32×24 px rounded boundary (`rx="20"`) anchors all five Layouts to an identical outer margin. |
| 20 px Bento gutter rhythm | Adjacent structural tiles maintain uniform 20 px horizontal and vertical separation so dense multi-zone pages read cleanly without heavy dividers. |
| Header bar discipline | Content Layouts share an 84 px top Bento header bar containing left-aligned page title and right-aligned slide number, freeing a 520 px workspace zone below. |
| Asymmetric & KPI alternation | Content pages pair a 2/3 hero + 1/3 stacked rail Layout (`bento_asymmetric`) with a 3-KPI top strip + wide canvas Layout (`bento_kpi_grid`) to prevent repetitive slide rhythm. |
| Upper-left slot entry | All body, KPI, and object slots anchor text at the upper-left inside explicit `data-pptx-bounds`; center alignment is reserved strictly for chapter numerals and closing statements. |

## V. Page Roster

| SVG | Layout key | PowerPoint picker name | Purpose |
|---|---|---|---|
| `01_cover.svg` | `bento_cover` | Bento Cover | Asymmetric two-column Bento cover with primary title tile, geometric visual tile, and metadata tile |
| `02_chapter.svg` | `bento_section` | Bento Section Header | Split numeral tile on the left paired with section title and summary tile on the right |
| `03a_bento_asymmetric.svg` | `bento_asymmetric` | Asymmetric Hero and Rail | Dominant two-thirds evidence region paired with two stacked right-hand takeaway cards |
| `03b_bento_kpi_grid.svg` | `bento_kpi_grid` | Three-KPI Strip and Canvas | Three equal top KPI summary tiles over a full-width lower content canvas |
| `04_ending.svg` | `bento_closing` | Bento Closing | Wide closing statement tile paired with a dedicated lower contact-information strip |
