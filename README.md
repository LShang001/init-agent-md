# init-agent-md

创建和优化 AI Agent 项目指令文件（AGENTS.md + CLAUDE.md）的通用技能。

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Compatible-blue)](https://agentskills.io)
[![License](https://img.shields.io/badge/license-MIT-green)](./LICENSE)

## 双模式

| 模式 | 做什么 |
|------|--------|
| **初始化** | 为新项目侦察→起草→质量闸门→创建 AGENTS.md + CLAUDE.md |
| **优化** | 审查已有文档→逐行评分→6 异味检测→提方案→实施→验证 |

## 核心特性

- **6 种配置异味检测** — Lint 泄漏 / 上下文膨胀 / 技能泄漏 / 指令冲突 / 初始化化石 / 盲引用（基于 UFMG Brazil 100 仓库审计，91% 文件至少一种）
- **渐进披露四层架构** — AGENTS.md → 引用文件 → Skills → Hooks
- **7 机制决策框架** — 何时用 CLAUDE.md / Rule / Skill / Hook / Subagent / OutputStyle / AppendPrompt（来自 Anthropic 官方指南 2026.06）
- **160 指令崩溃点警示** — 超过 160 条指令后模型完美遵循率→0%（arXiv 2607.19257）

## 量化效果

3 场景 × 2 配置的对照实验（with-skill vs baseline）：

| 指标 | With Skill | Without | Delta |
|------|-----------|---------|-------|
| 通过率 | **100%** | 53% | **+47pp** |
| 初始化场景 | 100% | 33% | +67pp |

## 安装

```bash
# 克隆到 Agent Skills 标准路径
git clone https://github.com/<your-username>/init-agent-md.git ~/.agents/skills/init-agent-md

# Claude Code 用户：建立 symlink bridge（一次性）
# Windows (PowerShell):
cmd /c mklink /D "$env:USERPROFILE\.claude\skills\init-agent-md" "$env:USERPROFILE\.agents\skills\init-agent-md"
# macOS / Linux:
ln -s ~/.agents/skills/init-agent-md ~/.claude/skills/init-agent-md
```

支持所有 agentskills.io 兼容工具：Claude Code / Codex / Gemini CLI / Cursor / OpenCode / Copilot / Windsurf。

## 文件结构

```
init-agent-md/
├── SKILL.md                         # 主技能文件（343 行）
├── references/
│   ├── best-practices.md            # 研究依据（12 篇论文/报告）
│   └── quality-checklist.md         # 验证清单 + 异味检测
└── assets/
    └── AGENTS.md.tmpl               # 六节通用模板
```

## 许可证

MIT
