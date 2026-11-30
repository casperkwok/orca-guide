# 02 · 安装与第一屏

## 安装

### macOS

```bash
brew install --cask stablyai/orca/orca
```

⚠️ **必须用全名。** 裸 `orca` 是另一个 Plotly 的包，不是这个 Orca。

也可以从官方下载 DMG（Apple Silicon / Intel）。Windows 用官方安装包，Linux 用 AppImage/deb。

验证：

```bash
orca --version
command -v orca
```

### 升级

```bash
brew upgrade --cask stablyai/orca/orca
```

App 和 CLI 最好保持同版本。版本不一致时，先看 `orca --version`，再用 `orca skills get` 拉对应版本的指南。

## 启动

```bash
orca open
orca status
```

`orca open` 是**后台启动**：它把 App/runtime 拉起来，但不抢前台，也不会在已有窗口时再开一个。

需要看到：

```text
appRunning: true
runtimeState: ready
runtimeReachable: true
graphState: ready
```

### 找不到窗口

这是第一次使用最常见的困惑。`orca open` 成功不等于窗口出现。

1. 点 Dock 里的 Orca 图标；
2. 或 Cmd+Tab 切到 Orca；
3. 仍然没有窗口时，再执行一次 `open -a Orca`。

`graph_not_ready` 通常等几秒就好；一直不 ready 再重启 App。

## 接一个真实的 git 仓库

第一屏 onboarding 可能只给你建了一个 `~`（整个 home 目录）项目——**不要拿它干活**。

```bash
# 方式一：直接注册仓库
orca repo add --path /abs/path/to/repo --json

# 方式二：通过 project setup
orca project setup-existing-folder \
  --project github:owner/repo \
  --host local \
  --path /abs/path/to/repo \
  --kind git --json
```

查看：

```bash
orca repo list --json
orca project list --json
```

### folder 项目

普通文件夹（或包含多个 git 仓库的父目录）也可以接：

```bash
orca repo add --path /abs/path --kind folder --json
```

folder workspace 适合放文档、多个小仓库、非 git 工程；真正的并行编码任务还是用 git 仓库。

## 确认 Agent 可用

```bash
orca agent installed --json
```

每项的 `id` 就是 `--agent` 能取的值；`default: true` 是你的默认 Agent。

- 托管账号：`orca account add --agent claude` / `orca account list` / `orca account select`
- 用自己已有的订阅也可以；Orca 不代售 token。
- Orca 首次启动会提议导入 `~/.claude`、`~/.codex` 等现有配置。

## 权限设置

Orca 里 Agent 的权限模式在：

```text
Settings → Agents → Agent Permissions
```

常见两档：

- **Manual**：每一步工具调用都要确认；
- **Yolo / Full access**：自动放行。

建议：

- 第一次接真实仓库用 Manual；
- 只读任务可以用 Yolo；
- 生产相关仓库不要默认 Yolo。worktree 只隔离代码文件，不隔离网络、`~/.ssh`、线上环境变量。

## 第一个 worktree：只读任务

不要一上来就让 Agent 改代码。先让它读项目：

```bash
orca worktree create \
  --repo path:/abs/path/to/repo \
  --name first-read \
  --no-parent \
  --agent claude \
  --prompt "读 README 和 package.json，告诉我：1) 项目是做什么的；2) 怎么启动、怎么测试；3) 最关键的文件/目录是哪三个，为什么。不要改文件，不要安装依赖。" \
  --activate --json
```

返回值里最重要的是 worktree id：

```text
<repoId>::<worktreePath>
```

后面的命令都可以用它，或使用 selector（见第 04 篇）。

## 首次运行的常见坑

| 症状 | 原因 | 处理 |
|---|---|---|
| `orca status` 是 ready，但没有窗口 | `orca open` 不抢前台 | 点 Dock / Cmd+Tab / `open -a Orca` |
| `graph_not_ready` | 启动中 | 等 5–10 秒；再不行重启 App |
| Agent 报缺环境变量 / 401 | Orca pane 不继承你当前 shell 的全部环境 | 用 managed account，或在 Agent 启动脚本里显式注入；不要把 key 写进 argv |
| `agent installed` 里没有想要的 Agent | 本机没装对应 CLI | 先装 CLI 并登录；或用 `account add` |
| 权限太松/太紧 | 全局 Agent Permissions | Settings → Agents → Agent Permissions |
| 首次接 GitHub / Bots 要登录 | 云能力需要 Orca Cloud | 见第 06 篇；核心本地功能不需要 |
