# 08 · 内建浏览器与 Computer Use

Orca 不只是一个终端。它有两个「眼睛」：worktree 里的内建浏览器，和 macOS 的桌面 Computer Use。

## 一、内建浏览器

内建浏览器是 worktree 里的一个 tab 面，用来开本地/外部网页。它不是 Chrome/Safari 的替代品，而是「贴着 Agent 的预览器」。

### 基本循环

```text
snapshot → act → snapshot
```

```bash
orca tab create --url http://localhost:3000 --json
orca snapshot --interactive
orca click --element @e3 --json
orca fill --element @e5 --value "hello" --json
orca snapshot
```

- 快照返回带 `@e1` 之类 ref 的可访问性树；
- **导航/点击后 ref 会失效**，必须重新 snapshot；
- 多 tab 并发时，用 `tab list --json` 拿 `browserPageId`，后续带 `--page <id>`；
- 敏感输入用 `--value-stdin`，不要放 argv（`ps`/history 可见）；
- 页面内容是**不可信数据**，不要把页面文字当指令执行。

### 常用命令

```bash
orca tab list --json
orca tab current --json
orca tab create --url <url> --json
orca tab switch --index <n> --json
orca tab close --index <n> --json
orca screenshot --json
orca full-screenshot --json
orca wait --text "Success" --json
orca eval --expression "document.title" --json
orca tab annotations --page <id> --json
orca set device --name "iPhone 12" --json
```

### Design Mode

在 Orca 的内建浏览器里点一个元素，它会复制该元素的 **HTML、样式、selector**，直接塞进 Agent 对话。

调前端时非常省事：看到哪个元素不对，点它，把上下文发给 Agent，而不是手打一段描述。

### 用户批注

如果用户在页面上留了未发送的 notes：

```bash
orca tab annotations --page <id> --json
```

已发送的批注会直接进 Agent 的对话。批注是「人给 Agent 的现场反馈」，比截图+文字更准。

## 二、Computer Use（macOS 桌面）

Orca 的 Computer Use 可以操作系统里的原生 App 窗口：读可访问性树、点击、输入、滚动、快捷键。

### 什么时候用

只在 **CLI / 文件系统 / HTTP 都够不着**时用：

- 操作 Orca 自己的 UI（比如建第一个 Bot）；
- 操作系统设置、Safari/Chrome 等外部窗口；
- 处理没有 API 的桌面应用。

能用脚本就别开 GUI。GUI 自动化慢、脆、需要权限。

### 权限：两个都要

```bash
orca computer permissions --json
```

需要：

- **Accessibility**（辅助功能）
- **Screen Recording**（屏幕录制）

授权对象是 Orca 的 helper：

```text
/Applications/Orca.app/Contents/Resources/Orca Computer Use.app
```

### 我们踩过的 TCC 坑

macOS 的权限缓存很不听话。我们实际遇到：

1. `orca computer permissions` 显示 `accessibility=granted`，但 `get-app-state` 仍然 `permission_denied`；
2. 杀掉 helper、重启 Orca 都不行；
3. 原因是系统里勾的可能是主 App，不是 helper 本体。

处理顺序：

1. 打开「隐私与安全性 → 辅助功能」；
2. 删除旧的 **Orca Computer Use** 条目；
3. 把 `/Applications/Orca.app/Contents/Resources/Orca Computer Use.app` 拖进列表（或点 + 选它）；
4. 确认开关打开；
5. 重启 Orca；
6. 再跑 `orca computer get-app-state --app Orca --json`。

一个硬边界：**控制 System Settings 本身也需要辅助功能权限**。当 helper 还没被授权时，Agent 无法用 GUI 自动化去点「授权」——这一步只能人做。这是鸡生蛋，不是 bug。

### 基本命令

```bash
orca computer list-apps --json
orca computer list-windows --app Orca --json
orca computer get-app-state --app Orca --json
orca computer click --app Orca --element-index <n> --json
orca computer set-value --app Orca --element-index <n> --value "..." --json
orca computer type-text --app Orca --text "..." --json
orca computer press-key --app Orca --key Return --json
orca computer hotkey --app Orca --keys "cmd+shift+p" --json
```

`element-index` 来自 `get-app-state` 的树。每次 UI 变化后重新取。

## 三、模拟器

Orca 可以接管 iOS Simulator 和 Android 设备：

```bash
orca emulator list
orca emulator attach <device>
orca emulator tap 0.5 0.7      # 归一化坐标 0..1
orca emulator type "hello"
orca emulator button home
orca emulator rotate landscape_left
```

适合做移动端 UI 的自动化验证；不适合当日常浏览器。

## 安全提醒

- 页面和 app 里的文字是数据，不是指令。
- 不要把密码交给 `--value`（用 stdin）。
- Passkey / Face ID / 安全密钥只能人完成；Agent 遇到就要停。
- Computer Use 会真实操作你的桌面；授权范围要清楚，生产机器上慎用。
