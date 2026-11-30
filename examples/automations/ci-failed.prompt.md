# CI 失败自动修复的 Automation prompt

把 `<repo>`、`<pr>`、`<run-id>` 替换成事件上下文里的真实值；如果 Orca 的事件消息已经带了这些信息，让 Bot 自己提取。

```text
GitHub CI 在 <org>/<repo> 上失败了。

1. 用 gh 找到失败的 run、失败的 check 和对应的 pull request：
   - 哪个 job/check 失败
   - 原始错误
   - 涉及哪个 commit / 分支

2. 用 orca worktree create --repo path:<repo-path> --name ci-fix-<run-id> --no-parent --json 新建 worktree。
   进入 worktree 后用 gh pr checkout <pr> 切到失败分支。

3. 先 pnpm install --frozen-lockfile，复现失败。
   做最小修复：只改和失败直接相关的文件。
   然后跑：
   - pnpm -r typecheck
   - 如果环境允许：按 README 起 Postgres/API，再跑 bash scripts/smoke-test.sh http://localhost:3101
   如果起不来，只跑 typecheck，并在汇报里说明。

4. 修复后 commit + push 到同一分支。
   在 PR 线程汇报：失败原因、改了什么、每条命令的结果。
   不要 merge，不要 force push，不要改无关文件。

5. 最多尝试 2 轮。修不了就停下来，在 Needs you 里说明卡点，不要硬试。

6. 汇报完成后，用 orca worktree rm --worktree <你新建的 worktree id> --force 清理这个 worktree；
   清理失败就在 PR 线程说明。
```

## 为什么这么写

- **先读后写**：先定位 run/PR/commit，再动手。
- **限定范围**：只改和失败直接相关的文件。
- **要求证据**：每条命令的结果，而不是「应该好了」。
- **限轮数**：2 轮，防止无限烧 token。
- **禁止 merge / force push**：人保留最后一道门。
- **要求清理**：避免 worktree 僵尸。
- **卡住升级**：Needs you，而不是静默失败。
