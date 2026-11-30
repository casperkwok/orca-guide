# 10 · 扩展能力：Plugins、Artifacts、Search、Accounts、Skills

这些不是每天都会用到，但知道它们存在，能省很多「自己造轮子」的时间。

## 一、Plugins

Orca 的插件可以贡献：

- App 主题 / 终端配色 / 文件图标；
- 语法高亮 / 语言包；
- 自定义编辑器；
- 侧栏面板（HTML 或 TSX）；
- palette 命令 / 快捷键；
- 带 Node worker 的面板、hooks、状态栏项；
- vm recipe。

常用命令：

```bash
orca plugin create ./my-plugin --template components --json
orca plugin dev watch ./my-plugin --check --shot ./my-plugin/.orca/shots --json
orca plugin test ./my-plugin --json
orca plugin check ./my-plugin --json
orca plugin validate ./my-plugin --json
orca plugin inspect ./my-plugin --json
orca plugin install <catalog|git|folder> --json
orca plugin enable <key> --json
orca plugin open <key> --panel <id> --json
```

规则：

- 纯数据插件（主题/图标/语法/翻译）不需要审批；
- **跑代码的插件需要 `--approve <fingerprint>`**；先 `inspect` 看它要什么权限；
- `plugin dev watch` 的 `--shot` 会生成面板的 PNG；不看图不许交付。

深度作者指南：

```bash
orca skills get orca-plugin-authoring
```

## 二、Artifacts

把 HTML/Markdown 发布成公开链接。

```bash
orca artifacts ...
```

注意：

- **只有人能打开发布开关**：Settings → Artifacts → “Allow publishing public artifact links”；
- CLI 无法授予这个权限；
- headless server 上没有 Orca 云登录，不能发布；
- 只在用户明确要求「用 Orca 发布」时用。一般要公开链接，别默认选它。

## 三、Search：搜 Agent 会话

```bash
orca search "resolveTerminalPath" --scope conversation --json
orca search "blank restore" --agent codex --since 2026-09-01 --json
orca search --index-status --json
```

- 需要人在 Settings → Agent Session History 里打开索引；CLI 开不了也关不了；
- `phase: indexing` 时结果可能不全；`--fresh` 等最多 5 秒；
- 搜的是 Agent 对话，不是文件内容；文件搜索用 `rg`。

## 四、Accounts：托管账号与热切换

```bash
orca account add --agent claude
orca account list
orca account select --agent claude --account <id|email|system>
orca account rm ...
```

适合多账号轮换、避免把 key 写进环境变量。注意：

- 托管账号的数据在 Orca 的私有目录里；
- 自己已有的订阅也可以用，不必强制托管；
- 账号切换只影响新启动的 Agent，不会改已经在跑的会话。

## 五、Skills：版本匹配的官方指南

```bash
orca skills list
orca skills get orca-cli
orca skills get orchestration
orca skills get orca-per-workspace-env
orca skills install
orca skills update
```

`orca skills get` 是**与安装版本匹配**的官方指南。遇到不确定的命令，先读它，别看旧文章。

## 六、优先级建议

1. **先学 skills get**：它是所有命令的权威来源；
2. **Search**：如果你经常要回忆「上次那个 Agent 怎么说的」；
3. **Accounts**：如果你有多个订阅/账号；
4. **Plugins**：只有你真的缺一个面板/主题/语言支持时；
5. **Artifacts**：只有你真的要发布一个公开页面时。
