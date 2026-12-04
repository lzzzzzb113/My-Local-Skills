# My-Local-Skills

本仓库收录本机 Codex 可用的个人技能、系统技能及已安装插件提供的技能。各技能目录保留 `SKILL.md` 和所需的引用、脚本、资源及代理配置。清单按本机 **2026-12-04** 的安装状态同步。

## 使用方法

直接描述任务，Codex 会按技能说明选择适用能力。指定调用时，在消息中写 `$skill-name` 并附上任务；下表提供可复制的示例。`caveman`、`ponytail` 支持斜杠命令；Hallmark 和 Impeccable 可在技能名后加操作与目标。

## 技能清单

共收录 **51 个不同技能**。插件技能位于 `codex-built-in/plugins/`，Codex 系统技能位于 `codex-built-in/system/`；个人技能位于仓库根目录。

| 类别 | Skill | 功能 | 调用示例 |
|---|---|---|---|
| Codex 工具 | `create-statusline` | 创建并启用 Codex CLI 的 MCP 状态栏。 | `$create-statusline` 创建显示 Git 分支的终端状态栏 |
| Codex 工具 | `node-repl-path-repair` | 修复 Windows 上 node_repl MCP 运行时路径失效问题。 | `$node-repl-path-repair` 修复 node_repl 启动错误 |
| Codex 工具 | `openai-docs` | 查询 Codex、ChatGPT Work 和 OpenAI API 文档。 | `$openai-docs` 解释 Codex 的技能调用方式 |
| 上下文管理 | `context-compression` | 压缩长任务上下文，保留决策、文件、风险和后续事项。 | `$context-compression` 把以上讨论整理成可恢复摘要 |
| 上下文管理 | `context-optimization` | 优化上下文预算、缓存、分区、检索范围和 token 使用。 | `$context-optimization` 优化此长任务的上下文检索 |
| 上下文管理 | `filesystem-context` | 用文件保存并按需检索长任务上下文和工具输出。 | `$filesystem-context` 为此任务建立文件化上下文 |
| 中文编辑 | `humanizer-zh` | 润色中文文本，减少空话和重复，同时保留事实与作者声音。 | `$humanizer-zh` 润色这段中文，保留事实和语气 |
| 其他 | `impeccable` | 设计、改进、评审和打磨网站、产品界面及原生移动界面。 | `$impeccable critique <页面>`；`$impeccable polish <页面>` |
| 其他 | `session-recap` | 总结任务结果、变更、验证情况和未完成事项。 | `$session-recap` 总结本会话的结果和未完成事项 |
| 其他 | `task-handoff` | 整理交给同事或新会话继续工作的状态信息。 | `$task-handoff` 为新会话整理交接信息 |
| 前端开发 | `markdown` | 为 assistant-ui/React 配置 Markdown、代码高亮、数学、Mermaid 和 Streamdown。 | `$markdown` 为 assistant-ui 消息接入代码高亮 |
| 办公文档 | `documents` | 创建、编辑和检查 Word 文档。 | `$documents` 创建并检查一份 Word 报告 |
| 办公文档 | `excel-live-control` | 控制当前打开的 Excel 工作簿。 | `$excel-live-control` 汇总当前工作簿的销售额 |
| 办公文档 | `pdf` | 阅读、创建、渲染和检查 PDF。 | `$pdf` 提取这份 PDF 的重点 |
| 办公文档 | `Presentations` | 创建和编辑演示文稿。 | `$Presentations` 制作一份项目汇报演示文稿 |
| 办公文档 | `Spreadsheets` | 创建、编辑、分析和可视化电子表格。 | `$Spreadsheets` 分析并汇总这个 XLSX 文件 |
| 办公文档 | `template-creator` | 从参考材料创建或更新可复用模板 skill。 | `$template-creator` 从参考文档创建可复用模板 |
| 开发与 Git | `brainstorming` | 先探索目标、用户需求和设计方向，再确定实施方案。 | `$brainstorming` 先帮我梳理这个功能的方案 |
| 开发与 Git | `codebase-recon` | 通过 Git 历史分析代码仓库热点、风险和开发趋势。 | `$codebase-recon` 分析当前仓库的热点和风险 |
| 开发与 Git | `dispatching-parallel-agents` | 将互不依赖的工作拆分并行处理。 | `$dispatching-parallel-agents` 并行处理这些独立任务 |
| 开发与 Git | `executing-plans` | 按已编写的实施计划执行任务。 | `$executing-plans` 按这份计划实施 |
| 开发与 Git | `finishing-a-development-branch` | 在改动完成后评估分支如何集成。 | `$finishing-a-development-branch` 帮我完成当前分支 |
| 开发与 Git | `gh-address-comments` | 检查并处理 GitHub PR 中未解决的审查意见。 | `$gh-address-comments` 处理这个 PR 的未解决评审意见 |
| 开发与 Git | `gh-fix-ci` | 诊断并修复 GitHub Actions 中失败的 PR 检查。 | `$gh-fix-ci` 排查这个 PR 的失败检查 |
| 开发与 Git | `github` | 通过 GitHub 连接器处理仓库、PR 和 issue 工作。 | `$github` 查看这个仓库近期的 PR 和 issue |
| 开发与 Git | `receiving-code-review` | 分析代码评审反馈并决定如何处理。 | `$receiving-code-review` 分析这条评审意见并处理 |
| 开发与 Git | `requesting-code-review` | 为重要改动请求并准备代码评审。 | `$requesting-code-review` 检查并评审当前改动 |
| 开发与 Git | `review-agent` | 只读审查指定改动，按优先级列出缺陷。 | `$review-agent` 只读审查当前改动并列出缺陷 |
| 开发与 Git | `subagent-driven-development` | 通过子代理按计划实现可并行任务。 | `$subagent-driven-development` 按计划并行实现任务 |
| 开发与 Git | `systematic-debugging` | 系统定位故障原因，再选择修复方法。 | `$systematic-debugging` 先定位这个错误的根因 |
| 开发与 Git | `test-driven-development` | 按测试驱动方式实现功能或修复缺陷。 | `$test-driven-development` 用测试驱动实现这个功能 |
| 开发与 Git | `using-git-worktrees` | 用 Git worktree 隔离功能开发或计划执行。 | `$using-git-worktrees` 为此功能创建隔离工作区 |
| 开发与 Git | `using-superpowers` | 加载并遵循 Superpowers 工作流技能。 | `$using-superpowers` 按适用的开发工作流处理此任务 |
| 开发与 Git | `verification-before-completion` | 在报告完成前运行必要检查并核实结果。 | `$verification-before-completion` 核实这些改动已完成 |
| 开发与 Git | `writing-plans` | 将规格拆成可执行的实现计划。 | `$writing-plans` 把这份需求拆成实施计划 |
| 开发与 Git | `writing-skills` | 创建、编辑或验证 agent skills。 | `$writing-skills` 创建一个用于代码审查的 skill |
| 开发与 Git | `yeet` | 发布本地改动：整理提交、推送分支并创建草稿 PR。 | `$yeet` 发布当前改动并创建草稿 PR |
| 技能管理 | `find-skills` | 搜索可用的 agent skills。 | `$find-skills` 查找适合 React 性能优化的 skill |
| 技能管理 | `geo-content-optimizer` | 迁移提示，指向上游的新技能位置。 | `$geo-content-optimizer` 查看迁移后的技能来源 |
| 技能管理 | `skill-creator` | 创建或更新 Codex skill。 | `$skill-creator` 创建一个用于整理会议纪要的 skill |
| 技能管理 | `skill-installer` | 从精选列表或 GitHub 安装 skill。 | `$skill-installer` 安装 GitHub 上的某个 skill |
| 数据库 | `neon-postgres-egress-optimizer` | 诊断并减少 Postgres 查询造成的过量取数和网络传输。 | `$neon-postgres-egress-optimizer` 排查数据库流量过高 |
| 桌面与浏览器 | `computer-use` | 控制 Windows 桌面应用。 | `$computer-use` 在桌面应用中打开并操作指定窗口 |
| 桌面与浏览器 | `control-chrome` | 使用现有 Chrome 标签页、登录状态和扩展完成浏览器任务。 | `$control-chrome` 查看当前 Chrome 标签并查找页面 |
| 求职申请 | `linkedin-apply-for-agents` | 按地区和用户条件处理 LinkedIn 求职申请；香港地区自动加 JobsDB。 | `$linkedin-apply-for-agents` 按指定地区和岗位范围求职 |
| 表达与编码 | `caveman` | 简洁直接地回答，保留技术事实；支持持续语气模式。 | `/caveman`；或 `$caveman` 简洁回答这个问题 |
| 表达与编码 | `ponytail` | 以最少且可靠的改动完成编码、重构、排错或评审。 | `/ponytail`、`/ponytail lite`；或 `$ponytail` 精简完成此改动 |
| 视觉与媒体 | `hallmark` | 按设计规范创建或重设计网页，避免常见的 AI 模板化界面。 | `$hallmark <页面需求>`；`$hallmark redesign <路径>`；`$hallmark audit <路径>` |
| 视觉与媒体 | `imagegen` | 生成或编辑栅格图像。 | `$imagegen` 生成一张符合此描述的插图 |
| 视觉与媒体 | `remotion-best-practices` | 在 React/Remotion 中构建视频与动态图形。 | `$remotion-best-practices` 按最佳实践制作视频片段 |
| 视觉与媒体 | `visualize` | 创建图表、交互可视化、模拟和示意图。 | `$visualize` 对比并可视化这些数据 |

## 目录说明

- 仓库根目录的个人技能对应 `~/.codex/skills/`；`hk-auto-apply/` 是 `linkedin-apply-for-agents/` 的旧目录兼容副本，不重复计数。
- `codex-built-in/system/` 保存 Codex 系统技能。
- `codex-built-in/plugins/` 保存本机插件及运行时中附带的技能；重复缓存只保留一份。
- [`SKILLS-USAGE.html`](SKILLS-USAGE.html) 提供交互式中文速查页。

同步范围为本机 `~/.codex/skills/` 和已安装的插件缓存技能。不会扫描 `.tmp` 下尚未安装的插件市场文件。
