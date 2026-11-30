# 12 · 故障排查

以下都是我们真实遇到过的，不是从 issue 里抄的。

## App / 运行时

| 症状 | 原因 | 处理 |
|---|---|---|
| `orca status` ready，但没窗口 | `orca open` 后台启动，不抢前台 | 点 Dock / Cmd+Tab / `open -a Orca` |
| `graph_not_ready` | 启动中 | 等 5–10 秒；再不行重启 App |
| `orca open` 不起作用 | 已有 runtime，或 App 在后台 | `orca status` 看状态；必要时 `open -a Orca` |
| App 和 CLI 版本不一致 | 升级了其中一个 | `orca --version`；对齐后重跑 `orca skills get` |

## Agent

| 症状 | 原因 | 处理 |
|---|---|---|
| `agent installed` 里没有目标 Agent | 本机没装对应 CLI | 先装 CLI 并登录；或用 `account add` |
| Agent 报缺环境变量 / 401 | Orca pane 不继承你当前 shell 的全部环境 | 用 managed account；或写一个启动 wrapper 显式注入；不要把 key 写进 argv |
| `terminal_handle_stale` | Orca 重启后 handle 失效 | 重新 `terminal list`，用新 handle |
| Agent 卡在 trust / permission 菜单 | 新目录/新 hooks 需要确认 | 人来确认；不要用 `terminal send` 替它按 |
| chat 和 terminal 不是同一个会话 | 两种 surface 的 ID 不同 | `agent list` 分别看；chat 的 ID 在 `/clear` 后不变，terminal 会变 |

## Worktree

| 症状 | 原因 | 处理 |
|---|---|---|
| selector 有歧义 | 多个 workspace 匹配 | `worktree ps --json` 拿 `id:`/`identity:`/`folder:` 精确选择 |
| folder workspace 不能 activate | CLI 暂不支持 | 在 Orca 侧栏打开 |
| `worktree rm` 拒绝 | 有未合并改动 | 先看 diff；确认后再 `--force` |
| 删完侧栏还在 | 可能删的是 folder 条目或 UI 缓存 | `worktree ps --json` 确认；刷新 |
| 新 worktree 没有 `node_modules`/`.env` | worktree 是干净 checkout | 仓库 setup hooks / 共享依赖 / `.worktreeinclude` |

## 浏览器

| 症状 | 原因 | 处理 |
|---|---|---|
| `browser_stale_ref` | 导航/点击后 ref 失效 | 重新 `snapshot` |
| `browser_no_tab` | 没有打开 tab | `orca tab create --url ...` |
| 点击没反应 | 页面变化/弹窗/文件选择器 | `tab list` 看 popup；重新 snapshot；用 `upload` |
| 密码不想进 argv | 安全 | `--value-stdin` |

## Computer Use

| 症状 | 原因 | 处理 |
|---|---|---|
| `permission_denied`，但 permissions 显示 granted | TCC 缓存/授权对象错了 | 删旧条目，把 `Orca Computer Use.app` 拖进辅助功能；重启 Orca |
| 控制 System Settings 失败 | 控制它本身也需要辅助功能 | 这一步只能人手动授权 |
| 窗口列表为空 | Orca 没有窗口/被最小化 | `open -a Orca`；`get-app-state --restore-window` |
| 元素索引失效 | UI 变了 | 重新 `get-app-state` |

## Orca Cloud / Bots

| 症状 | 原因 | 处理 |
|---|---|---|
| `Run this from a bot's chat.` | CLI 不在 Bot chat 上下文 | 在 Bot 的 Home Chat 里跑；第一个 Bot 在 UI 建 |
| GitHub 连接要求登录 Orca Cloud | 事件/Bot 走云 | 按卡片登录；GitHub `gh` 登录不等于 Orca Cloud 登录 |
| `127.0.0.1:<port>` 回调 `ERR_CONNECTION_REFUSED` | 登录链接过期/本地回调已关 | 重新发起 connector，拿新链接立即完成 |
| `An automation cannot move between a bot and a project.` | Bot automation 不能改成 project automation | 留在 Bot home，在 prompt 里让它自己 `worktree create --repo ...` |
| Bot 不动 | connector 未连接/事件没到/automation disabled | `bot list`、`automations list`、`automations runs` 三条一起看 |

## CI / 测试

| 症状 | 原因 | 处理 |
|---|---|---|
| smoke test 在 CI 里 401 | CI 设了 inbound secret，但测试不带 header | 不设 secret，走 loopback；或让测试带 header |
| typecheck 通过但 smoke 跳过 | `needs: typecheck` | 先修 typecheck |
| CI 里没有 `node_modules` | 新 worktree/新 runner | `pnpm install --frozen-lockfile` |
| Bot 修完不清理 worktree | prompt 没要求 | 在 prompt 末尾加 `orca worktree rm` |

## 诊断命令

```bash
orca status --json
orca worktree ps --json
orca agent list --json
orca terminal list --worktree <selector> --json
orca automations list --json
orca automations runs --id <id> --json
orca bot list --json
orca computer permissions --json
http://localhost:<port>   # 本地服务
```
