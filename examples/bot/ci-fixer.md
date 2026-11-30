# Bot 模板：CI 修护员

在 Orca UI 的 **Bots → New bot** 里填：

| 字段 | 值 |
|---|---|
| Name | `ci-fixer` |
| Identity | `Keep CI green: fix failing typecheck/smoke tests, then report in the PR thread. Watches GitHub CI failures and new PRs on <org>/<repo>.` |
| Computer | Local Mac（或你的构建机） |
| Agent | Claude / Codex（用你有订阅的那个） |
| Template | 可选；没有合适的就留空 |

建完后进入它的 Home Chat，接 GitHub：

```bash
orca bot connectors --offer github
```

然后创建事件 automation：

```bash
orca automations create \
  --bot ci-fixer \
  --name "CI 失败响应" \
  --prompt "<复制 examples/automations/ci-failed.prompt.md 的内容>" \
  --on "github.ci_failed in=<org>/<repo>" \
  --results-to thread --json
```

## 第一次运行

第一次先只读：

```text
CI 失败了。用 gh 读取失败的 run 和 PR，汇报：哪个 check 失败、错误是什么、涉及哪个 commit。
只读，不要改任何东西。
```

确认它读对了，再把 prompt 换成允许修复的版本。
