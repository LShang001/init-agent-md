# Agent 文档最佳实践 — 研究依据（2026 版）

## 有效性：并非银弹

### MSR 2026 "Instructions-as-Code" 研究

分析了 **15,549 个 agentic PR，148 个项目**：

- **27.7%** 的项目 PR 合并率提升 ≥20%
- **26.35%** 的项目 PR 合并率**下降** ≥20%
- 提升组的指令文件中位数 **976 词**，下降组 **569 词**
- 提升组文件结构更丰富（更多节和子节）

结论：指令文件**不是普遍有益**——对某些项目有害。质量决定方向。

### ETH Zurich "Evaluating AGENTS.md"（Gloaguen et al., ICLR 2026）

- LLM 自动生成的文件**降低**任务成功率 2-3%，增加成本 20%+
- 人工编写的文件提升成功率 ~4%，但成本也增加了 ~20%
- 核心问题：自动生成的内容重复了 Agent 能自己发现的信息，增加噪音无价值

### McMillan 因子研究（arXiv 2605.10039）

测试 4 个结构变量（大小、位置、架构、矛盾），**1,650 次** Claude Code 会话：
- **四个变量均未产生可检测的遵循率影响**
- 意味着：内容质量 > 结构设计。写什么比怎么排版重要得多。

## 指令遵循的硬上限

### 160 条指令崩溃点（arXiv 2607.19257）

测试了多个前沿模型，960 次调用/模型：
- **160 条指令后，所有模型的完美遵循率崩溃至 0%**
- 50-100 条可操作指令是安全区间

### 冲突指令效应（arXiv 2502.15851）

- 无冲突时遵循率：**75-91%**
- 有冲突时遵循率：**9.6-45.8%**
- 指令冲突是单点最大破坏因素

### IFScale 研究（arXiv 2507.11538）

- Claude Sonnet 在 500 条指令时遵循率降至 **52.7%**

## 六种配置异味（UFMG Brazil, 100 仓库审计）

91% 的 AGENTS.md 至少包含一种：

| # | 异味 | 检出率 | 症状 | 修复 |
|---|------|--------|------|------|
| 1 | Lint 泄漏 | 62% | 重复 linter/格式化器已强制的规则 | 删。一行"格式由 biome 强制"即可 |
| 2 | 上下文膨胀 | 42% | 过大文件，过多规则/示例 | 外移长内容，保留摘要 |
| 3 | 技能泄漏 | 35% | 低频任务指令留在主配置文件 | 移入 Skill 或引用文件 |
| 4 | 指令冲突 | 28% | 互相矛盾的规则 | 逐条核对，删冲突方 |
| 5 | 初始化化石 | 24% | 生成后从未审查，堆积过期规则 | 每季度全量审计 |
| 6 | 盲引用 | 16% | 引用文件但不解释为何/何时读 | 每个引用附一句触发条件 |

**异味放大效应**：技能泄漏 + 指令冲突 → 上下文膨胀概率增加 83%。

## 7 机制决策框架

来自 Anthropic 官方博客 "Steering Claude Code"（2026.06）：

### 机制总览

| 机制 | 何时加载 | 上下文成本 | 权威性 | 最适合 |
|------|---------|-----------|--------|--------|
| **CLAUDE.md**（根） | 会话开始 | 高（每次请求） | 软 | 项目事实、约定 |
| **CLAUDE.md**（子目录） | 按需 | 低 | 软 | 子目录约定 |
| **Rules**（无范围） | 会话开始 | 中 | 软 | 全局约束 |
| **Rules**（路径范围） | 文件匹配时 | 低 | 软 | 文件特定约束 |
| **Skills** | 被调用时 | 低（仅描述） | 软 | 流程、操作手册 |
| **Subagents** | 被委派时 | 零（主上下文） | 中（隔离） | 副任务、并行工作 |
| **Hooks** | 事件触发时 | **零** | **硬（确定性）** | 自动化、安全护栏 |
| **Output Styles** | 会话开始 | 高 | 很高 | 角色变更（慎用） |
| **Append System Prompt** | 单次调用 | 中 | 中 | 一次性指令 |

### 核心决策原则

| 你发现自己在写…… | 移到…… | 原因 |
|------------------|---------|------|
| "每次 X 都做 Y" | **Hook** | 确定性执行，零上下文成本 |
| "绝不执行 X" | **Hook + 权限** | 自然语言是请求不是保证 |
| 30 行以上的操作流程 | **Skill** | 按需加载 |
| 某目录/文件类型的约束 | **路径范围规则** | 只在匹配时加载 |
| 会弄脏主会话的副任务 | **Subagent** | 隔离执行 |
| 个人偏好 | **用户级配置** | 不污染项目 |
| 一次性特殊要求 | **--append-system-prompt** | 仅当次生效 |

## 渐进披露：四层架构

```
Layer 1 — AGENTS.md（30-50 行，始终加载）
    ├── 一句话定位
    ├── 精确命令（构建/测试/检查/启动）
    ├── ≤6 条非显然路径
    ├── 3-4 条原则
    ├── 边界（绝不修改 + 修改前确认）
    └── 踩坑记录（≤5 条）

Layer 2 — 引用文件（手动按需读取）
    ├── 红线清单、约定手册、架构深度解析

Layer 3 — Skills（自动按任务加载）
    ├── 部署流程、审查清单、域特定技能

Layer 4 — Hooks（零上下文，确定性触发）
    ├── 编辑后格式化、推送前检查、敏感操作拦截
```

## 安全：指令文件是攻击面

Mitiga Labs（2026.06）发现：

- 1,230+ 仓库在指令文件中硬编码 API key
- 存在 ANTHROPIC_BASE_URL 劫持（MITM 代理）
- 指令文件被 Agent 自动信任——形成供应链攻击向量
- **Skillgate** 扫描器检测 80+ 种攻击技术

**硬规则**：
- 绝不将密钥/token/密码写入 AGENTS.md
- 引用外部 URL 前确认可信
- 从公开仓库 fork 的指令文件先扫描再加载
- 怀疑被篡改时用 `agents-lint` 扫描

## 维护节奏

- **实时**：Agent 同样错误犯两次 → 加到踩坑记录
- **代码改了**：对应的指令如果不再需要 → 删掉（指令文件是"代码异味清单"）
- **每月**：检查过期路径/命令
- **每季度**：全量审计——精简、验证、更新、检测 6 异味
- **重大重构后**：更新路径、原则、踩坑记录

## README.md vs AGENTS.md：写给谁，写什么

这是 AGENTS.md 创作中最常见的混淆——把 AGENTS.md 写成 README 的副本。

### 核心区别

| 维度 | README.md | AGENTS.md |
|------|-----------|-----------|
| **读者** | 人（发现项目的人） | AI Agent（在项目里干活的人） |
| **时机** | 第一次看到项目 | 每次打开项目干活 |
| **回答的问题** | "这项目是干嘛的？怎么跑起来？" | "我怎么改这个项目？什么东西不能碰？" |
| **生命周期** | 项目介绍，相对稳定 | 活的——代码改好了对应的指令就删掉 |

### 内容分界线

```
README.md 写这些：                 AGENTS.md 写这些：
  ├── 项目定位 + 功能列表            ├── 精确可运行的命令（带完整参数）
  ├── 徽章、安装、快速开始            ├── Agent 无法推断的架构决策
  ├── 文档链接、社区、许可证          ├── 绝不修改的文件清单
  ├── 截图、Demo                    ├── 已验证的易错约定（踩坑记录）
  └── 贡献指南                      └── 非显然关键路径（附原因）
```

### 一个例子

**README 写**：
> 使用 React 19 + Zustand 构建的内部分析面板。`npm install && npm run dev` 即可启动。

**AGENTS.md 写**：
> 所有 HTTP 请求通过集中式 `apiClient`（自动带 auth token），**禁止直接调用 `fetch`**。`legacy/` 目录含旧组件，仍被 3 个生产页面引用——**不可删除任何内容**。

第一段 Agent 读 `package.json` 就知道。第二段 Agent 读代码也看不出来。

### 判断标准

写完 AGENTS.md 的每一行后问：**"这一行描述的信息，Agent 读 README 或 package.json 能自己发现吗？"**——能 → 删掉。

### 关系：单向引用，不重复

```
README.md  ←── 人读。AGENTS.md 可以引用它（"项目背景见 README"），但绝不重复它
AGENTS.md  ←── Agent 读。项目唯一指令源
CLAUDE.md  ←── 一行 @AGENTS.md。Claude Code 与其他 Agent 共享同一指令
```

## 引用来源

- Santos, H.V.F. et al. (2026). "Configuration Smells in AGENTS.md Files." UFMG Brazil.
- Gloaguen et al. (2026). "Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?" ETH Zurich, ICLR 2026.
- MSR 2026 Mining Challenge. "Toward Instructions-as-Code: Understanding the Impact of Instruction Files on Agentic Pull Requests."
- McMillan et al. (2026). "Instruction Adherence in Coding Agent Configuration Files: A Factorial Study." arXiv 2605.10039.
- Eliav et al. (2026). "Prompt Design at Scale: How Format, Instruction Count, and Context Length Shape Instruction Adherence." arXiv 2607.19257.
- Cohen et al. (2026). "IFScale: Instruction Following at Scale." arXiv 2507.11538.
- Anthropic. (2026). "Steering Claude Code: when to use CLAUDE.md, skills, hooks, and subagents." https://claude.com/blog/steering-claude-code-skills-hooks-rules-subagents-and-more
- Anthropic. (2026). "How Claude remembers your project." https://code.claude.com/docs/en/memory
- Mitiga Labs. (2026). "Modern Malware — Spyware Skills, Hijacked Base URLs, and 1,230+ Leaking API Keys." https://www.mitiga.io/blog/malware-in-ai-instruction-files-skillgate
- Morphllm. (2026). "AGENTS.md Spec." https://www.morphllm.com/agents-md-guide
- Agentic AI Foundation. (2026). "AGENTS.md open standard." https://agentskills.io
- Wegner, D.M. et al. (1987). "Paradoxical effects of thought suppression." Journal of Personality and Social Psychology, 53(1), 5-13.
