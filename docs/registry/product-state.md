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

## DEM-046 · IPD 十段 skill 挑选（2026-12-18 批·发布管线挑选清单）

- **性质**: CEO 立项令（02:27:11·池录 63f00e0cf）→ 项①清单卷 bd6434ad8（COO 领项·25 全遍历留痕 19+6）→ G1 门宣告达（COS 代批授权形 02:52）→ COO 窗令转达（06:37）——挑选状态在此落位为发布管线挑选清单（registry 正位）
- **挑选判据**: 项①卷件二表挑选状态列+IPD 十段规格表⑤列（源=coo-item1-skill-spec-20261218.md@bd6434ad8·照录形）

### IPD 十段 × 挑选 skill 映射（⑤列正形）

| # | IPD 阶段 | 挑选 skill |
|---|---|---|
| 1 | DISCOVERY | tri-grill-me |
| 2 | INTELLIGENCE | tri-grill-docs（+M 面现役收编条款·CEO 02:30:05） |
| 3 | DESIGNING | tri-to-spec · tri-codebase-design · tri-domain-modeling · tri-prototype · tri-improve-codebase-architecture · tri-wayfinder |
| 4 | CODING | tri-implement · tri-tdd · tri-to-tickets |
| 5 | VERIFY-INTEGRATION | tri-code-review |
| 6 | REDTEAM | tri-diagnosing-bugs |
| 7 | QA | tri-tdd |
| 8 | DEPLOYMENT | （现役无专 skill·如实注候形） |
| 9 | ASSURANCE | （现役无专 skill·如实注候形） |
| 10 | DELIVERY | （现役无专 skill·如实注候形） |

- **横切全段**: tri-ask（总路由）· tri-research · tri-triage · tri-handoff（阶段桥）· tri-teach · tri-writing-great-skills（作者面）· tri-d-lookup（纪律前置）
- **FADE-011 族**（非十段直映）: tri-fade011-plan · tri-fade011-score · tri-fade011-close
- **周面**: tri-weekly-shift（COS 专用）

### 挑选状态全表（25 全遍历）

- **挑（24）**: engineering 19 全数（tri-ask · tri-code-review · tri-codebase-design · tri-d-lookup · tri-diagnosing-bugs · tri-domain-modeling · tri-fade011-close · tri-fade011-plan · tri-fade011-score · tri-grill-docs · tri-implement · tri-improve-codebase-architecture · tri-prototype · tri-tdd · tri-to-spec · tri-to-tickets · tri-triage · tri-wayfinder · tri-weekly-shift）+ productivity 5（tri-grill-me · tri-handoff · tri-research · tri-teach · tri-writing-great-skills）
- **不挑（1）**: grilling——用户直连面（非席用·stress-test 原语被 grill 类 skill 内部消费·不出发布拷贝）
- **发布面注**: 挑选≠各段即时启用——发布拷贝=宿主可用面落位（落位≠生效雷钉）；各段启用随 IPD 实例化推进（候批面裁量）
