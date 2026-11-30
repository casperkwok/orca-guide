# 06 · Bots 与 Automations：从「人派活」到「事件派活」

这一层是 Orca 和普通终端工具的真正分水岭。

## 两个概念

| 概念 | 是什么 | 触发方式 |
|---|---|---|
| **Automation** | 一个定时的 Orca prompt，用指定 provider 跑在「每次新建的 worktree」或「已有 workspace」上 | 时间 / 事件 / 一次性提醒 |
| **Bot** | 一个常驻助手：有自己的文件夹、记忆、连接器、Home Chat | 人找它 / Automation 调它 / Slack、Linear、GitHub 等事件唤醒它 |

关系：

```text
事件（GitHub CI 失败 / PR 打开 / Slack 提到 / webhook）
  → Bot 被唤醒
  → 起 worktree / 读现场 / 改代码 / 跑测试
  → 开 PR / 回报 thread
  → 需要人拍板时进 Needs you
```

## Automation 基础

```bash
orca automations list --json
orca automations show <id> --json
orca automations run <id> --json
orca automations runs --id <id> --json
orca automations edit <id> ...
orca automations remove <id> --json
```

创建例子：

```bash
# 每天 09:00 review 仓库变更
orca automations create \
  --name "Daily review" \
  --trigger daily --time 09:00 \
  --prompt "Review open changes; list risks and missing tests" \
  --provider codex \
  --repo id:<repoId> --json

# 工作日 09:30，在已有 workspace 里继续同一个会话
orca automations create \
  --name "Weekday triage" \
  --trigger "0 9 * * 1-5" \
  --prompt "Triage issues" \
  --provider claude \
  --workspace active --reuse-session --json
```

触发语法：

- `hourly` / `daily` / `weekdays` / `weekly`
- 5 段 cron
- RRULE（`FREQ=DAILY|WEEKLY` + `BYDAY` / `BYHOUR` / `BYMINUTE`）
- `--time HH:MM` 配 daily/weekdays/weekly
- `--day 0-6`（周日 = 0）配 weekly

其他有用 flag：

| Flag | 作用 |
|---|---|
| `--precheck <cmd>` | 定时跑之前先跑一个 shell 命令；退出码 0 才继续 |
| `--disabled` | 先建但不启用；测试期用 |
| `--setup run\|skip` | 每次新建 worktree 是否跑仓库 setup |
| `--extra-agent-args` | 给新会话加模型/强度参数 |
| `--once --by <ISO>` | 一次性提醒 |
| `--on "<source>.<event> ..."` | 事件触发（bot automation） |
| `--results-to` | 结果回到 thread / chat / channel / linear / none |

## Bot：第一个 Bot 的 bootstrap 问题

这是官方文档没强调、但我们实际卡住的地方。

**第一个 Bot 不能在 CLI 里创建。** `orca bot create` 必须从「某个 Bot 的 chat」里发起；没有 Bot，就没有这个 chat。所以：

1. 先在 Orca UI 里建第一个 Bot；
2. 之后才可以用 CLI / chat 让它创建更多 Bot。

UI 入口：

```text
左侧 Bots 区 → New bot
```

填：

- **Name**：`ci-fixer`
- **Identity**：它是谁、做什么（会写进 SOUL.md 第一行）
- **Computer**：Local Mac 或远端
- **Agent**：Claude / Codex / …
- **Template**：可选

建完后进入它的 Home Chat。

## Orca Cloud：GitHub 事件的前置

核心本地功能不需要登录。但 **GitHub 事件、部分 connectors、移动端推送**走 Orca Cloud。第一次接 GitHub 时会出现：

```text
GitHub connects through Orca Cloud. Sign in to Orca to continue.
```

点 Connect 后会产生一个 `login.onorca.dev` 的链接，并打开浏览器。注意：

- 这个链接带一个 **本地回调端口**（形如 `127.0.0.1:<port>/auth/callback`）；
- 回调只在该登录流程存活期间有效；
- 如果你复制链接、过一会儿才打开，可能遇到 `ERR_CONNECTION_REFUSED`；
- 处理：重新发起 connector 流程，拿到新链接后**立即**在原浏览器里完成；
- GitHub 本身已经用 `gh` 登录过，不等于 Orca Cloud 已登录；两者是两件事。

## Bot 的 connectors

在 Bot 的 Home Chat 里：

```bash
orca bot connectors
orca bot connectors --offer github
orca bot connectors --offer slack
```

可以接：Slack、GitHub、Linear、Gmail、Calendar、Drive、Docs、Sheets、Contacts、Notion、Sentry、Vercel、webhooks 等（取决于安装版本和登录状态）。

> `orca bot connectors` 必须从 Bot 的 chat 里跑；在普通 shell 里会报 `Run this from a bot's chat.`

## 事件 Automation 的例子

```bash
orca automations trigger-options --bot ci-fixer --json

orca automations create \
  --bot ci-fixer \
  --name "CI 失败响应" \
  --prompt "CI 失败了。先用 gh 读取失败的 run 和 PR；只读并汇报，不要改东西。" \
  --on "github.ci_failed in=your-org/your-repo" \
  --results-to thread --json
```

`--results-to thread` 会把结果回到 PR/issue/thread，而不是只在 Bot 的 Home Chat 里。

## 从「只读汇报」到「自动修复」

Bot 的第一次运行应该**只读**。确认它读对了现场，再授权修改。授权的方式是改 automation prompt：

```text
GitHub CI 在 <repo> 上失败了。
用 gh 找到失败的 run、失败的 check 和对应的 PR。
用 orca worktree create --repo path:<repo> --name ci-fix-<run-id> --no-parent --json 新建 worktree，
进入后用 gh pr checkout <PR> 切到失败分支。
先 pnpm install --frozen-lockfile，复现失败，做最小修复，再跑 typecheck / smoke。
修复后 commit + push 到同一分支，在 PR 线程汇报：失败原因、改了什么、验证结果。
最多 2 轮；修不了就停在 Needs you，说明卡点。
不要 merge，不要 force push，不要改无关文件。
汇报完成后用 orca worktree rm --worktree <id> --force 清理自己的 worktree。
```

这条 prompt 的设计原则：

1. **限定范围**（只修 CI、最小改动）；
2. **限定轮数**（2 轮）；
3. **要求证据**（跑什么、结果如何）；
4. **禁止 merge / force push**；
5. **要求清理**；
6. **卡住就升级到 Needs you**，不要硬试。

## 成本与安全

- Bot 跑在**你自己的** Claude/Codex 订阅上；每次事件都会消耗 token。
- 并行/自动修复会放大成本。先从「只读汇报」开始。
- worktree 只隔离代码文件，不隔离网络、`~/.ssh`、线上环境变量。
- 生产相关仓库不要让 Bot 默认跳过权限；merge 永远留给人。
- `--results-to thread` 的内容会出现在 PR/issue 里；不要让它贴敏感信息。

## 移动端

iOS / Android 的 Orca companion 可以：

- 看哪些 Bot / Agent 需要你（Needs you）；
- 一键回复；
- 打开对应 worktree。

适合「看和拍板」，不适合在手机上做大段 review 或开大任务。
