# 01 · 心智模型：Orca 到底是什么

Orca 把自己定义为 **ADE（Agent Development Environment）**。它不是「能多开几个终端的编辑器」，而是把「多个 Agent 并行干活」当成第一问题来设计的工作台。

一句话：

> **Orca 把任务隔离开，把进度摆到眼前，把最终决策留给人。**

## 五个概念

先把这些词钉死，不然后面所有命令都会混。

| 概念 | 是什么 | 关键点 |
|---|---|---|
| **Host / 机器** | 跑 Orca runtime 的机器：本机，或 SSH / 远程 Orca | 不是容器；是整台机器 |
| **Project / Repo** | Orca 记住的项目；可以是 git 仓库，也可以是普通文件夹 | `kind: git` 或 `kind: folder` |
| **Worktree** | Orca 管理的一个 checkout（或 folder workspace） | 有自己的分支、终端、浏览器 tab、Agent 会话、UI 状态；id 形如 `<repoId>::<path>` |
| **Agent** | 跑在 worktree 里的 coding agent（Claude Code / Codex / …） | 可以是 **chat**（结构化对话）或 **terminal**（原始终端），由你的设置决定 |
| **Terminal / Tab / Browser** | worktree 里的工具表面 | 终端可分屏；浏览器 tab 属于 worktree；还有文件 tab、diff tab |

## 最重要的那条原则

> **一个 worktree = 一个任务，不是一个 Agent。**

一个任务需要多个 Agent，就在同一个 worktree 里开多个 pane；反过来，一个 Agent 一个 worktree，就是攒出几十个僵尸目录的原因。

这条原则解决的是「隔离」问题：worktree 隔离的是**代码现场**（分支、文件、终端、diff），不是「每个模型一个房间」。任务才是隔离单位。

## 为什么 worktree 是一等公民

传统 Agent 工具的心智起点是：

```text
进目录 → 开对话 → 在对话里改文件
```

对话是主角，worktree 是藏在 `.claude/worktrees/` 里的附属开关。于是：

- 多了以后根本看不清哪个 worktree 对应哪个任务；
- 任务中断后没人清理；
- 多个 Agent 并行时，分支和目录互相踩。

Orca 把一级导航定死为：

```text
机器 → 项目/仓库 → Worktree
```

对话和 Agent 降级成 worktree 里的标签页。切换一个 worktree，切过去的是整套独立现场：专属目录、独立分支、多个 Agent pane、终端布局、浏览器 tab、diff 批注。

## Orca 不是什么

| 容易误解 | 实际 |
|---|---|
| 「一个更强的 IDE」 | 它不替代编辑器；它管理的是 Agent 和 worktree，编辑器只是里面的一个 tab |
| 「自动帮你写代码」 | 它不造模型、不造 Agent；它用你自己的 Claude/Codex 订阅，负责编排和现场 |
| 「开了就能自动迭代」 | 自动迭代需要 **可验证的测试门禁 + 事件触发 + 人的 merge 决策**；Orca 提供前两件的骨架，不替你定义「什么算对」 |
| 「和 tmux / 终端复用器一样」 | 它有终端分屏，但核心抽象是 worktree 和 Agent，不是 session/pane（这一点和 Rex 不同，见第 15 篇） |

## 两层能力

Orca 的能力可以分成两层：

1. **人工指挥层**：你建 worktree、派任务、看 diff、拍板合并。
2. **自动迭代层**：Bots + Automations 监听定时/事件，自动起 worktree、修、跑测试、开 PR、汇报。

大多数人只用到第一层，就觉得「Orca 只是多开终端」；真正改变工作方式的是第二层。但第二层必须建立在第一层的纪律上：任务边界清楚、测试可验证、清理有闭环。

## 判断你该不该用 Orca

适合：

- 你经常同时推进多个 coding 任务；
- 你愿意给每个任务一个独立 worktree；
- 你有（或愿意补）可自动运行的测试/类型检查；
- 你想让 Agent 的事件驱动任务在你离开电脑时继续跑。

不适合：

- 你主要做非代码工作（笔记、脚本、运营）——Rex 或普通终端更合适；
- 你没有测试门禁，却想让 Agent「全自动改代码」——那只是自动生成，不是迭代；
- 你只跑一个 Agent，且不并行——普通终端足够。
