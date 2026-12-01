# My-Local-Skills

本仓库整理了本机 Codex 的本地 skills，并提供中文功能说明与调用速查。各 skill 的 `SKILL.md` 和所需的 `references/`、`scripts/`、`tests/`、`agents/` 等文件均保留。

## 如何使用

- **自动选择：**直接描述任务，Codex 会根据 skill 的名称、说明和任务相关性选择匹配项；具体是否自动触发取决于当前 Codex 环境。
- **指定 skill：**在消息中输入 `$skill-name`，然后描述任务，例如：`$codebase-recon 分析这个仓库的高风险文件`。
- **快捷命令：**部分 skill 还提供斜杠命令，例如 `/ponytail ultra`。各指令的功能见下表和 [`SKILLS-USAGE.html`](SKILLS-USAGE.html)。

## 本机 skills

| Skill | 功能 | 调用示例 |
|---|---|---|
| `caveman` | 简洁回答，保留技术事实；可切换持续语气模式。 | `$caveman`、`/caveman`、`/caveman ultra`；退出：`normal mode` |
| `codebase-recon` | 分析 Git 历史中的代码热点、风险文件、贡献者和开发趋势。 | `$codebase-recon` |
| `context-compression` | 压缩长对话，同时保留决策、文件、风险和后续事项。 | `$context-compression` |
| `context-optimization` | 优化上下文预算、检索范围、内容分区及 token 使用。 | `$context-optimization` |
| `filesystem-context` | 用文件保存并按需检索长任务的上下文和工具输出。 | `$filesystem-context` |
| `find-skills` | 按需求搜索可安装的 agent skills。 | `$find-skills` |
| `humanizer-zh` | 编辑中文文章、评论和文档，去除空话、重复及模板化表达，同时保留事实、确定程度和作者声音。 | `$humanizer-zh` |
| `geo-content-optimizer` | 迁移提示，指向该 skill 的新上游位置。 | `$geo-content-optimizer` |
| `Markdown` | 在 assistant-ui/React 消息组件中配置 Markdown、代码高亮、数学公式、Mermaid 或 Streamdown。 | `$markdown` |
| `neon-postgres-egress-optimizer` | 诊断并减少 Postgres 查询过量取数和网络传输。 | `$neon-postgres-egress-optimizer` |
| `node-repl-path-repair` | 修复 Windows 上 node_repl MCP 的失效运行时路径。 | `$node-repl-path-repair` |
| `ponytail` | 用最小可靠改动完成编码、重构或排错。 | `/ponytail`、`/ponytail lite`、`/ponytail ultra`；退出：`normal mode` |
| `linkedin-apply-for-agents` | 按投递地区使用 LinkedIn；香港地区自动加 JobsDB。先收集简历、地区、岗位范围和求职条件，再按限制搜索、投递、去重并跟踪。 | `$linkedin-apply-for-agents` 或 `$hk-auto-apply` |
| `session-recap` | 总结会话或任务的结果、变更、验证和未完成事项。 | `$session-recap` |
| `task-handoff` | 整理可供同事或新会话继续工作的交接信息。 | `$task-handoff` |

> 文件夹 `Markdown` 的 skill 名为小写 `markdown`；显式调用用 `$markdown`。此 skill 主要服务于 assistant-ui 前端开发，不是通用 Markdown 写作技能。
>
> 本地 `geo-content-optimizer` 是迁移说明；请查看其 `SKILL.md` 获取新上游地址。

## 目录结构

```text
My-Local-Skills/
├── README.md
├── SKILLS-USAGE.html
├── caveman/
├── codebase-recon/
├── context-compression/
├── context-optimization/
├── filesystem-context/
├── find-skills/
├── geo-content-optimizer/
├── humanizer-zh/
├── Markdown/
├── neon-postgres-egress-optimizer/
├── node-repl-path-repair/
├── ponytail/
├── linkedin-apply-for-agents/
├── session-recap/
└── task-handoff/
```

本仓库包含 `C:\Users\32700\.codex\skills` 下的 13 个非 `.system` skill 文件夹，以及后续从 GitHub 安装的 `linkedin-apply-for-agents` 和 `humanizer-zh`。`.system` skills 由 Codex 安装程序管理，未复制进仓库。
