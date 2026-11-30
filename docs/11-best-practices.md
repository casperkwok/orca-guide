# 11 · 最佳实践与反模式

这些不是「官方建议」，是我们跑完一轮真实链路后，愿意写进自己 SOP 的规则。

## 12 条规则

1. **一个 worktree 一个任务。**
   多 Agent 在同一个 worktree 里开 pane；不要一 Agent 一 worktree。

2. **先串行，后并行。**
   前 10 个任务单开；确认任务 spec 和 review 流程顺了，再上 2–4 个 worker。

3. **任务 spec 必须含「什么算完成」的证据。**
   目标、改动范围、允许改哪些文件、跑什么命令、输出什么结果。

4. **闭环。**
   建 → 改 → diff/review → 测试 → PR/merge → 删 worktree。配 cleanup rules，别攒僵尸。

5. **共享依赖和环境变量。**
   每个 worktree 默认没有 `node_modules`/`.env`；用仓库的 setup hooks 或共享目录，别开五个任务装五遍。

6. **权限边界要清楚。**
   worktree 只隔离代码文件，不隔离宿主机网络、`~/.ssh`、线上环境变量。生产相关仓库不要默认 Yolo。

7. **侧栏要保持可读。**
   用 `worktree set --comment` 和 `--workspace-status` 标状态；需要人看就 `--unread`。

8. **Agent 之间发消息走 `orchestration send`。**
   不要用 `terminal send` 打字；后者会打乱对方。

9. **Bots/Automations 最后上，而且先只读。**
   先手动跑顺，再建 **disabled** automation，`automations run` 测通，最后授权修改。

10. **自动修复要限范围、限轮数、禁 merge、要清理。**
    典型 prompt：只修 CI、最多 2 轮、不 force push、不 merge、修完删 worktree。

11. **merge 永远留给人。**
    Orca 的设计就是把人放在最后一道门。不要让 Bot 自动 merge 生产分支。

12. **一个任务只在一个地方开 Agent。**
    不要同时在 Orca 和别的终端里对同一个 worktree 跑两个 Agent，状态/hook 会打架。

## 反模式

| 反模式 | 后果 | 替代 |
|---|---|---|
| 一 Agent 一 worktree | 37 个僵尸目录 | 一个任务一个 worktree，多 Agent 开 pane |
| 第一天就 30 个 Agent | token 爆炸、review 爆炸 | 先 1 个，再 2–4 个 |
| 没有测试就全自动 | Agent「看起来改对了」 | 先补 typecheck/集成测试 |
| 生产仓库默认 Yolo | 误改、误发、误删 | Manual / 最小权限 |
| Bot 第一次就允许 push | 错误直接进远端 | 先只读汇报，再授权修 |
| 自动修复不清理 worktree | 又攒僵尸 | prompt 里要求 `worktree rm` |
| 用 `terminal send` 给 Agent 发消息 | 打乱对方输入 | `orchestration send` |
| 用 `path:` 猜 worktree | 选错对象 | `id:` / `name:` / `branch:` |
| 从不看 diff 就 merge | 事故 | diff + CI + 人 review |
| 把 Orca 当文件管理器/笔记工具 | 用错抽象，效率低 | 代码用 Orca，其他用 Rex |

## 成本控制

- 并行/自动修复会成倍消耗你自己的 Claude/Codex 订阅。
- 给自动化设「最多 N 轮」「只在 CI 失败时」「只在特定仓库」。
- 先用小任务观察一次完整 run，再扩大范围。
- 定期看 `automations runs` 和 Bot 的 usage。

## 安全清单

- [ ] 生产仓库不用 Yolo
- [ ] Bot 的 connector 用最小权限（只给需要的仓库/组织）
- [ ] 自动化 prompt 不含密钥
- [ ] `--results-to thread` 的内容可以公开给 PR 参与者
- [ ] 自动修复不允许 force push / merge
- [ ] worktree 清理有闭环
