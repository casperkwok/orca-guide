# 09 · 多机与环境

Orca 可以管「本机 + 远端机器 + 一次性环境」。但顺序很重要：**先把本机跑顺，再上远端。**

## 一、Hosts / SSH

```bash
orca host list --json
orca host rm --host ssh:<target-id> --json
```

SSH 目标要在**桌面 UI** 里添加（desktop client 持有 SSH 连接）；CLI 只能列出/删除。

添加后，可以把 worktree / 终端放到远端：

```bash
orca worktree create --repo <selector> --name remote-task --host ssh:<target> ...
```

注意：

- 远端要有 Orca 能用的 shell、git、Agent CLI；
- 文件路径、依赖、端口都是**远端机器**的，不是本机；
- 不要假设本机的 `~/.claude` / `~/.codex` 在远端也存在。

## 二、远程 Orca runtime / pairing

```bash
orca environment add --name devbox --pairing-code "<code>" --json
orca environment list --json
orca environment show --environment devbox --json
orca environment status --environment devbox --json
orca environment update --environment devbox --json
orca environment rollback --environment devbox --json
orca environment stop --environment devbox --json
```

headless 服务：

```bash
orca serve --port 7777 --bind 0.0.0.0 --mobile-pairing
```

- `--allow-public` / `--refuse-public` 控制公网监听；默认谨慎；
- `--mobile-pairing` 生成手机配对；
- `--grant-desktop-control` 允许远程控制桌面（谨慎）；
- `--project-root <path>` 指定服务根目录。

> `--environment` 选的是「哪个 Orca runtime 来执行命令」；`host` 是那台机器上的位置元数据。两者不是一回事。

## 三、每个 workspace 的环境 recipe（高级）

Orca 可以为每个 workspace **按需创建一次性 runtime**：云 sandbox（Vercel Sandbox / Fly / Modal 等）、VM、SSH host、本地 container。

配置在仓库的 `orca.yaml` 的 `environmentRecipes`，生命周期脚本放 `scripts/orca-vm/`。

```bash
orca vm recipe doctor
orca vm env doctor
```

关键注意事项：

- 基础快照 / 鉴权快照 / `--provision` 都是**付费步骤**，每一步要先得到明确同意；
- 快照必须在 **Orca runtime 从未运行过**的机器上做，否则 pairing key、Agent token、终端历史会一起被打进镜像，导致所有 VM 共享身份；
- 这是高级功能。先用本地 worktree，等你真的需要「每个任务一台干净机器」再上。

## 四、移动端

Orca 有 iOS / Android companion：

- 看哪些 Bot / Agent 需要你（Needs you）；
- 一键回复；
- 打开对应 worktree。

适合「看和拍板」，不适合在手机上做大段 review 或开大任务。

## 五、顺序建议

1. 本机 + 本地 worktree；
2. 本机 + 多个 Agent；
3. 本机 + Bot / Automation；
4. SSH / 远程 runtime；
5. 一次性环境 recipe。

每加一层，都会多一层网络、权限、凭据、成本。不要跳级。
