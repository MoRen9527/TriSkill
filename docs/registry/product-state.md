# TriSkill Product State Registry

## Skill 清单

### Wave 0 — 基础设施（✅ 已产出）

| Skill | 分类 | 调用方式 | 主要使用者 | IPD 阶段 |
|-------|------|---------|----------|---------|
| tri-ask | engineering | 用户调用 | 所有角色 | 全流程（路由查询） |
| tri-handoff | productivity | 用户调用 | 所有角色 | 阶段间交接 |
| tri-grill-me | productivity | 用户调用 | CEOChiefOfStaff | DISCOVERY |
| grilling | productivity | 模型调用 | (原语，被 grill 类 skill 调用) | — |

### Wave 1 — 产品化与测试（⏳ 进行中）

| Skill | 上游来源 | 分类 | 主要使用者 | 状态 |
|-------|---------|------|----------|------|
| tri-grill-docs | grill-with-docs | engineering | CPO | ✅ SKILL.md 已产出 |
| tri-to-spec | to-spec | engineering | CPO / CTO | ✅ SKILL.md 已产出（含原 tri-to-prd 范围） |
| tri-to-tickets | to-tickets | engineering | CPO / CTO | ✅ SKILL.md 已产出 |
| tri-tdd | tdd | engineering | CTO | ✅ SKILL.md + tests.md + mocking.md 已产出 |
| tri-to-spec | to-spec | engineering | CPO / CTO | ✅ SKILL.md 已产出（CPO 创建初始版本，CTO 扩展技术章节） |

> **2026-07-11 修订 1：** 上游 vendor 不存在 `to-prd` skill。`to-spec` 源码明确写 "you may know this document as a PRD"。`tri-to-spec` 合并了原 `tri-to-prd` 的产品面范围。
>
> **2026-07-11 修订 2：** `tri-spec` 独立 skill 取消。`tri-to-spec` 的 Implementation Decisions 和 Testing Decisions 已覆盖 CTO 技术深度范围，不需要额外 spec 文档。CTO 直接扩展 `tri-to-spec`。

### Wave 2 — 开发与调试（✅ 已产出）

| Skill | 上游来源 | 分类 | 主要使用者 | 状态 |
|-------|---------|------|----------|------|
| tri-implement | implement | engineering | CTO | ✅ SKILL.md（CODING 执行框架） |
| tri-code-review | code-review | engineering | CTO | ✅ SKILL.md（两轴评审：Spec + Code） |
| tri-diagnosing-bugs | diagnosing-bugs | engineering | CTO | ✅ SKILL.md（6 阶段诊断闭环） |
| tri-teach | teach | productivity | RAndDTrainer | ✅ SKILL.md（三柱教学法） |

### Wave 3 — 长期参考（✅ 已产出）

#### Wave 3A — DESIGNING 基础技能（✅ 已产出）

| Skill | 上游来源 | 分类 | 状态 |
|-------|---------|------|------|
| tri-codebase-design | codebase-design | engineering | ✅ SKILL.md + DEEPENING.md + DESIGN-IT-TWICE.md |
| tri-domain-modeling | domain-modeling | engineering | ✅ SKILL.md + CONTEXT-FORMAT.md + ADR-FORMAT.md |
| tri-prototype | prototype | engineering | ✅ SKILL.md + LOGIC.md + UI.md |

#### Wave 3B — 并行研究技能（✅ 已产出）

| Skill | 上游来源 | 分类 | 状态 |
|-------|---------|------|------|
| tri-research | research | productivity | ✅ SKILL.md |
| tri-wayfinder | wayfinder | engineering | ✅ SKILL.md（本地 Markdown tracker 适配） |

#### Wave 3C — 架构诊断技能（✅ 已产出）

| Skill | 上游来源 | 分类 | 状态 |
|-------|---------|------|------|
| tri-triage | triage | engineering | ✅ SKILL.md + AGENT-BRIEF.md + OUT-OF-SCOPE.md（本地 tracker 适配） |
| tri-improve-codebase-architecture | improve-codebase-architecture | engineering | ✅ SKILL.md + HTML-REPORT.md（Windows temp 适配） |

#### Wave 3D — 写作与设置（✅ 已产出）

| Skill | 上游来源 | 分类 | 状态 |
|-------|---------|------|------|
| tri-writing-great-skills | writing-great-skills | productivity | ✅ SKILL.md + GLOSSARY.md（25KB 术语表，含 TriMetaverse 实映射） |
| tri-setup | setup-matt-pocock-skills | misc | 📋 延期（非阻塞：当前 TriSkill 18 个 skill 已通过 tri-ask 路由正常工作） |

## 成熟度评估

| 维度 | 状态 |
|------|------|
| vendor 基线 | ✅ 完成（39 个 SKILL.md，MIT 协议） |
| 吸收分析 | ✅ 完成（14KB 分析报告） |
| Wave 0 自有 skill | ✅ 完成（tri-ask / tri-handoff / tri-grill-me） |
| Wave 1 产品侧 skill | ✅ CPO 侧完成（tri-grill-docs / tri-to-spec / tri-to-tickets） |
| Wave 1 技术侧 skill | ✅ CTO 完成（tri-tdd） |
| Wave 2 自有 skill | ✅ 完成（tri-implement / tri-code-review / tri-diagnosing-bugs / tri-teach） |
| Wave 3A 自有 skill | ✅ CTO 完成（tri-codebase-design / tri-domain-modeling / tri-prototype） |
| Wave 3B 自有 skill | ✅ CTO 完成（tri-research / tri-wayfinder） |
| Wave 3C 自有 skill | ✅ CTO 完成（tri-triage / tri-improve-codebase-architecture，共 5 文件） |
| Wave 3D 自有 skill | ✅ 完成（tri-writing-great-skills SKILL.md + GLOSSARY.md，25KB 术语表）；tri-setup 延期 |
| 跨 Runtime 适配 | ⏳ 依赖 TriMC Phase 2 |
