# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目

[init-agent-md](https://github.com/LShang001/init-agent-md) — Agent Skills 开放标准技能。双模式：(1) 初始化为新项目创建 AGENTS.md + CLAUDE.md；(2) 优化审查改进已有文档。安装路径：`~/.agents/skills/init-agent-md/`（跨工具正本），`~/.claude/skills/init-agent-md`（Claude Code Junction 桥接）。

## 命令

```bash
# 无构建/测试/检查——这是纯文档技能
# 测试方式：在任意项目上调用技能自身
# Claude Code: /init-agent-md init <项目路径>
# 或直接说"初始化 agent 文档"/"审查 AGENTS.md"
```

## 关键路径

| 路径 | 为什么必须知道 |
|------|---------------|
| `SKILL.md` | 主技能文件——被 Agent 运行时加载执行。YAML 前页（name/description/compatibility/allowed-tools）+ Markdown 指令。修改唯一入口 |
| `references/best-practices.md` | 研究依据——12 篇论文/报告的详细引用。SKILL.md 中的每个结论都有出处锚定于此 |
| `references/quality-checklist.md` | 验证清单——长度闸门 + 6 异味检测表。优化模式逐条对照 |
| `assets/AGENTS.md.tmpl` | 通用模板——初始化模式按此结构起草。6 个必选节（项目/命令/关键路径/原则/边界/踩坑记录）+ 1 个可选节（知识沉淀协议） |

## 原则

1. **SKILL.md 是唯一指令源**——README.md 是项目介绍（给人看），不重复技能内容（给 Agent 看）
2. **自举验证**——修改技能后，用技能自身审查本仓库的 AGENTS.md（如果有）或用它初始化一个测试项目来验证
3. **SKILL.md ≤500 行**——skill-creator-plus 规范的硬上限。当前 343 行，有余量但加内容前先评估必要性
4. **研究结论必须有出处**——每个声称的百分比/阈值都要能在 `references/best-practices.md` 中找到完整引用

## 边界

**绝不修改**：
- `SKILL.md` 的 YAML 前页 `name` 字段——必须与文件夹名 `init-agent-md` 严格匹配（kebab-case），不匹配会导致技能无法被发现

**修改前必须确认**：
- 修改 SKILL.md 后 → 在至少 2 个不同项目上测试两种模式（init + optimize）
- 更新研究数据后 → 同步更新 `references/best-practices.md` 中的引用来源
- 修改 `description` 字段后 → 确认触发词仍覆盖 初始化/优化/臃肿/审查 等核心场景

## 踩坑记录

- Windows 上 `~/.claude/skills/` → `~/.agents/skills/` 必须用 **Junction**（`New-Item -ItemType Junction`），不能用 symlink（需要管理员权限）。两个路径写入同一份文件
- SKILL.md 的 `compatibility` 字段声明了 `Requires Claude Code (uses allowed-tools, argument-hint)`——这意味着在非 Claude Code 工具上 `allowed-tools` 和 `argument-hint` 会被静默忽略，技能仍可加载但可能缺少权限提示
- README.md 中的安装命令示例用的是 `LShang001/init-agent-md`——修改仓库名时必须同步更新
