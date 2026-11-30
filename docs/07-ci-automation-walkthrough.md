# 07 · 实战：让 CI 失败自动被修好

这一篇是我们真实跑过的一条链路，匿名化后完整记录。目标不是「演示 Orca 有多神」，而是让你看清：一条自动修复闭环需要哪些零件，以及哪些地方一定会卡。

## 场景

- 一个 pnpm monorepo（NestJS API + Postgres），有 typecheck 和一个需要活数据库的 smoke test（99 条 HTTP 断言）。
- 仓库在 GitHub 上，CI 用 GitHub Actions。
- 目标：**CI 失败 → Bot 自动修 → push → CI 绿 → 在 PR 里汇报 → 人决定 merge。**

## 零件一：可验证的 CI

自动修复的上限由测试门禁决定。没有确定性的门禁，Bot 只能「看起来改对了」。

最小可用：

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
  pull_request:

jobs:
  typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with: { version: 10.28.2 }
      - uses: actions/setup-node@v4
        with: { node-version: 24, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm -r typecheck

  smoke:
    runs-on: ubuntu-latest
    needs: typecheck
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: demo
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 20
    env:
      DATABASE_URL: postgres://postgres:postgres@localhost:5432/demo
      # 省略：auth secret、mail、storage 等
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with: { version: 10.28.2 }
      - uses: actions/setup-node@v4
        with: { node-version: 24, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm --filter @demo/db migrate
      - run: |
          pnpm --filter @demo/api start &
          for i in $(seq 1 60); do
            curl -fsS http://localhost:3101/api/health >/dev/null && break
            sleep 1
          done
          bash scripts/smoke-test.sh http://localhost:3101
```

> 这个例子是匿名化后的通用版本，完整模板见 [`examples/ci/github-actions-pnpm-postgres.yml`](../examples/ci/github-actions-pnpm-postgres.yml)。

## 零件二：Bot

第一个 Bot 必须在 Orca UI 里建（见第 06 篇）。字段：

- Name：`ci-fixer`
- Identity：`Keep CI green: fix failing typecheck/smoke tests, then report in the PR thread.`
- Agent：Claude
- Computer：Local

建完后在它的 Home Chat 里接 GitHub：

```bash
orca bot connectors --offer github
```

会遇到 Orca Cloud 登录。**GitHub 已用 `gh` 登录过，不等于 Orca Cloud 已登录。** 按第 06 篇的链接注意事项完成。

## 零件三：事件 Automation

```bash
orca automations create \
  --bot ci-fixer \
  --name "CI 失败响应" \
  --prompt "CI 失败了。先用 gh 读取失败的 run 和 PR；只读并汇报，不要改东西。" \
  --on "github.ci_failed in=your-org/demo-repo" \
  --results-to thread --json
```

第一次先**只读**，确认 Bot 能读到正确的 run / PR / commit。

## 零件四：故意的失败

我们用一个一行类型错误做受控测试：

```ts
// apps/api/src/ci-failure-probe.ts
export const ciFailureProbe: string = 123;
```

提交、push、开 PR。CI 的 typecheck 立刻失败：

```text
TS2322: Type 'number' is not assignable to type 'string'.
```

`smoke` 因为 `needs: typecheck` 被跳过。

## 零件五：Bot 做了什么

事件触发后，`orca automations runs --id <id>` 里出现一条 run，状态 `dispatched`，`trigger: event`。随后：

1. Bot 在自己的 Home Chat 里启动，读取失败的 run 和 PR；
2. 执行 `orca worktree create --repo path:<repo> --name ci-fix-<run-id> --no-parent --json`；
3. 在 worktree 里 `gh pr checkout <PR>`；
4. `pnpm install --frozen-lockfile`；
5. 复现 TS2322；
6. 把 `string` 改成 `number`，只改这一行；
7. `pnpm -r typecheck`；
8. 起 Postgres + API，跑 smoke test（99 通过）；
9. commit `fix(api): correct ciFailureProbe type to number`，push 到同一分支；
10. 在 PR 线程回复：失败原因、改动、验证结果；
11. 不 merge、不 force push。

实际耗时：typecheck 33–42 秒，smoke 约 57 秒；Bot 从被唤醒到 push 大约 2 分钟。PR 的 head commit 从失败提交变成修复提交，CI 重跑全绿。

## 我们踩过的四个坑

### 1. CI 里设了 inbound secret，但 smoke test 不带 header

API 的逻辑是：

- 设了 `INBOUND_EMAIL_SECRET` → 要求 `x-demo-inbound-secret` header；
- 没设且请求来自 loopback → 放行；
- 没设且不是 loopback → 503。

smoke test 只从 loopback 打，也不带 header。CI 里设了 secret，于是 401，三条 inbound 断言失败。修法：**CI 不设这个 secret**，让请求走 loopback 分支。

教训：**CI 环境要尽量模拟「本地跑测试」的最小环境**，不要把所有生产变量都塞进去。

### 2. Bot automation 不能从「Bot」改成「Project」

我们一开始想把 automation 的目标从 Bot 的 home 改成仓库的 `--repo`，报错：

```text
An automation cannot move between a bot and a project.
```

修法：**Bot automation 留在 Bot home**，在 prompt 里让它自己 `orca worktree create --repo ...`。Bot 有 Orca CLI 权限，可以自己开 worktree。

### 3. 第一个 Bot 的 CLI 死锁

`orca bot create` 要求从 Bot 的 chat 里跑；没有 Bot 就没有 chat。**第一个 Bot 只能在 UI 建。** 这不是 bug，是 bootstrap 顺序。

### 4. 测试 worktree 需要清理

Bot 修完 push 后，worktree 还在。如果每次 CI 失败都留一个，很快又回到「37 个僵尸」。修法：在 prompt 末尾加：

```text
汇报完成后，用 orca worktree rm --worktree <worktree id> --force 清理这个 worktree。
```

## 闭环的边界

```text
事件 → Bot → worktree → 修复 → 测试 → push → PR 汇报 → [人 merge]
```

- **能自动**：读现场、改代码、跑测试、push、开 PR、回 thread、更新 Linear、通知 Slack。
- **不能自动（按设计）**：决定产品方向、判断需求值不值得做、未经你同意 merge。
- **必须有人**：定义「什么算对」、review 风险、merge。
- **成本**：每次事件都消耗你自己的订阅额度；自动修复不是免费的。

## 最小落地清单

- [ ] 仓库有确定性 CI（typecheck 至少，最好有集成测试）
- [ ] 第一个 Bot 在 UI 建好
- [ ] GitHub connector 已连接（Orca Cloud 登录完成）
- [ ] `github.ci_failed` automation 先只读
- [ ] 用一个故意失败 PR 验证事件真的会触发
- [ ] 确认 Bot 能读到正确的 run/PR
- [ ] 再授权修改；限定范围、轮数、禁止 merge
- [ ] 加 worktree 清理
- [ ] 观察 2–3 次真实失败后再放心长期开启
