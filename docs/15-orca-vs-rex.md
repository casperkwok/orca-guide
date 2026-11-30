# 15 · Orca vs Rex：两层工具，不必二选一

很多人在两个工具之间纠结。结论先说：

> **Orca 是「多 Agent 写代码」的工作台，Rex 是「任意终端 + Agent 可编程」的底座。它们不是同一层。**

## 对比

| 维度 | Orca | Rex |
|---|---|---|
| 一级抽象 | 机器 → 项目 → **Worktree** | 机器 → **Session → Window/Block** |
| 核心对象 | worktree、Agent、bot、automation | session、window、block、terminal |
| 面向 | 写代码、多 Agent 并行 | 任意终端、agent 编排 |
| UI | GUI 为主，worktree-first | CLI/API 为主，agent 可编程 |
| Worktree | 原生支持 | 没有概念 |
| Agent 编排 | 有 supervised orchestration | 没有内建编排；靠 terminal API |
| Bot / 事件 | 有 | 没有内建 |
| 手机 | iOS/Android companion | iOS 客户端（不同版本） |
| 浏览器 | 内建 browser + Design Mode | 无；用外部浏览器 |
| Agent 可编程 | 有 CLI，但编排单位是 worktree | `capture`/`send`/`list_dir`/`ports`/`process` |
| 非代码工作 | 不顺手 | 适合 |

## 什么时候用哪个

| 场景 | 用 |
|---|---|
| p-brain 笔记、审计脚本、lark CLI、常驻服务 | **Rex** |
| Zera 的终端底座、session restore | **Rex** |
| 写代码、多 worktree、并行 coding Agent | **Orca** |
| CI 失败自动修复、PR 事件 | **Orca**（Bot + Automation） |
| 跨机跑非代码任务 | **Rex**（hosts + SSH） |
| 跨机跑代码 worktree | **Orca**（host / environment） |
| 手机看 Agent 进度 / Needs you | Orca companion（或 Rex iOS，看你习惯） |

## 一条实用规则

> **一个任务只在一个地方开 Agent。**

不要同时在 Orca 和 Rex 里对同一个 worktree 跑两个 Agent。状态、hooks、终端输入会打架。

## 为什么不必二选一

- Orca 的强项是「代码任务的隔离和编排」；
- Rex 的强项是「任意终端的可编程控制」；
- 两者的成本都很低：Orca 免费开源，Rex 已经在你机器上跑着；
- 真正的成本是**迁移工作流**，不是多装一个工具。

所以：

- 代码任务 → Orca；
- 其余一切终端生活 → Rex；
- 不要为了工具而重构工作流；等任务量真的需要，再迁移。
