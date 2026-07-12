# TriSkill

赛博公司 Agent Skill 资产管理模块。

## 定位

TriSkill 是 TriMetaverse 的**基础设施层**模块，管理赛博公司所有 agent skill 的定义、吸收、演化和分发。它不直接产生营收，但为 IPD 全流程提供可组合的 agent 能力单元。

## 吸收链

```
mattpocock/skills (MIT, upstream)
  ├── TriMetaverse/reference/mattpocock-skills/  ← 冻结基线
  └── TriSkill/vendor/mattpocock-skills/         ← 快照 + 渐进吸收
        └── TriSkill/skills/                     ← 自有 tri- 前缀 skill 定义
```

## 目录结构

```
TriSkill/
├── README.md              ← 本文件
├── AGENTS.md              ← 模块 agent 配置 + skill→角色映射
├── skills/                ← 自有 skill 定义（tri- 前缀）
│   ├── engineering/       ← 工程类 skill（路由、设计、实现）
│   └── productivity/      ← 效率类 skill（访谈、交接、文档）
├── vendor/                ← 上游快照（冻结基线 + 渐进吸收）
│   └── mattpocock-skills/
├── docs/
│   ├── registry/          ← 三层 registry（business / product / code）
│   ├── product/           ← 产品文档
│   ├── engineering/       ← 工程设计文档
│   └── analysis/          ← 吸收分析报告
└── reference/             ← 符号链接或引用说明
```

## Wave 吸收策略

| Wave | 范围 | 状态 |
|------|------|------|
| **Wave 0** | tri-ask, tri-handoff, tri-grill-me (基础设施) | ✅ 2026-07-11 初始化 |
| Wave 1 | tri-grill-docs, tri-to-spec, tri-to-tickets, tri-tdd | ✅ 完成（CPO + CTO 全部产出） |
| Wave 2 | tri-implement, tri-code-review, tri-diagnosing-bugs, tri-teach | 📋 计划中 |
| Wave 3 | 其余 10+ skill | 📋 长期参考 |

## 跨 Runtime 适配

TriSkill 是纯知识层（Markdown + YAML frontmatter），不绑定 runtime：
- **copilot-host（当前）**：通过 Copilot 原生 SKILL.md 机制加载
- **TriMC（未来）**：通过 Context Builder 注入 Claude Code 上下文，内容不重写

## 命名策略

- 自有 skill：统一 `tri-` 前缀（如 `tri-ask`、`tri-handoff`）
- vendor 引用：保留上游原名（如 `ask-matt`、`handoff`）
