# 03 · 核心循环：一条任务怎么走完

Orca 的全部价值都落在这一个循环里：

```text
建 worktree → 起 Agent → 读/发 → review diff → 测试 → PR/merge → 删 worktree
```

先把这一条跑顺，再谈并行和自动化。

## 第 1 步：建 worktree

```bash
orca worktree create \
  --repo path:/abs/path/to/repo \
  --name fix-login \
  --no-parent \
  --agent claude \
  --prompt "修复登录跳转丢失 redirect 参数的问题；补一个回归测试；给出测试通过的证据。" \
  --activate --json
```

常用 flag：

| Flag | 作用 |
|---|---|
| `--repo path:/abs/repo` | 从哪个仓库创建；已在仓库目录里可省略 |
| `--name` | worktree/分支的短名 |
| `--no-parent` | 独立任务；不挂在当前 worktree 下 |
| `--parent-worktree active` | 子任务/堆叠任务；挂在当前任务下 |
| `--base-branch origin/main` | 从哪个 ref 切；不传用仓库默认 base |
| `--branch` | 自定义分支名 |
| `--agent` | 建完直接启动 Agent |
| `--prompt` | Agent 的初始任务 |
| `--model` / `--effort` | 指定模型和推理强度 |
| `--surface chat\|terminal` | 这一次强制用 chat 或 terminal |
| `--setup run\|skip\|inherit` | 是否跑仓库里的 setup hooks |
| `--activate` | 把界面切到这个新 worktree；只在确实要切时用 |
| `--pr` / `--issue` / `--linear-issue` / `--reference` | 关联 PR/issue |

返回值里保存：

```text
result.worktree.id = <repoId>::<worktreePath>
result.launch.outcome.handle = term_… 或 chat 的 session id
```

## 第 2 步：和 Agent 交互

### chat 模式

在 Orca UI 里直接聊。命令行读：

```bash
orca agent list --json
orca agent show <orcaSessionId> --json
orca agent read <orcaSessionId> --json
```

- `agent read` 读的是对话历史/转录，**不是屏幕**；
- `agent list` 里 `state: working` 表示当前 turn 还没结束；
- 一个 chat 的 ID 在 `/clear` 后保持不变；terminal agent 的 ID 会变。

### terminal 模式

```bash
orca terminal list --worktree <selector> --json
orca terminal read --terminal <handle> --screen --json
orca terminal read --terminal <handle> --json
orca terminal send --terminal <handle> --text "npm test" --enter --json
orca terminal wait --terminal <handle> --for tui-idle --timeout-ms 300000 --json
```

规则：

- **看 TUI（Claude Code / Codex / lazygit）用 `--screen`**。默认的 `terminal read` 是累积输出，重绘会变成碎片。
- 长输出用 cursor 增量读：
  ```bash
  orca terminal read --terminal <handle> --cursor <c> --limit 1000 --json
  ```
- **先读后发**；发完不要靠沉默判断成功，必要时用 `--wait-submit` 或 `terminal wait`。
- **不要用 `terminal send` 给另一个 Agent 发消息。** 那是往终端打字，会打乱它。Agent 之间用 `orca orchestration send`（第 05 篇）。
- handle 会在 Orca 重启后失效；遇到 `terminal_handle_stale` 重新 `terminal list`。

## 第 3 步：review diff

### UI（主场）

- 侧栏/工作区看变更文件、并排 diff；
- **行级 diff 批注**：在 diff 行上写评论，直接送回给 Agent；
- 内建浏览器预览本地 dev server；
- Design Mode：点页面元素，把 HTML/样式/selector 塞进 Agent 对话。

### CLI

```bash
orca file diff src/login.ts --worktree active --json
orca file open-changed --mode diff --worktree active --json
orca file open src/login.ts --line 42 --focus --json
orca ports --worktree active --json
```

`orca ports` 能看到当前 workspace 里 dev server 监听的端口，不用自己 `lsof`。

## 第 4 步：测试与交付

测试在 Agent 的 terminal 里跑；建议把「什么算通过」写进任务 prompt，而不是靠人肉眼判断：

```text
跑 pnpm -r typecheck；如果环境允许，按 README 起 Postgres/API 后跑 smoke test。
报告：改了哪些文件、每条命令的退出码、失败时的原始错误。
```

交付：

```bash
# 侧栏卡片状态
orca worktree set --worktree active --comment "修复完成；等 CI" --json
orca worktree set --worktree active --workspace-status in-review --json

# 需要人看时点亮未读
orca worktree set --worktree active --unread --json

# 合并/PR 完成后删掉 worktree
orca worktree rm --worktree <selector> --json
```

## 第 5 步：清理

```bash
orca workspace cleanup preview --json
orca workspace cleanup run --json
orca workspace cleanup report --json
```

清理规则在 Orca 设置里配。**清理是流程的一部分**，不是攒到几十个再一次性清。

## 一个完整的最小例子

```bash
# 1. 建
orca worktree create --repo path:~/projects/demo --name readme-ports \
  --no-parent --agent claude \
  --prompt "在 README 补一节「本地端口」：只写能从 README/package.json 验证的端口。只改 README，不动代码。" \
  --json

# 2. 等 Agent 空闲
orca terminal list --worktree name:readme-ports --json
orca terminal wait --terminal <handle> --for tui-idle --timeout-ms 300000

# 3. 看 diff
orca file diff README.md --worktree name:readme-ports --focus --json

# 4. 如果满意：commit + push + PR（可以让 Agent 做，也可以自己做）
# 5. 删
orca worktree rm --worktree name:readme-ports --json
```

## 核心纪律

1. **任务边界清楚**：改哪些文件、跑什么命令、什么算完成。
2. **先读后写**：read/list/show/snapshot 之后再 send/create/click。
3. **句柄现查现用**：`<handle>` `<cursor>` `<id>` 都是占位符。
4. **一个 worktree 一个任务**。
5. **merge 是人做的最后一道门**。
