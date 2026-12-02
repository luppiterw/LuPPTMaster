# Hug Project

This file lets `hug_scripts` discover and understand `LuPPTMaster` without becoming
the source of truth for upstream PPT Master workflow contracts.

## Repo

- name: LuPPTMaster
- status: active
- updated: 2026-12-02
- vcs: git
- default_branch: custom-templates

## Workspace Profiles

```yaml
workspace:
  schema: "hug.workspace.v2"
  workspace_paths:
    - "LuPPTMaster"
  root_sets:
    - "luppiter-projects"
  root_sources:
    - "<workspace-root>/hug_scripts/project-tools/workspace-roots.md"
    - ".hug/local/workspace-roots.yaml"
  root_selection:
    - "If running inside this checkout, derive <workspace-root> by removing a matching workspace_paths suffix from the current path."
    - "Otherwise read root_sources and choose a profile matching the current OS/runtime."
    - "Use an existing root from roots."
    - "Prefer the current worktree when multiple roots match."
```

## Source Of Truth

- repository_overview: README.md
- cn_overview: README_CN.md
- agent_rules: AGENTS.md
- claude_rules: CLAUDE.md
- skill_entry: skills/ppt-master/SKILL.md
- personal_templates_guide: skills/ppt-master/templates/local/README.md
- personal_templates_guide_cn: skills/ppt-master/templates/local/README_CN.md

## Subprojects

| path | name | status source |
| --- | --- | --- |
| skills/ppt-master | PPT Master Core Skill & Converter Pipeline | skills/ppt-master/SKILL.md |
| skills/ppt-master/templates/local | Personal Pure-Vector Template Library (13 Templates) | skills/ppt-master/templates/local/README_CN.md |

## Entrypoints

- quality_check: `python skills/ppt-master/scripts/svg_quality_checker.py --help`
- register_template: `python skills/ppt-master/scripts/register_template.py --help`
- preview_template: `python skills/ppt-master/scripts/template_preview_pptx.py --help`
- attribution_guard: `python skills/ppt-master/scripts/attribution_guard.py`

## Hug Scan

- include:
  - README.md
  - README_CN.md
  - AGENTS.md
  - CLAUDE.md
  - .hug/project.md
  - skills/ppt-master/SKILL.md
  - skills/ppt-master/templates/local/
- exclude:
  - .git/
  - .hug/local/
  - venv/
  - notes/
  - projects/
  - __pycache__/

## Notes

- `custom-templates` tracks official `hugohe3/ppt-master` (`upstream/main`) plus zero-conflict personal overlay paths (`.hug/`, `.gitattributes`, `.editorconfig`, and `skills/ppt-master/templates/local/**`).
- `main` remains a pure fast-forward mirror of `upstream/main`; `luppiterw` preserves the historical `v2.3.0` archive.
