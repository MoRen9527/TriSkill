# mattpocock/skills 吸收分析报告

> 基于 vendor 快照 `vendor/mattpocock-skills/`（2026-07），面向赛博公司 IPD 开发流程集成

---

## 1. 上游项目概况

**mattpocock/skills** 是一个把 LLM agent 的"skill"当作资产管理、通过项目仓库集中维护的开源技能库。每个 skill 是一个 `SKILL.md` 文件，包含：

- **YAML frontmatter**：`name`, `description`, `disable-model-invocation`（是否仅用户触发）
- **Markdown body**：skill 执行的规则、流程、模板和约束

**分类体系**：
- `engineering/`（12个）：ask-triskill, grill-with-docs, to-spec, to-tickets, implement, tdd, code-review, diagnosing-bugs, improve-codebase-architecture, triage, wayfinder, research
- `productivity/`（5个）：handoff, grill-me, teach, prototype, writing-great-skills
- 其他：deprecated/, in-progress/, misc/, personal/

**核心哲学**：
- skill 是有向图的节点，ask-triskill 是路由中心
- 主流程：grill-with-docs → to-spec → to-tickets → implement（内部驱动 tdd → code-review）
- 两个"匝道"（on-ramp）：triage、diagnosing-bugs
- Model-invoked skill 是底层引擎，User-invoked skill 是上层入口

---

## 2. 八个核心 Skill 深度分析

### 2.1 ask-triskill → ask-triskill（总路由）

**上游功能**：skill 体系的总路由。定义"主流程 + on-ramp + standalone"三层架构。当 agent 不知道用哪个 skill 时，从 ask-triskill 查询。

**IPD 映射**：全部阶段。任何 agent 在任何阶段都可以先查 ask-triskill 看有没有能用的 skill。

**CEO 决策（2026-07-11）**：
- 重命名：ask-triskill → ask-triskill
- 替换所有 `matt` 引用为 `triskill`
- 将主流程映射到 IPD 阶段：grill-with-docs(DESIGNING) → to-spec(DESIGNING→CODING) → to-tickets(CODING) → implement(CODING)
- 增加赛博公司特有的入口：`/中央收口`、`/开始会议`、`/结束会议`

**触发方式**：User-invoked

---

### 2.2 handoff（IPD 角色流转）

**上游功能**：将当前会话上下文压缩为 markdown handoff 文件，保存到 OS 临时目录，供新 agent 会话接力。包含：
- 上下文摘要
- 建议后续使用的 skill
- 引用已有工件（路径/URL，不重复内容）
- 敏感信息脱敏

**为什么比 JSON 更丰富**：handoff 传递的是**完整的对话语义**——包括假设、权衡过程、被否决的方案、情绪基调——这些是结构化 JSON 无法承载的。

**IPD 映射**：
- CEO → 总助：CEO 的原始输入 + 初步判断
- 总助 → CPO：翻译后的需求 + 阶段合约 + 门禁标准
- CPO → CTO：产品决策 + PRD 上下文
- CTO → 开发人员：技术设计 + 实现约束

**CEO 决策（2026-07-11）**：
- 增加 IPD 阶段合约模板
- 嵌入门禁检查清单
- 支持 `@角色名` 格式指定接收方
- handoff 文件名格式：`{IPD阶段}-{角色}-{日期}.handoff.md`

**触发方式**：User-invoked

---

### 2.3 grill-me（7 槽位配合）

**上游功能**：无代码库的 relentless interview。调用底层 `/grilling` 引擎，逐个问题深入追问，直到计划或设计变得具体可执行。**无状态**——不保存、不建 CONTEXT.md。

**与 7 槽位契约的关系**：grill-me 是"提问引擎"，7 槽位是"回答骨架"。总助用 grill-me 向 CEO 追问，在 7 个槽位上逐个加深：
1. **目标槽**：你到底要达成什么？
2. **范围槽**：边界在哪里？
3. **约束槽**：有什么不能碰？
4. **依赖槽**：需要什么前提？
5. **验收槽**：怎样算完成？
6. **风险槽**：最可能失败的点是什么？
7. **优先级槽**：如果只能做一半，留哪一半？

**IPD 映射**：DISCOVERY 专用。CEO 模糊想法→具体可执行计划，DISCOVERY 结束即完成使命，通过 handoff 传给下游。总助（小贾）专用。

**CEO 决策（2026-07-11）**：
- 将 7 槽位嵌入 grill-me 的问题模板
- 每个槽位预设 3-5 个追问方向
- 与 BusinessStrategy 联动做边界验证

**触发方式**：User-invoked

---

### 2.4 grill-with-docs（CPO/CTO 设计阶段）

**上游功能**：有代码库的 relentless interview。产出物：
- ADR（Architecture Decision Records）
- Glossary（共享词汇表）
- CONTEXT.md（供下游 agent 使用）

调用 `/grilling` + `/domain-modeling` 两个底层引擎。

**与 grill-me 的区别**：grill-with-docs 有代码库上下文和产出文档，grill-me 是纯对话。

**IPD 映射**：INTELLIGENCE → DESIGNING。CPO 做产品设计时用，CTO 做技术设计时用。

**CEO 决策（2026-07-11）**：
- ADR 格式对齐赛博公司 `docs/registry/` 的 ADR 模板
- 词汇表对接模块 `business-state.md` 的术语定义
- 设计阶段文档输出到模块 `docs/product/` 或 `docs/engineering/`

**触发方式**：User-invoked

---

### 2.5 to-spec（to-prd，CPO 专用）

**上游功能**：从对话直接**合成** spec（不重新采访）。输出六段模板：
1. Problem Statement
2. Solution
3. User Stories
4. Implementation Decisions
5. Testing Decisions
6. Out of Scope

发布到 issue tracker 并打上 `ready-for-agent` 标签。

**IPD 映射**：DESIGNING → CODING 的门禁产出。CPO 用此 skill 将设计阶段的对话合成为正式 PRD。

**CEO 决策（2026-07-11）**：
- 模板对齐赛博公司 PRD 格式
- 连接到 TriDev 的 PRD 分叉流程
- 增加门禁检查：BusinessStrategy 边界验证、资源估算

**触发方式**：User-invoked

---

### 2.6 tdd（TriTest + CTO）

**上游功能**：TDD red-green loop 规范。定义：
- **Seam 概念**：在哪里切测试边界（public interface / external adapter）
- **Anti-patterns**：implementation-coupled tests、tautological tests、horizontal slicing
- **Loop 规则**：red first, one slice at a time, refactoring NOT part of loop

**注意**：tdd 是 Model-invoked skill——agent 在实现过程中自动触发遵守，不是用户手动画的。

**IPD 映射**：CODING（持续）、VERIFY-INTEGRATION。TriTest 测试人员 + CTO 开发人员共同遵守。

**CEO 决策（2026-07-11）**：
- 增加 Tri 特有的模块 seam 模式（模块间接口测试）
- 对接 TriDev VERIFY 阶段的自动化检查

**触发方式**：Model-invoked

---

### 2.7 diagnosing-bugs（CTO + 开发人员）

**上游功能**：6 阶段 bug 诊断纪律。这是所有 skill 中**最详尽**的（~300 行）：
1. **Build feedback loop**：核心技能——不建立反馈回路就不看代码
2. **Reproduce + minimise**：缩小复现范围
3. **Hypothesise**：3-5 个排名的假设
4. **Instrument**：一次只验证一个变量
5. **Fix**：修复 + 回归测试
6. **Cleanup**：事后回顾 + 防止复发

**核心哲学**："不建 feedback loop 不看代码"——这是区别于普通 debug 的关键。

**IPD 映射**：QA、REDTEAM 阶段。CTO + TriDev 开发人员使用。

**CEO 决策（2026-07-11）**：最小——调试纪律是跨项目通用的。

**触发方式**：Model-invoked

---

### 2.8 teach（RAndDTrainer，TriTraining）

**上游功能**：多会话教学系统。创建 workspace 文件结构：
- `MISSION.md`：教学目标
- `reference/`：参考材料
- `lessons/`：课程（按顺序编号）
- `learning-records/`：学员学习记录
- `assets/`：练习文件
- `NOTES.md`：教员笔记

**教育哲学**：
- Knowledge（知识）+ Skills（技能）+ Wisdom（智慧）
- Fluency vs Storage Strength（流畅度 vs 存储强度）
- Zone of Proximal Development（最近发展区）

**IPD 映射**：跨阶段。RAndDTrainer 在 TriTraining 模块中使用。

**CEO 决策（2026-07-11）**：
- TriSkill 管方法论（teach skill 定义），TriTraining 管内容（MISSION.md/lessons/assets）
- lesson 模板增加 Tri 特有内容（模块架构、IPD 流程等）
- learning-records 对接员工 knowledge wiki

**触发方式**：User-invoked

---

## 3. IPD 10 阶段与 Skill 映射

| IPD 阶段 | 核心 Skill | 主要角色 | 说明 |
|----------|-----------|----------|------|
| DISCOVERY | ask-triskill, grill-me | CEO → 总助 | 模糊想法→具体计划（grill-me 仅此阶段） |
| INTELLIGENCE | grill-with-docs, research | 总助, CPO | 调研 + 需求深化（grill-me 已在 DISCOVERY 完成） |
| DESIGNING | grill-with-docs, to-spec, prototype | CPO, CTO | 产品/技术设计 |
| CODING | implement, tdd, to-tickets | CTO, TriDev | 实现 |
| VERIFY-INTEGRATION | tdd, code-review | TriTest, CTO | 质量验证 |
| QA | diagnosing-bugs, triage | TriTest | 缺陷管理 |
| REDTEAM | diagnosing-bugs | TriTest | 安全/边界测试 |
| DEPLOY | （待补充 TriSkill） | TriOps | 部署 |
| OPERATE | （待补充 TriSkill） | TriOps | 运营 |
| RETIRE | （待补充 TriSkill） | TriOps | 退役 |
| **跨阶段** | ask-triskill, handoff, teach | 全体/培训 | 路由/交接/培训 |

---

## 4. 吸收优先级（Wave 策略）

### Wave 0：立即吸收（本周）——CEO 已确认全部吸收，按 Wave 分批次执行
| Skill | 理由 |
|-------|------|
| ask-triskill | 总路由——没有它，其他 skill 无法被有效发现和调用 |
| handoff | IPD 角色流转的核心基础设施——没有它，阶段间交接只能用 JSON |
| grill-me | 总助最直接可用的产能工具——马上提升 CEO 需求翻译质量 |

### Wave 1：短期吸收（1-2 周）
| Skill | 理由 |
|-------|------|
| grill-with-docs | CPO/CTO 设计产能提升——产出 ADR + glossary |
| to-spec（to-prd） | CPO PRD 产出标准化 |
| tdd | TriTest + CTO 质量基线 |

### Wave 2：中期吸收（当前开发阶段内）
| Skill | 理由 |
|-------|------|
| diagnosing-bugs | 调试纪律——等项目有足够代码量后自然需要 |
| teach | 培训系统——等 TriTraining 模块初始化时同步启用 |
| implement | 实现流程——与 to-spec/to-tickets 形成完整链路 |
| code-review | 质量门禁——与 tdd 配合 |

### Wave 3：长期参考
| Skill | 理由 |
|-------|------|
| triage, wayfinder, research, prototype | 有价值但当前阶段非必要 |
| improve-codebase-architecture, domain-modeling, codebase-design | 底层引擎，需上层流程成熟后再整合 |
| writing-great-skills | TriSkill 自身成熟后回头看 |

---

## 5. 适配改造清单

### 5.1 通用改造
- [ ] 命名规范：上游原名作为 vendor 引用保留，TriSkill 自有 skill 统一加 `tri-` 前缀
- [ ] 术语替换：`matt` → `triskill`，GitHub issue tracker → 赛博公司任务系统
- [ ] 路径适配：skill 文件引用路径从上游 `.github/` 改为 TriSkill 自有目录

### 5.2 ask-triskill 改造
- [ ] 重写路由图：将上游主流程映射到 IPD 阶段
- [ ] 增加赛博公司特有入口：中央收口、会议开闭环、registry 查询
- [ ] 角色-阶段-skill 三维映射表

### 5.3 handoff 改造
- [ ] 增加 IPD 阶段合约模板
- [ ] 增加门禁检查清单
- [ ] 支持 `@角色名` 接收方格式
- [ ] 文件命名：`{IPD阶段}-{角色}-{日期}.handoff.md`

### 5.4 grill-me 改造
- [ ] 嵌入 7 槽位问题模板
- [ ] 每个槽位预设追问方向
- [ ] 联动 BusinessStrategy 做边界验证

### 5.5 grill-with-docs / to-spec 改造
- [ ] 模板对齐赛博公司 PRD/ADR 格式
- [ ] 对接 TriDev PRD 分叉流程
- [ ] 增加门禁检查

### 5.6 tdd / code-review 改造
- [ ] 增加 Tri 模块 seam 模式
- [ ] 对接 VERIFY 自动化检查

---

## 6. CEO 决策（2026-07-11 已拍板）

1. **命名策略**：保留上游原名（ask-triskill）还是统一 tri- 前缀（ask-triskill）？建议：vendor 引用保留原名，TriSkill 自有 skill 用 tri- 前缀
2. **吸收范围**：✅ 全部 22 个 skill。按 Wave 策略分批次执行（Wave 0→1→2→3），不跳级
3. **目录结构**：✅ 与原项目保持一致——`skills/engineering/`、`skills/productivity/` 等分类目录
4. **teach 归属**：✅ TriSkill 管方法论（teach skill 定义），TriTraining 管内容（MISSION.md/lessons/assets）
5. **vendor 更新策略**：✅ 快照 + 独立演进（与 TriMC、TriDev 等模块吸收链策略一致）

---

## 7. 跨 Runtime 适配策略（CEO 2026-07-11 提问）

### 问题
当前 copilot-host 阶段用 Copilot 原生 skill 机制，目标 TriMC 阶段用 Claude Code + 四组件编排。TriSkill 如何做到两边适配？

### 答案：知识层与加载层分离

TriSkill 的 skill 定义是**纯知识层**（Markdown + YAML frontmatter）——不绑定任何 runtime。区别只在"谁来加载、怎么注入"：

| 阶段 | Runtime | Skill 加载方式 | TriSkill 职责 |
|------|---------|---------------|--------------|
| **当前 copilot-host** | Copilot session | Copilot 原生 SKILL.md 机制（`skill` tool / `.agent.md` 引用） | 产出 SKILL.md，放在 agent 可发现位置 |
| **目标 TriMC** | Claude Code + 四组件 | TriMC Context Builder 在 agent 启动时将 skill 注入 CLAUDE.md / custom commands | 同一份 SKILL.md，通过 Context Builder 适配器注入 |

### 同一个 `tri-handoff/SKILL.md`，两个阶段都能用

内容不变，加载方式不同：
- **Copilot-host**：agent 的 `.agent.md` 中写 `@skill:tri-handoff`，Copilot 原生加载
- **TriMC**：Context Builder 读取 `TriSkill/skills/productivity/tri-handoff/SKILL.md`，注入到 Claude Code 的上下文

### 当前状态与风险

- TriSkill 内容层：不受影响，现在就可以产出全部 22 个 skill 定义
- TriMC Context Builder：处于"四组件已定义、待实现"阶段（Phase 2）
- **CTO 待办**：Phase 2 设计 Context Builder 时，将 TriSkill 作为 skill 注入源之一纳入设计
- **风险**：低——skill 定义文件本身是 runtime-agnostic 的，不会因为 runtime 切换而作废

---

## 8. 风险与限制

| 风险 | 严重度 | 说明 |
|------|--------|------|
| 上游演进 | 低 | 一次性快照 + 独立演进策略下影响可控 |
| skill 膨胀 | 中 | 22 个 skill 全部吸收可能超出当前团队规模；Wave 策略控制 |
| 命名分歧 | 低 | 上游名称与 Tri 命名冲突时可重命名 |
| 执行依赖 | 中 | skill 是 .md 定义文件——最终执行质量依赖 agent 的 LLM 能力，非 TriSkill 可控 |
| 测试缺失 | 低 | skill 无代码，通过 agent 对话手动验证；短期可接受 |

---

> **生成时间**：2026-07-11 | **作者**：CEOChiefOfStaff（小贾）| **状态**：待 CEO 审阅
---

## 9. CEO 决策记录

| # | 决策点 | 结果 | 日期 |
|---|--------|------|------|
| 1 | 命名策略 | 统一 tri- 前缀 | 2026-07-11 |
| 2 | 吸收范围 | 全部 22 个 skill（Wave 执行） | 2026-07-11 |
| 3 | 目录结构 | 与原项目一致（skills/engineering/ 等） | 2026-07-11 |
| 4 | teach 归属 | TriSkill 方法论，TriTraining 内容 | 2026-07-11 |
| 5 | vendor 更新 | 快照+独立演进（与全模块一致） | 2026-07-11 |