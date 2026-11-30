# 05 · 多 Agent：扇出与编排

多 Agent 有两种完全不同的玩法。先分清，再决定用哪种。

## 模式 A：独立 worktree 扇出（fan-out）

适合：

- 同一个需求想比较多个模型/多种实现；
- 任务彼此独立，不需要汇总；
- 你有明确的 pass/fail 标准。

```bash
orca worktree create --repo path:/repo --name try-a --no-parent \
  --agent claude --prompt "<同一个任务>" --json
orca worktree create --repo path:/repo --name try-b --no-parent \
  --agent codex --prompt "<同一个任务>" --json
```

然后并排看 diff，选最好的合并，其余删掉。

**代价**：token 成倍、review 工作量成倍。只在这个任务值得「赛马」时用。

## 模式 B：受监督编排（supervised orchestration）

适合：

- 一个任务要拆给多个 worker；
- 你要拿回结果、汇总、做决策；
- 你需要 task DAG、决策门、ask/reply。

```bash
orca orchestration worker-start \
  --environment local \
  --spec "实现 X；只改 src/x 和 tests/x；跑 npm test；报告改动文件与测试输出" \
  --worktree current \
  --agent claude
```

要点：

- `--environment local` 强制在本机 Orca 执行，避免继承 `ORCA_ENVIRONMENT`。
- 同时启动 **最多约 4 个** worker；其余等前面回来再起。
- 启动后**结束你这轮**。Orca 会在 worker 完成/提问时唤醒你。
- **不要轮询、不要 watch 脚本**。Orca 自己会叫醒你。
- 读 worker 用 `orca orchestration worker-read --dispatch <id>`，不要读它的 terminal。

### 消息

```bash
# 给 worker 发问题/任务/交接
orca orchestration send \
  --to dispatch:<id> \
  --type question|dispatch|merge_ready|handoff|status \
  --subject "确认边界" \
  --body "..." --json

# 收自己的邮件
orca orchestration check --json
orca orchestration inbox --limit 50 --json
orca orchestration reply --id <message_id> --body "..." --json
```

消息类型：

| type | 用途 |
|---|---|
| `question` | 你要一个回答 |
| `dispatch` | 给 worker 一个任务 |
| `merge_ready` | 分支可以合了 |
| `handoff` | 把工作交给别人 |
| `status` | 不需要回答的更新 |

### 任务 DAG / 决策门

```bash
orca orchestration task-create ...
orca orchestration task-list ...
orca orchestration task-update ...
orca orchestration dispatch ...
orca orchestration gate-create ...
orca orchestration gate-resolve ...
```

- 一个 Task 成功会解锁依赖它的 Task；
- 如果某个 Task 只在「结果好」时才该继续，**不要用依赖**——读完报告后自己启动下一个；
- 失败/未知状态的 worker：先 `worker-show`，按 CLI 给的恢复步骤做；
- `worker-stop` / `worker-abandon` 是围栏操作，**不证明进程已经停了**；不要把「围栏」当成「已退出」。

## handoff 还是 supervised？

| 你要什么 | 用什么 |
|---|---|
| 把活交出去，**不需要结果回来** | `worktree create --no-parent --agent ... --prompt ...` |
| 交出去，**要结果/要汇总** | `orchestration worker-start` |
| 让另一个 Agent **review 并报告** | supervised worker |
| 给已经在跑的 Agent 发消息 | `orchestration send --to <handle>` |

> 规则：**给 Agent 发消息永远走 `orchestration send`，不要用 `terminal send` 打字。**

## Claude Code Agent Teams

```bash
orca claude-teams
```

在当前 Orca 终端里启动 Claude Code 的 Agent Teams。它和 Orca 自己的 orchestration 是两套；用哪套取决于你想让谁做协调者。

## 什么时候不要并行

- 任务还没有明确的 done 标准；
- 多个 Agent 会改同一批文件；
- 你没法逐个 review diff；
- 你只是想让「看起来更快」，但没有测试门禁。

并行会放大一切：包括错误、token 成本、review 负担。
