# 个人模板库与零冲突分支维护指南（`templates/local/`）

> English version: [README.md](./README.md)

本目录存放当前仓库（[`luppiterw/ppt-master`](https://github.com/luppiterw/ppt-master/tree/custom-templates/skills/ppt-master/templates/local)）在 **`custom-templates`** 分支上独立维护的个人专属 PPT 模板资产，供团队成员与各类 AI 编程助手（Antigravity / Claude Code / Codex / Cursor）共同遵循。

---

## 一、为什么永远不会与官方仓库冲突？

1. **路径完全正交（0 交集）**  
   官方上游仓库（`hugohe3/ppt-master`）在根目录 `.gitignore` 中声明了 `/skills/ppt-master/templates/local/`，因此官方**永远不会**向本目录提交任何文件。
2. **官方文件零改动**  
   我们**不修改 `.gitignore` 或任何官方内置文件**，仅在 `custom-templates` 分支上通过 `git add -f` 显式跟踪 `skills/ppt-master/templates/local/` 下的纯文本模板源码（`.md` / `.svg` / `*_index.json`）。Git 规则中 `.gitignore` 仅忽略“未跟踪文件”，已被 `-f` 纳入跟踪的文件会正常参与版本控制，且在合并/变基官方更新时数学上不可能产生路径冲突。
3. **体积极致轻量**  
   所有个人模板均采用纯矢量 DrawingML 兼容 SVG + Markdown 编写，**不提交 `exports/*_template_preview.pptx` 二进制预览包**（预览包保留在本地磁盘随时查看，也可一键秒级重新生成），单套 6 页完整模板源码仅约 **25–42 KB**。

---

## 二、仓库三分支职责约定

| 分支名称 | 核心职责 | 操作原则 |
|---|---|---|
| **`custom-templates`** *(日常默认检出)* | **主力工作分支**：官方最新代码 + 本目录下的个人模板库 | 日常生成 PPT、新增/修改个人模板均在此分支进行；全局技能软链接直接读取此工作区 |
| `main` | 官方 `hugohe3/ppt-master:main` 纯净镜像 | 仅做 fast-forward 同步，绝不提交个人改动 |
| `luppiterw` | 早期 `v2.3.0` 历史归档备份 | 只读保留，不覆盖 |

> **远端地址说明**：
> - `origin`：`https://github.com/luppiterw/ppt-master.git`（个人 GitHub 仓库；若终端直连超时，推送时附加 `-c http.proxy=http://127.0.0.1:7897 -c https.proxy=http://127.0.0.1:7897`）
> - `upstream`：`https://atomgit.com/hugohe3/ppt-master.git`（官方高速镜像，国内直连免代理秒拉）

---

## 三、当前已收录个人模板总览（共 13 套）

| 类别 | 模板 ID | 页数 | 风格定位与适用场景 |
|---|---|---:|---|
| `deck` | `sketchnote_doodle_board` | 6 | **手绘视觉笔记涂鸦白板**：微抖动圆头手绘黑框、水彩马克笔刷痕、斜排线与小灯泡核心结论条（AI 科普/图解首选） |
| `deck` | `goodnotes_washi_journal` | 6 | **手账胶带水彩知识卡**：点阵方格内页、四色书签耳标、微倾斜和纸胶带与马卡龙便利贴（拆书/教程分享） |
| `deck` | `neobrutal_pop_studio` | 6 | **新粗野主义波普贴纸**：3px 粗黑描边、+7px 纯黑硬边错位投影与高饱和贴纸色块（独立开发/Hackathon 路演） |
| `deck` | `retro_pixel_terminal` | 6 | **复古极客像素终端**：CRT 磷光终端窗口、8-Bit 像素监控台与 Git Diff 红绿代码对照（AI Coding/极客技术秀） |
| `deck` | `oriental_ink_celadon` | 6 | **新中式水墨丹青雅集**：宣纸米白底、青绿叠染远山、朱砂篆刻方印与华文楷体书卷风（人文哲思/国潮品牌） |
| `deck` | `aurora_glass_keynote` | 6 | **极光流光毛玻璃发布会**：双径向极光聚光晕、半透明拟态玻璃卡片与三色激光束（AI 旗舰产品发布） |
| `deck` | `cyber_blueprint_hud` | 6 | **精密工程蓝图 HUD**：64px 坐标网格、四角准星与 45° 切角八边形装甲舱体（硬核底层架构/云原生） |
| `deck` | `neo_saas_bento_light` | 6 | **清透云端极简 SaaS**：纯白微雾底配柔和弥散光晕与微投影悬浮 Bento 大圆角白卡（现代亮色产品汇报/周会） |
| `deck` | `swiss_editorial_crimson` | 6 | **瑞士红黑国际主义画报**：直角硬朗网格、包豪斯红黑几何与满版朱红章节海报（先锋品牌与战略提案） |
| `deck` | `emerald_champagne_bp` | 6 | **翠微流金商业投研**：深祖母绿缎面渐变、香槟金双线菱章与微投影财务图表页（融资 BP/政企高端总结） |
| `layout` | `modular_bento_169` | 5 | **品牌中立 Bento 网格**：纯结构无配色绑定的模块化骨架，可任意叠加品牌色 |
| `brand` | `aurora_lab` | — | **极光工作室品牌规范**：靛蓝+脉冲青配色、字体栈与两枚纯矢量 SVG 徽标 |
| `style` | `ai_agent_showcase` | — | **AI 智能体工程路演表达风格**：工作流拓扑、确定性门禁与评测基准论证方法 |

---

## 四、日常高频操作速查（人机通用）

### 1. 使用个人模板生成新 PPT
- 直接在对话中指定模板 ID（例如 `sketchnote_doodle_board`、`aurora_glass_keynote` 等），或在默认流程 Stage 1 浏览器确认界面中的 **Local / 个人模板** 分组下直接勾选。
- 生成的具体业务 PPT 位于 `projects/<项目名>/`（已被 `.gitignore` 自动忽略，不会混入模板库）。

### 2. 新增或更新一套个人模板
1. 按 [`create-template.md`](../../workflows/create-template.md) 规范在 `skills/ppt-master/templates/local/<类别目录>/<模板ID>/` 下编写或导入模板。
2. 运行模板模式质量门禁（确保 `0 errors, 0 warnings`）：
   ```powershell
   & "D:\Projects\GithubProjects\ppt-master\venv\Scripts\python.exe" "D:\Projects\GithubProjects\ppt-master\skills\ppt-master\scripts\svg_quality_checker.py" "D:\Projects\GithubProjects\ppt-master\skills\ppt-master\templates\local\<类别目录>\<模板ID>\templates" --template-mode --canonical-authoring
   ```
3. 若为 `deck` 或 `layout`，生成并回读校验本地 PowerPoint 预览文件：
   ```powershell
   & "D:\Projects\GithubProjects\ppt-master\venv\Scripts\python.exe" "D:\Projects\GithubProjects\ppt-master\skills\ppt-master\scripts\template_preview_pptx.py" "D:\Projects\GithubProjects\ppt-master\skills\ppt-master\templates\local\<类别目录>\<模板ID>" --force
   ```
4. 注册更新本地索引 `*_index.json`：
   ```powershell
   & "D:\Projects\GithubProjects\ppt-master\venv\Scripts\python.exe" "D:\Projects\GithubProjects\ppt-master\skills\ppt-master\scripts\register_template.py" <模板ID> --kind <brand|style|layout|deck>
   ```
5. 仅将纯文本源码纳入 Git 并推送到 `custom-templates` 分支（切勿添加 `exports/*.pptx`）：
   ```powershell
   git add -f skills/ppt-master/templates/local/<类别目录>/<模板ID>/templates skills/ppt-master/templates/local/<类别目录>/*_index.json
   git commit -m "feat(local-templates): add or update <模板ID>"
   git -c http.proxy=http://127.0.0.1:7897 -c https.proxy=http://127.0.0.1:7897 push origin custom-templates
   ```

### 3. 删除某套不再需要的个人模板
```powershell
Remove-Item -Recurse -Force "D:\Projects\GithubProjects\ppt-master\skills\ppt-master\templates\local\<类别目录>\<模板ID>"
& "D:\Projects\GithubProjects\ppt-master\venv\Scripts\python.exe" "D:\Projects\GithubProjects\ppt-master\skills\ppt-master\scripts\register_template.py" --kind <brand|style|layout|deck> --rebuild-all
git add -u skills/ppt-master/templates/local/
git commit -m "chore(local-templates): remove <模板ID>"
git -c http.proxy=http://127.0.0.1:7897 -c https.proxy=http://127.0.0.1:7897 push origin custom-templates
```

### 4. 同步官方上游最新大版本（零冲突升级）
```powershell
git checkout custom-templates
git fetch upstream main
git rebase upstream/main
git -c http.proxy=http://127.0.0.1:7897 -c https.proxy=http://127.0.0.1:7897 push origin custom-templates --force-with-lease
```
若发现 `requirements.txt` 有新增依赖，再用虚拟环境执行一次安装即可：
```powershell
& "D:\Projects\GithubProjects\ppt-master\venv\Scripts\python.exe" -m pip install -r "D:\Projects\GithubProjects\ppt-master\requirements.txt"
```
