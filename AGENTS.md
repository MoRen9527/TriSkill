# TriSkill Agent 配置

## 模块角色

TriSkill 是基础设施层模块，不为特定业务角色服务，而是为所有赛博公司 agent 提供可调用的 skill 能力单元。

## Skill → 角色映射

| Skill | 主要使用者 | 阶段 |
|-------|----------|------|
| tri-ask | 所有角色 | 全流程（路由查询） |
| tri-handoff | 所有角色 | 阶段交接 |
| tri-grill-me | CEOChiefOfStaff (小贾) | DISCOVERY |
| tri-grill-docs | CPO (小乔) | INTELLIGENCE, DESIGNING |
| tri-to-spec | CPO / CTO (小乔创建，小狄扩展技术章节) | DESIGNING |
| tri-to-tickets | CPO / CTO | DESIGNING (output) |
| tri-tdd | CTO (小狄) | CODING, QA |
| tri-implement | CTO (via TriDev 模块) | CODING |
| tri-code-review | CTO | VERIFY-INTEGRATION |
| tri-diagnosing-bugs | CTO (via TriTest 模块) | REDTEAM, QA |
| tri-teach | RAndDTrainer | 培训 |
| tri-fade011-score | CEOChiefOfStaff ＋ ChiefAdministrativeOfficer（S1 双席评分） | FADE ⑧ Score Skill |
| tri-fade011-close | FADE 裁决席（首 run=COS+CAO 双席） | FADE ⑨ Close Skill |
| tri-fade011-plan | FADE 实例主负责 agent（协同面 COS 协铸＋COO 协定） | FADE ④ Plan 冻结 |

> **注意：** TriDev / TriTest / TriDeployment 是模块不是角色。当前在岗角色仅 CEO / CEOChiefOfStaff / CPO / CTO，下游 CODING→DELIVERY 全部由 CTO 承担。

## 模块边界

- **TriSkill 管方法论**：skill 定义、路由、访谈框架、交接协议
- **TriTraining 管内容**：培训课程、案例、教程
- TriSkill 不持有业务逻辑，不直接操作 IPD case
