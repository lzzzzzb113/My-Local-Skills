---
name: node-repl-path-repair
description: >
  Repair Codex node_repl MCP startup failures caused by stale WindowsApps or
  versioned runtime paths (os error 3 / path not found). Use when node_repl MCP
  fails to start, config points at missing OpenAI.Codex_* paths, or after Codex
  app upgrades. Runs the stable junction repair under ~/.codex/stable.
---

# node-repl path repair

## Problem

Codex writes absolute versioned paths into `~/.codex/config.toml` for
`mcp_servers.node_repl`. After an upgrade those paths disappear and MCP startup
fails with "系统找不到指定的路径" / os error 3.

## Permanent local fix already installed

- Stable junctions: `~/.codex/stable/current-bin`, `~/.codex/stable/current-cli-dir`
- Repair script: `~/.codex/stable/tools/repair-node-repl.ps1`
- Optional launcher: `~/.codex/stable/node_repl.cmd`
- Config should point at the stable paths, not `D:\WindowsApps\OpenAI.Codex_*`

## When activated

1. Run repair with config rewrite:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "$env:USERPROFILE\.codex\stable\tools\repair-node-repl.ps1" -UpdateConfig
```

2. Confirm paths exist:

```powershell
Test-Path "$env:USERPROFILE\.codex\stable\current-bin\node_repl.exe"
Test-Path "$env:USERPROFILE\.codex\stable\current-cli-dir\codex.exe"
Select-String -Path "$env:USERPROFILE\.codex\config.toml" -Pattern 'command =|CODEX_CLI_PATH|NODE_REPL_NODE'
```

3. Smoke-test MCP initialize if needed (stdio JSON-RPC `initialize`).

4. Tell the user to restart Codex so MCP reloads config.

## Rules

- Prefer `LocalAppData\OpenAI\Codex\runtimes\cua_node\*\bin` over Appx `WindowsApps` (Appx often returns Access Denied when spawned outside the package).
- Prefer stable junction paths in config so upgrades only need re-pointing junctions.
- Do not hardcode a single `OpenAI.Codex_VERSION` path again.
- Keep other user config keys intact; only rewrite node_repl command/env paths and app version.
