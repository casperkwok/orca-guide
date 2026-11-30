# 示例

这些是**通用模板**，不是某个私有仓库的配置。使用前替换：

- `<org>/<repo>`
- `<repo-path>`
- `@demo/*` 包名
- 数据库名、端口、secret

## 文件

| 文件 | 用途 |
|---|---|
| [`ci/github-actions-pnpm-postgres.yml`](ci/github-actions-pnpm-postgres.yml) | pnpm monorepo + Postgres 的 typecheck/smoke CI |
| [`automations/ci-failed.prompt.md`](automations/ci-failed.prompt.md) | `github.ci_failed` 事件触发的自动修复 prompt |
| [`bot/ci-fixer.md`](bot/ci-fixer.md) | 一个 CI 修护 Bot 的字段模板 |

## 使用顺序

1. 先把 CI 跑绿（手动）；
2. 在 Orca UI 建 Bot；
3. 接 GitHub connector；
4. 建只读 automation，验证事件能触发；
5. 再换成允许修复的 prompt；
6. 用故意失败的 PR 验证闭环；
7. 加 worktree 清理；
8. 观察几次真实失败后再长期开启。
