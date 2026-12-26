# Agent guidelines

规则说明文件：这份仓库是什么、怎么读。英文原版在 [README.md](README.md)；两版内容对应，不一致时以英文版为准。

AsterCommunity 组织交给编码 agent 的规则——实现、review 与协调。它们记录了我们在 Forge、Drive、Yggdrasil 和 ACME 代码库上跑多 agent 工程轮次的方式：agent 动代码前必须读什么、工作如何验证与评审、lead 和 coordinator 用哪些工作模式。

冲突时只有一个文件赢：`engineering-standards.md`。各产品仓库的 `AGENTS.md` 只补充产品、架构与命令细节，永远不覆盖它。

## 阅读顺序

| 文件 | 谁读 | 内容 |
|---|---|---|
| `engineering-standards.md` | **每个 agent，第一个读** | 合并后的代码与流程标准（简洁优先、Forge 范围、API、状态、测试、风格、流程、共享机器、教训） |
| `common-rules.md` | 每个实现 agent | Git/PR 安全、验证、review 阈值、GPG、容器、shell 坑 |
| `modes/` | lead 与 coordinator | 工作模式：lead、fast-fix、safe fast-fix、AFK、stacked PRs |
| `briefs/review-agent.md` | 只读代审 agent | 替代一轮评审：严重度、原始计数、阈值 |
| `adoption/subagent-rules.example.md` | 产品 lead(Drive、Ygg、ACME) | 给 sub-agent 写规则时填的骨架示例 |
| `TODO/` | 所有人 | 尚未采纳的提案 |
| `skills/aster-project-review/` | 评审 lead | 可复用 skill：对任意项目做完整外部工程评审，含 LaTeX 报告流水线 |

## Skills

- [`skills/aster-project-review/`](skills/aster-project-review/SKILL.md) — 对照 Aster 标准评审外部项目的端到端流水线：侦察、并行只读证据 agent、严重度裁决，产出 tectonic 编译的 LaTeX 报告与可勾选的修复清单。

## 仅本地目录

三个目录存放战役性产物，不进 git；各含一个 stub `README.md`，保证 fresh clone 后目录布局仍然可见：

- `runtime/` — 运行中 agent 的草稿区：构建日志、patch 配置、命令记录。
- `review-packets/` — Forge beta.2 逐 crate 审查的快照包（每 crate 一对 `<crate>.md` + `<crate>.items.md`；格式见其 stub）。
- `decisions/` — 各轮 brief 引用的决策记录；它们沉淀出的长期规则已写进标准文件。

## 许可证

本仓库内容采用 [知识共享署名 4.0 国际许可协议（CC BY 4.0）](LICENSE) 授权。
