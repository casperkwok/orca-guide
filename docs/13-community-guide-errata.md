# 13 · 社区指南勘误（2026-07）

社区里有一份中文指南：

- README：https://github.com/air-xvc/orca-guide/blob/main/README.md
- CLI：https://github.com/air-xvc/orca-guide/blob/main/docs/cli-commands.md

它的心智模型和 CLI 速查写得不错。但版本停在 **2026-07**，我们按它 + 官方 CLI 实操后，发现以下差异。这里只列「会影响你操作」的部分。

## 仍然有用的部分

| 内容 | 为什么值得收 |
|---|---|
| 「Agent 指挥舱」定位 | 比「IDE」准确 |
| worktree 是隔离边界 | 与官方设计一致 |
| Selector 纪律 | 不赌当前焦点；多 Agent 并行时尤其重要 |
| `--json` 优先 | Agent 解析更稳 |
| 先读后写（status/list/show/read/snapshot → create/send/click） | 所有自动化的基础 |
| `snapshot → act → snapshot` | 浏览器操作的正确循环 |
| 删除前看 diff | 防止误删 |
| `Settings → Agents → Agent Permissions` | 我们教程里原来没写的入口 |

## 已过时 / 会误导

### 1. 「没有独立账号激活流程」

**核心本地功能仍然不需要账号。** 但：

- Bots / GitHub 事件 / 部分 connectors / 移动端推送走 **Orca Cloud**；
- 第一次接 GitHub 会出现 `GitHub connects through Orca Cloud. Sign in to Orca to continue.`；
- 这个登录有一个本地回调端口，链接过期会 `ERR_CONNECTION_REFUSED`；
- 第一个 Bot 只能在 Orca UI 里建，`orca bot create` 必须从 Bot 的 chat 发起。

所以「不需要账号」作为全局结论已经不成立。

### 2. `orca open --json` 被描述成「打开/定位当前上下文」

实际：

```text
orca open = 启动 App/runtime，并等待 runtime 可连接
```

它**不会**打开某个 worktree，也**不会**把窗口顶出来。没有窗口时，需要点 Dock / Cmd+Tab / `open -a Orca`。

### 3. 缺少 Bots / Automations / Orca Cloud 这一层

2026-07 的指南主要覆盖：

- repo / worktree / terminal / browser / emulator / computer use / file。

它没有：

- Bots、Automations、事件触发、Needs you、Orca Cloud；
- `orchestration` 的 worker/task/gate 命令；
- plugins、artifacts、search、accounts、per-workspace env；
- 自动修复 CI 的完整链路。

而这些正是「从人派活到事件派活」的关键。

### 4. 版本相关的小差异

- star 数、Agent 列表会变；以 `orca agent installed` 和当前版本为准；
- `brew upgrade --cask orca` 在官方 tap 下建议写全名 `stablyai/orca/orca`；
- Antigravity 等 Agent 是否可用，取决于本机安装与版本。

## 建议的使用方式

1. 把那份指南当「心智模型 + CLI 入门」，不要当版本事实源；
2. 命令以 `orca <cmd> --help` 和 `orca skills get <name>` 为准；
3. Bots/Automations/CI 自动修复看本仓库第 06、07 篇；
4. 遇到「账号/登录/回调」问题，先意识到它可能是云能力，而不是本地坏了。

## 参考

- 社区指南 README：https://github.com/air-xvc/orca-guide/blob/main/README.md
- 社区指南 CLI：https://github.com/air-xvc/orca-guide/blob/main/docs/cli-commands.md
- 官方仓库：https://github.com/stablyai/orca
- 官网：https://orca.dev/
