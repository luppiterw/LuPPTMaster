# Personal Template Library (`templates/local/`)

> 中文说明请查阅：[README_CN.md](./README_CN.md)

This directory stores the personal, version-controlled template library maintained on the `custom-templates` branch of [`luppiterw/LuPPTMaster`](https://github.com/luppiterw/LuPPTMaster/tree/custom-templates/skills/ppt-master/templates/local).

## 1. Zero-Conflict Git Architecture

Upstream (`hugohe3/ppt-master`) lists `/skills/ppt-master/templates/local/` in `.gitignore` and never commits files under this path. By force-tracking only pure-text source files inside `skills/ppt-master/templates/local/` on a dedicated branch without modifying `.gitignore` or any upstream-owned file, the set of paths touched by personal commits is strictly disjoint from upstream (`upstream_paths ∩ local_template_paths = ∅`).

| Branch | Role | Rule |
|---|---|---|
| `custom-templates` | Default local working branch (tracks `origin/custom-templates`, mirrored to `gitcode`) | Official codebase + force-tracked `skills/ppt-master/templates/local/**` sources |
| `main` | Pure mirror of official `hugohe3/ppt-master:main` | Fast-forward only; never commit personal changes here |
| `luppiterw` | Historical `v2.3.0` archive | Read-only archive; do not overwrite |

> **Remotes**: `origin` (`ssh://git@ssh.github.com:443/luppiterw/LuPPTMaster.git`), `gitcode` (`git@gitcode.com:ImageOrg/LuPPTMaster.git`), and read-only `upstream` (`https://atomgit.com/hugohe3/ppt-master.git` / `upstream-github`).

### Hard Invariants (For Humans and AI Agents)

1. **Never edit upstream-tracked files** (including `.gitignore`, `AGENTS.md`, `skills/ppt-master/scripts/**`, or built-in `skills/ppt-master/templates/{brands,styles,layouts,decks}/**`) when managing personal templates.
2. **Track source text only**: stage `templates/design_spec.md`, `templates/*.svg`, optional `images/*.svg`, `*_index.json`, and `README*.md` via `git add -f`.
3. **Never stage binary preview exports**: keep `**/exports/*_template_preview.pptx` local-only on disk. Any preview `.pptx` can be regenerated deterministically via `template_preview_pptx.py`.
4. **Keep Python execution inside the project virtual environment**: use `<workspace-root>/LuPPTMaster/venv/Scripts/python.exe`.

## 2. Installed Template Catalog (13 Workspaces)

| Kind | Template ID | Pages | Visual Direction & Best Fit |
|---|---|---:|---|
| `deck` | `sketchnote_doodle_board` | 6 | Hand-drawn whiteboard sketchnote with organic ink boxes, pastel marker swipes, pencil hatching, and lightbulb takeaway bar |
| `deck` | `goodnotes_washi_journal` | 6 | Dot-grid study journal with colorful right binder tabs, tilted washi tape strips, and pastel sticky notes |
| `deck` | `neobrutal_pop_studio` | 6 | Neo-brutalist maker showcase with 3px black borders, solid offset hard shadows, and high-saturation pop stickers |
| `deck` | `retro_pixel_terminal` | 6 | Retro CRT phosphor terminal with 8-bit pixel monitor art, ASCII load bars, and red/green diff comparison |
| `deck` | `oriental_ink_celadon` | 6 | Xuan-paper oriental ink landscape with layered celadon mountains, cinnabar red seals, and calligraphic serif type |
| `deck` | `aurora_glass_keynote` | 6 | Dark flagship keynote with dual radial aurora spotlights, diagonal faux-glass cards, and tri-color laser ribbon |
| `deck` | `cyber_blueprint_hud` | 6 | Engineering CAD 64px grid with optical corner reticles, 45-degree chamfered HUD bays, and system topology schematics |
| `deck` | `neo_saas_bento_light` | 6 | Crisp light SaaS Bento grid over soft pastel radial mesh washes with subtle elevation shadows |
| `deck` | `swiss_editorial_crimson` | 6 | Sharp zero-radius Swiss international grid with Bauhaus crimson geometry and full-bleed crimson section posters |
| `deck` | `emerald_champagne_bp` | 6 | Deep imperial emerald satin paired with double champagne-gold frames, faceted crests, and executive financial exhibits |
| `layout` | `modular_bento_169` | 5 | Brand-neutral 16:9 Bento structural grid ready to pair with any Brand or custom palette |
| `brand` | `aurora_lab` | — | Indigo & pulse-cyan technical studio identity preset with two pure-vector SVG marks |
| `style` | `ai_agent_showcase` | — | AI agent & engineering showcase method focusing on pipelines, guardrails, and benchmark trade-offs |

## 3. Directory Layout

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

## 4. Standard Operations

### Add or Update a Personal Template

1. Author or materialize the workspace under `skills/ppt-master/templates/local/<kind_dir>/<id>/` following `skills/ppt-master/workflows/create-template.md`.
2. Validate with zero errors and zero warnings:
   ```powershell
   & "<workspace-root>/LuPPTMaster/venv/Scripts/python.exe" "<workspace-root>/LuPPTMaster/skills/ppt-master\scripts\svg_quality_checker.py" "<workspace-root>/LuPPTMaster/skills/ppt-master\templates\local\<kind_dir>\<id>\templates" --template-mode --canonical-authoring
   ```
3. For `layout` or `deck` workspaces, compile and verify the local review PPTX:
   ```powershell
   & "<workspace-root>/LuPPTMaster/venv/Scripts/python.exe" "<workspace-root>/LuPPTMaster/skills/ppt-master\scripts\template_preview_pptx.py" "<workspace-root>/LuPPTMaster/skills/ppt-master\templates\local\<kind_dir>\<id>" --force
   ```
4. Register in the local index:
   ```powershell
   & "<workspace-root>/LuPPTMaster/venv/Scripts/python.exe" "<workspace-root>/LuPPTMaster/skills/ppt-master\scripts\register_template.py" <id> --kind <brand|style|layout|deck>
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
   & "<workspace-root>/LuPPTMaster/venv/Scripts/python.exe" "<workspace-root>/LuPPTMaster/skills/ppt-master\scripts\register_template.py" --kind <brand|style|layout|deck> --rebuild-all
   ```
3. Commit the removal and updated `*_index.json` on `custom-templates` and push.

### Sync Latest Official Upstream Updates (Zero Conflict)

```powershell
git checkout custom-templates
git fetch upstream main
git rebase upstream/main
git push origin custom-templates --force-with-lease
git push gitcode custom-templates --force-with-lease
```
