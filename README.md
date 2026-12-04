# My-Local-Skills

本仓库收录本机 Codex 可用的个人技能、系统技能及已安装插件提供的技能。各技能目录保留 `SKILL.md` 和所需的引用、脚本、资源及代理配置。清单按本机 **2026-12-04** 的安装状态同步。

## 使用方法

直接描述任务，Codex 会按技能说明选择适用能力。需要指定时可使用 `$skill-name`，例如 `$impeccable`。`caveman` 和 `ponytail` 还提供 `/caveman`、`/ponytail` 快捷命令。执行细节以对应 `SKILL.md` 为准。

## 技能清单

共收录 **51 个不同技能**。插件技能位于 `codex-built-in/plugins/`，Codex 系统技能位于 `codex-built-in/system/`；个人技能位于仓库根目录。

| 类别 | Skill | 功能 |
|---|---|---|
| Codex 工具 | `create-statusline` | 创建并启用 Codex CLI 的 MCP 状态栏。 |
| Codex 工具 | `node-repl-path-repair` | 修复 Windows 上 node_repl MCP 运行时路径失效问题。 |
| Codex 工具 | `openai-docs` | 查询 Codex、ChatGPT Work 和 OpenAI API 文档。 |
| 上下文管理 | `context-compression` | 压缩长任务上下文，保留决策、文件、风险和后续事项。 |
| 上下文管理 | `context-optimization` | 优化上下文预算、缓存、分区、检索范围和 token 使用。 |
| 上下文管理 | `filesystem-context` | 用文件保存并按需检索长任务上下文和工具输出。 |
| 中文编辑 | `humanizer-zh` | 润色中文文本，减少空话和重复，同时保留事实与作者声音。 |
| 其他 | `impeccable` | 设计、改进、评审和打磨网站、产品界面及原生移动界面。 |
| 其他 | `session-recap` | 总结任务结果、变更、验证情况和未完成事项。 |
| 其他 | `task-handoff` | 整理交给同事或新会话继续工作的状态信息。 |
| 前端开发 | `markdown` | 为 assistant-ui/React 配置 Markdown、代码高亮、数学、Mermaid 和 Streamdown。 |
| 办公文档 | `documents` | 创建、编辑和检查 Word 文档。 |
| 办公文档 | `excel-live-control` | 控制当前打开的 Excel 工作簿。 |
| 办公文档 | `pdf` | 阅读、创建、渲染和检查 PDF。 |
| 办公文档 | `Presentations` | 创建和编辑演示文稿。 |
| 办公文档 | `Spreadsheets` | 创建、编辑、分析和可视化电子表格。 |
| 办公文档 | `template-creator` | 从参考材料创建或更新可复用模板 skill。 |
| 开发与 Git | `brainstorming` | 先探索目标、用户需求和设计方向，再确定实施方案。 |
| 开发与 Git | `codebase-recon` | 通过 Git 历史分析代码仓库热点、风险和开发趋势。 |
| 开发与 Git | `dispatching-parallel-agents` | 将互不依赖的工作拆分并行处理。 |
| 开发与 Git | `executing-plans` | 按已编写的实施计划执行任务。 |
| 开发与 Git | `finishing-a-development-branch` | 在改动完成后评估分支如何集成。 |
| 开发与 Git | `gh-address-comments` | 检查并处理 GitHub PR 中未解决的审查意见。 |
| 开发与 Git | `gh-fix-ci` | 诊断并修复 GitHub Actions 中失败的 PR 检查。 |
| 开发与 Git | `github` | 通过 GitHub 连接器处理仓库、PR 和 issue 工作。 |
| 开发与 Git | `receiving-code-review` | 分析代码评审反馈并决定如何处理。 |
| 开发与 Git | `requesting-code-review` | 为重要改动请求并准备代码评审。 |
| 开发与 Git | `review-agent` | 只读审查指定改动，按优先级列出缺陷。 |
| 开发与 Git | `subagent-driven-development` | 通过子代理按计划实现可并行任务。 |
| 开发与 Git | `systematic-debugging` | 系统定位故障原因，再选择修复方法。 |
| 开发与 Git | `test-driven-development` | 按测试驱动方式实现功能或修复缺陷。 |
| 开发与 Git | `using-git-worktrees` | 用 Git worktree 隔离功能开发或计划执行。 |
| 开发与 Git | `using-superpowers` | 加载并遵循 Superpowers 工作流技能。 |
| 开发与 Git | `verification-before-completion` | 在报告完成前运行必要检查并核实结果。 |
| 开发与 Git | `writing-plans` | 将规格拆成可执行的实现计划。 |
| 开发与 Git | `writing-skills` | 创建、编辑或验证 agent skills。 |
| 开发与 Git | `yeet` | 发布本地改动：整理提交、推送分支并创建草稿 PR。 |
| 技能管理 | `find-skills` | 搜索可用的 agent skills。 |
| 技能管理 | `geo-content-optimizer` | 迁移提示，指向上游的新技能位置。 |
| 技能管理 | `skill-creator` | 创建或更新 Codex skill。 |
| 技能管理 | `skill-installer` | 从精选列表或 GitHub 安装 skill。 |
| 数据库 | `neon-postgres-egress-optimizer` | 诊断并减少 Postgres 查询造成的过量取数和网络传输。 |
| 桌面与浏览器 | `computer-use` | 控制 Windows 桌面应用。 |
| 桌面与浏览器 | `control-chrome` | 使用现有 Chrome 标签页、登录状态和扩展完成浏览器任务。 |
| 求职申请 | `linkedin-apply-for-agents` | 按地区和用户条件处理 LinkedIn 求职申请；香港地区自动加 JobsDB。 |
| 表达与编码 | `caveman` | 简洁直接地回答，保留技术事实；支持持续语气模式。 |
| 表达与编码 | `ponytail` | 以最少且可靠的改动完成编码、重构、排错或评审。 |
| 视觉与媒体 | `hallmark` | 按设计规范创建或重设计网页，避免常见的 AI 模板化界面。 |
| 视觉与媒体 | `imagegen` | 生成或编辑栅格图像。 |
| 视觉与媒体 | `remotion-best-practices` | 在 React/Remotion 中构建视频与动态图形。 |
| 视觉与媒体 | `visualize` | 创建图表、交互可视化、模拟和示意图。 |

## 目录说明

- 仓库根目录的个人技能对应 `~/.codex/skills/`；`hk-auto-apply/` 是 `linkedin-apply-for-agents/` 的旧目录兼容副本，不重复计数。
- `codex-built-in/system/` 保存 Codex 系统技能。
- `codex-built-in/plugins/` 保存本机插件及运行时中附带的技能；重复缓存只保留一份。
- [`SKILLS-USAGE.html`](SKILLS-USAGE.html) 提供交互式中文速查页。

同步范围为本机 `~/.codex/skills/` 和已安装的插件缓存技能。不会扫描 `.tmp` 下尚未安装的插件市场文件。
