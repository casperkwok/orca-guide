# 04 · Worktree 深入

Worktree 是 Orca 的核心对象。这一篇讲清楚它的寻址、关系、类型和清理。

## Selector：怎么精确指向一个 worktree

大多数命令都接受：

| 写法 | 含义 |
|---|---|
| `id:<repoId>::<path>` | 最精确；脚本优先用这个 |
| `name:<displayName>` | 按显示名 |
| `path:/abs/path` | 按绝对路径 |
| `branch:<branch>` | 按分支 |
| `issue:<number>` | 按关联 issue |
| `folder:<folderId>` | folder workspace |
| `active` / `current` | 当前 shell 所在的 Orca workspace（嵌套时取最内层） |

有歧义时，错误会列出候选和完整 selector。复制它给的值，不要自己猜。

> 多 Agent 并行时，焦点随时会被别的 Agent 抢走。**用 selector 锁定对象，不要赌「当前焦点是我想要的」。**

## 常用命令

```bash
orca worktree list --repo <selector> --json
orca worktree show --worktree <selector> --json
orca worktree current --json
orca worktree ps --json
orca worktree ps --agent-wait --json
orca worktree activate --worktree <selector> --json
orca worktree set --worktree <selector> --display-name "..." --json
orca worktree set --worktree <selector> --comment "..." --json
orca worktree set --worktree <selector> --workspace-status in-review --json
orca worktree rm --worktree <selector> --json
```

`worktree ps` 是日常总览：每个 workspace 的 host、路径、Agent 状态、最后说了什么、是否 live。

## 父子关系

- **独立任务**：`--no-parent`。从仓库默认 base 切，不继承当前分支。
- **相关/堆叠任务**：`--parent-worktree active`。子 worktree 挂在当前任务下，侧栏能看出层级。
- 父 worktree 可以在另一个项目里，但必须在同一个执行 host（本机 / SSH / 远程 Orca server）。
- `--no-parent` 只影响 Orca 血缘，不决定 git base。独立任务不要传 `--base-branch`，让它用仓库默认 base。
- 要移动已有 worktree 的父子关系：

```bash
orca worktree set --worktree <selector> --parent-worktree active --json
orca worktree set --worktree <selector> --no-parent --json
```

## Base ref

```bash
orca repo set-base-ref --repo <selector> --ref origin/main --json
```

新 worktree 默认从仓库 base ref 切。需要从特定分支切时：

```bash
orca worktree create --repo <selector> --name hotfix \
  --base-branch origin/release --json
```

> 不要默认从当前 feature 分支切（除非你明确要做 stacked work）。否则一个任务会携带另一个任务的未合并改动。

## git 仓库 vs folder workspace

| 类型 | 创建 | 适合 | 注意 |
|---|---|---|---|
| git 仓库 | `orca repo add --path ...` | 并行编码、worktree 隔离 | 默认 `kind: git` |
| folder | `orca repo add --path ... --kind folder` | 文档、多个小仓库、非 git 工程 | folder workspace **目前不能从 CLI `worktree activate`**，要在侧栏打开 |

folder workspace 可以把多个 git worktree 挂进来，Source Control 面板按 section 展示。

## 外部 worktree

Orca 默认可能隐藏不是它创建的 worktree（比如你手动 `git worktree add` 的）。建议显示出来，至少知道外面还有什么：

```bash
orca repo set --repo <selector> --external-worktree-visibility show --json
orca repo hide --repo <selector> --json
orca repo unhide --repo <selector> --json
```

## Setup hooks

仓库可以定义 setup 脚本（装依赖、生成配置等）。`worktree create --setup run|skip|inherit` 控制每次新建是否跑：

- `inherit`：跟随仓库策略（默认）；
- `run`：强制跑；
- `skip`：跳过。

跑之前先看清楚脚本内容，尤其是会联网/写文件的。

## 清理

```bash
orca workspace cleanup preview --json
orca workspace cleanup run --json
orca workspace cleanup report --json
```

清理规则在 Orca 设置里配。`preview` 会说明每个 workspace 为什么保留/删除；`run` 会在删除前再检查一次，不强制。

**一次性删除**：

```bash
orca worktree rm --worktree <selector> --json
# 有未合并改动时可能需要 --force
orca worktree rm --worktree <selector> --force --json
```

删除是不可逆的。先看 diff，再删。

## 反模式

| 反模式 | 后果 |
|---|---|
| 一个 Agent 一个 worktree | 僵尸目录爆炸；一个任务的多 Agent 应该共用一个 worktree |
| 从不删 worktree | 磁盘、侧栏、认知全被占满 |
| 用 `--force` 清理没看过的改动 | 丢工作 |
| 用 `path:` 猜目录 | 路径有歧义时选错对象；优先 `id:` |
| 从当前 feature 分支切新任务 | 把未合并改动带进新任务 |
