# Personal Template Library (`templates/local/`)

> 中文说明请查阅：[README_CN.md](./README_CN.md)

This directory stores the personal, version-controlled template library maintained on the `custom-templates` branch of [`luppiterw/ppt-master`](https://github.com/luppiterw/ppt-master/tree/custom-templates/skills/ppt-master/templates/local).

## 1. Zero-Conflict Git Architecture

Upstream (`hugohe3/ppt-master`) lists `/skills/ppt-master/templates/local/` in `.gitignore` and never commits files under this path. By force-tracking only pure-text source files inside `skills/ppt-master/templates/local/` on a dedicated branch without modifying `.gitignore` or any upstream-owned file, the set of paths touched by personal commits is strictly disjoint from upstream (`upstream_paths ∩ local_template_paths = ∅`).

| Branch | Role | Rule |
|---|---|---|
| `custom-templates` | Default local working branch (tracks `origin/custom-templates`) | Official codebase + force-tracked `skills/ppt-master/templates/local/**` sources |
| `main` | Pure mirror of official `hugohe3/ppt-master:main` | Fast-forward only; never commit personal changes here |
| `luppiterw` | Historical `v2.3.0` archive | Read-only archive; do not overwrite |

### Hard Invariants (For Humans and AI Agents)

1. **Never edit upstream-tracked files** (including `.gitignore`, `AGENTS.md`, `skills/ppt-master/scripts/**`, or built-in `skills/ppt-master/templates/{brands,styles,layouts,decks}/**`) when managing personal templates.
2. **Track source text only**: stage `templates/design_spec.md`, `templates/*.svg`, optional `images/*.svg`, `*_index.json`, and `README*.md` via `git add -f`.
3. **Never stage binary preview exports**: keep `**/exports/*_template_preview.pptx` local-only on disk. Any preview `.pptx` can be regenerated deterministically via `template_preview_pptx.py`.
4. **Keep Python execution inside the project virtual environment**: use `D:\Projects\GithubProjects\ppt-master\venv\Scripts\python.exe`.

## 2. Directory Layout

```text
skills/ppt-master/templates/local/
├── README.md                 # Architecture & AI/collaborator maintenance guide (English)
├── README_CN.md              # Complete maintenance guide (Chinese)
├── brands/
│   ├── brands_index.json
│   └── <brand_id>/templates/design_spec.md
├── styles/
│   ├── styles_index.json
│   └── <style_id>/templates/design_spec.md
├── layouts/
│   ├── layouts_index.json
│   └── <layout_id>/
│       ├── templates/{design_spec.md, *.svg}
│       └── exports/<layout_id>_template_preview.pptx   # local only, untracked
└── decks/
    ├── decks_index.json
    └── <deck_id>/
        ├── templates/{design_spec.md, *.svg}
        └── exports/<deck_id>_template_preview.pptx     # local only, untracked
```

## 3. Standard Operations

### Add or Update a Personal Template

1. Author or materialize the workspace under `skills/ppt-master/templates/local/<kind_dir>/<id>/` following `skills/ppt-master/workflows/create-template.md`.
2. Validate with zero errors and zero warnings:
   ```powershell
   & "D:\Projects\GithubProjects\ppt-master\venv\Scripts\python.exe" "D:\Projects\GithubProjects\ppt-master\skills\ppt-master\scripts\svg_quality_checker.py" "D:\Projects\GithubProjects\ppt-master\skills\ppt-master\templates\local\<kind_dir>\<id>\templates" --template-mode --canonical-authoring
   ```
3. For `layout` or `deck` workspaces, compile and verify the local review PPTX:
   ```powershell
   & "D:\Projects\GithubProjects\ppt-master\venv\Scripts\python.exe" "D:\Projects\GithubProjects\ppt-master\skills\ppt-master\scripts\template_preview_pptx.py" "D:\Projects\GithubProjects\ppt-master\skills\ppt-master\templates\local\<kind_dir>\<id>" --force
   ```
4. Register in the local index:
   ```powershell
   & "D:\Projects\GithubProjects\ppt-master\venv\Scripts\python.exe" "D:\Projects\GithubProjects\ppt-master\skills\ppt-master\scripts\register_template.py" <id> --kind <brand|style|layout|deck>
   ```
5. Stage source files only (using `-f` for newly created paths inside `templates/local/`), commit, and push to `custom-templates`:
   ```powershell
   git add -f skills/ppt-master/templates/local/<kind_dir>/<id>/templates skills/ppt-master/templates/local/<kind_dir>/*_index.json
   git commit -m "feat(local-templates): add or update <id>"
   git push origin custom-templates
   ```

### Remove a Personal Template

1. Delete `skills/ppt-master/templates/local/<kind_dir>/<id>/`.
2. Rebuild that kind's local index:
   ```powershell
   & "D:\Projects\GithubProjects\ppt-master\venv\Scripts\python.exe" "D:\Projects\GithubProjects\ppt-master\skills\ppt-master\scripts\register_template.py" --kind <brand|style|layout|deck> --rebuild-all
   ```
3. Commit the removal and updated `*_index.json` on `custom-templates` and push.

### Sync Latest Official Upstream Updates (Zero Conflict)

```powershell
git checkout custom-templates
git fetch upstream main
git rebase upstream/main
git push origin custom-templates --force-with-lease
```
