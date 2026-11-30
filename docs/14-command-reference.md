# 14 · 命令速查（Orca 1.4.279）

> 只列常用命令。完整参数以 `orca <cmd> --help` 和 `orca skills get <name>` 为准。
> 所有命令都支持 `--json`（Agent 场景优先用）。

## 启动 / 状态

```bash
orca open
orca status
orca serve --port 7777 --mobile-pairing
orca diagnostics memory --json
```

## 项目 / 仓库

```bash
orca repo list
orca repo add --path /abs/repo
orca repo add --path /abs/folder --kind folder
orca repo show --repo <selector>
orca repo set-base-ref --repo <selector> --ref origin/main
orca repo set --repo <selector> --external-worktree-visibility show
orca repo hide|unhide --repo <selector>
orca repo search-refs --repo <selector> --query main --limit 10
orca project list
orca project setups
```

## Worktree

```bash
orca worktree create --repo <selector> --name <n> --no-parent --agent <agent> --prompt "<task>" --json
orca worktree create --name <n> --parent-worktree active --agent <agent> --json
orca worktree list --json
orca worktree show --worktree <selector> --json
orca worktree current --json
orca worktree ps --json
orca worktree ps --agent-wait --json
orca worktree activate --worktree <selector> --json
orca worktree set --worktree <selector> --comment "..." --workspace-status in-review --unread --json
orca worktree rm --worktree <selector> [--force] --json
orca ports --worktree <selector> --json
orca workspace cleanup preview|run|report --json
```

## Agent / Terminal / File

```bash
orca agent installed --json
orca agent list --json
orca agent show <id> --json
orca agent read <id> --json
orca agent launch --agent <id> --worktree <selector> --prompt "..." --json

orca terminal list --worktree <selector> --json
orca terminal read --terminal <handle> [--screen] [--cursor <c> --limit <n>] --json
orca terminal send --terminal <handle> --text "..." --enter --json
orca terminal wait --terminal <handle> --for tui-idle --timeout-ms 300000 --json
orca terminal create --worktree active --title "Tests" --command "npm test" --json
orca terminal split --terminal <handle> --direction vertical --json
orca terminal switch|close --terminal <handle> --json

orca file open <path> --line <n> --worktree <selector> --json
orca file diff <path> [--staged] --worktree <selector> --json
orca file open-changed --mode diff --worktree <selector> --json
```

## 编排（Orchestration）

```bash
orca orchestration worker-start --environment local --spec "<task>" --worktree current --agent <agent>
orca orchestration send --to dispatch:<id> --type question|dispatch|merge_ready|handoff|status --subject "..." --body "..."
orca orchestration check --json
orca orchestration inbox --limit 50 --json
orca orchestration reply --id <message_id> --body "..."
orca orchestration task-create|task-list|task-update
orca orchestration dispatch
orca orchestration gate-create|gate-resolve
orca orchestration worker-read --dispatch <id>
orca orchestration worker-stop|worker-abandon|worker-release
orca claude-teams
```

## Automations / Bots

```bash
orca automations list|show|create|edit|remove|run|runs
orca automations create --name "..." --trigger daily --time 09:00 --prompt "..." --provider codex --repo <selector>
orca automations create --bot <name> --on "slack.mentioned in=C0123" --prompt "..." --results-to thread
orca automations trigger-options --bot <name> --json

orca bot list
orca bot create --offer --name <name> --purpose "<one sentence>"
orca bot connectors
orca bot connectors --offer slack|linear|github|google
orca bot reply --text "..."
orca bot chats
orca bot tools ...
```

## 内建浏览器

```bash
orca tab create --url <url> --json
orca tab list|current|switch|close --json
orca snapshot --interactive
orca click --element @e1 --json
orca fill --element @e5 --value "..." --json
orca keypress --key Enter --json
orca screenshot|full-screenshot --json
orca wait --text "..." --json
orca eval --expression "document.title" --json
orca tab annotations --page <id> --json
orca set device --name "iPhone 12" --json
```

## 模拟器 / Computer Use

```bash
orca emulator list|attach|tap|type|button|rotate
orca computer permissions --json
orca computer list-apps|list-windows --json
orca computer get-app-state --app <app> --json
orca computer click --app <app> --element-index <n> --json
orca computer set-value --app <app> --element-index <n> --value "..." --json
orca computer type-text --app <app> --text "..." --json
orca computer press-key --app <app> --key Return --json
```

## Plugins / Artifacts / Search / Accounts / Skills

```bash
orca plugin create|validate|inspect|install|enable|disable|open|shot
orca artifacts ...
orca search "<query>" --scope conversation --json
orca search --index-status --json
orca account add|list|select|rm
orca skills list
orca skills get <name>
orca skills install|update
```

## Hosts / Environments

```bash
orca host list --json
orca host rm --host ssh:<target-id> --json
orca environment add --name <name> --pairing-code "<code>" --json
orca environment list|show|status|update|rollback|stop
orca vm recipe doctor
orca vm env doctor
```

## 选择器

```bash
--repo id:<id> | name:<name> | path:/abs/path
--worktree id:<repoId>::<path> | name:<name> | path:/abs/path | branch:<branch> | issue:<n> | folder:<id> | active | current
--terminal <handle>
```

## 输出 / 连接

```bash
--json
--environment <id|name|local>
--pairing-code <code>
```
