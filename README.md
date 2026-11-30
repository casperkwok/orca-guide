# Orca 实战指南

> 不是官方文档翻译，也不是功能清单。这是一份从真实工作流里长出来的 field guide：装 Orca、建 worktree、跑多 Agent、接 Bots/Automations、让 CI 失败自动修复，以及我们踩过的坑。
>
> 基于 **Orca 1.4.279**（macOS，Apple Silicon）。最后核对：2026-11-30。

## 为什么写这个

社区里已有一份 2026-07 的中文指南，心智模型写得不错；但它停在 Bots / Orca Cloud 之前。我们按那份指南 + 官方 CLI 实操了一遍，发现：

- 核心的 worktree / Agent 流程仍然成立；
- 但「无需账号」「`orca open` 打开上下文」等说法已经会误导；
- 真正让 Orca 从「多开终端」变成「自动迭代」的 Bots / Automations，那份指南没有。

所以这份指南只写我们亲手跑过、并且能复现的东西。它不追求覆盖全部 UI，而是把「一条任务从创建到清理」「一次 CI 失败从触发到修复」这两条链路讲透。

## 适用版本

- Orca **1.4.279**（macOS，Apple Silicon）
- CLI 与 App 同版本
- Orca 更新很快。命令有疑问先跑：

```bash
orca <command> --help
orca skills list
orca skills get orca-cli
```

`orca skills get` 打印的是**与安装版本匹配**的官方指南，比任何外部文章可靠。

## 5 分钟 Quick Start

```bash
# 1. 安装（必须用全名；裸 orca 是另一个包）
brew install --cask stablyai/orca/orca

# 2. 启动（后台启动，不抢前台）
orca open
orca status   # 等到 runtimeState: ready / graphState: ready

# 3. 接入一个真实的 git 仓库
orca repo add --path ~/projects/demo --json

# 4. 看这台机器能启动哪些 Agent
orca agent installed --json

# 5. 建第一个 worktree，跑一个只读任务
orca worktree create \
  --repo path:~/projects/demo \
  --name first-read \
  --no-parent \
  --agent claude \
  --prompt "先读 README 和 package.json，告诉我项目是做什么的、怎么启动、怎么测试。不要改文件。" \
  --activate --json
```

如果 `orca open` 之后没有窗口：点 Dock 里的 Orca 图标，或 Cmd+Tab 切过去。`orca open` 只负责拉起 App/runtime，不负责把窗口顶出来。

## 目录

| 文档 | 内容 |
|---|---|
| [01 心智模型](docs/01-mental-model.md) | 机器 → 项目 → Worktree → Agent；为什么 worktree 是一等公民 |
| [02 安装与第一屏](docs/02-install-and-first-run.md) | 安装、启动、接仓库、Agent 权限、首次运行的坑 |
| [03 核心循环](docs/03-core-loop.md) | 建 worktree → 起 Agent → 读/发 → diff → PR → 清理 |
| [04 Worktree 深入](docs/04-worktrees.md) | selector、父子关系、folder workspace、base ref、cleanup |
| [05 多 Agent](docs/05-multi-agent.md) | fan-out 与 supervised orchestration、消息、任务 DAG |
| [06 Bots 与 Automations](docs/06-bots-and-automations.md) | 定时/事件、Bot connector、Orca Cloud、Needs you |
| [07 CI 自动修复实战](docs/07-ci-automation-walkthrough.md) | 从 `github.ci_failed` 到 bot 修好并 push 的完整案例 |
| [08 浏览器与 Computer Use](docs/08-browser-and-computer-use.md) | 内建浏览器、Design Mode、macOS 权限排障 |
| [09 多机与环境](docs/09-multi-machine-and-environments.md) | SSH host、远程 runtime、mobile pairing、环境 recipe |
| [10 扩展能力](docs/10-extensions.md) | Plugins、Artifacts、Search、Accounts、Skills |
| [11 最佳实践](docs/11-best-practices.md) | 12 条规则与反模式 |
| [12 故障排查](docs/12-troubleshooting.md) | 我们真踩过的坑与修法 |
| [13 社区指南勘误](docs/13-community-guide-errata.md) | 2026-07 中文指南里仍然有用 / 已过时的部分 |
| [14 命令速查](docs/14-command-reference.md) | 1.4.279 的常用命令 |
| [15 Orca vs Rex](docs/15-orca-vs-rex.md) | 两层工具的分工，什么时候用哪个 |

## 我们验证过的链路

- 用 worktree 跑只读任务、看 diff、合回 main、删 worktree；
- 同一仓库并行多个 worktree / 多个 Agent；
- 在 Orca UI 创建第一个 Bot（CLI 不能 bootstrap 第一个 Bot）；
- 接 GitHub connector（需要 Orca Cloud 登录）；
- 创建 `github.ci_failed` 事件 Automation；
- 故意让 CI 失败，Bot 自动新建 worktree、修复、跑 typecheck + smoke、push、在 PR 线程汇报、**不 merge**；
- 清理测试 PR、分支和 Bot worktree；
- macOS Computer Use 的 Accessibility / Screen Recording 授权与 TCC 排障。

## 不是什么

- 不是 Orca 官方文档；与 Stably AI 无隶属关系。
- 不包含任何私有 token、密钥或私有仓库链接。
- 不保证所有 UI 按钮在未来的版本里位置不变；命令以 `--help` / `skills get` 为准。

## License

MIT。转载、引用、二次整理都可以，保留出处即可。

## 示例

- [GitHub Actions：pnpm + Postgres smoke](examples/ci/github-actions-pnpm-postgres.yml)
- [CI 失败自动修复的 Automation prompt](examples/automations/ci-failed.prompt.md)
- [一个 CI 修护 Bot 的字段模板](examples/bot/ci-fixer.md)
