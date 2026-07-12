# TriSkill Business State Registry

## 商业定位

TriSkill 是 TriMetaverse 的**基础设施层**模块。它管理赛博公司所有 agent skill 的定义、吸收、演化和分发，不直接产生营收。

### 商业价值路径
- **降低 agent 开发成本**：可复用 skill 单元减少重复造轮子
- **提升 IPD 流程质量**：结构化访谈、交接协议减少信息损失
- **加速新员工上岗**：标准化 skill 体系降低学习曲线

## 模块边界

- **TriSkill**：skill 方法论、定义、路由、访谈框架、交接协议
- **TriTraining**：培训内容、课程、案例（消费 TriSkill 的 skill）
- **TriMC**：skill 运行时注入（消费 TriSkill 的 skill 定义）

## 当前阶段

- **状态**：吸收初始化中 → Wave 0 自有 skill 产出中
- **成熟度**：vendor 基线 ✅ | 吸收分析 ✅ | 自有 skill (Wave 0) ✅ | 自有 skill (Wave 1-3) ⏳
- **依赖**：上游 mattpocock/skills (MIT) 快照已就位

## 关键决策记录

### 2026-07-11 CEO 五项决策

1. **命名策略**：统一 tri- 前缀
2. **吸收范围**：全部 22 个 skill
3. **目录结构**：与原项目一致（skills/engineering/、skills/productivity/ 等）
4. **teach 归属**：TriSkill 管方法论，TriTraining 管内容
5. **vendor 更新策略**：快照 + 独立演进（与 TriMC/openclaw、TriDev/super-dev 一致）

### 2026-07-11 追问澄清

- **Q1: 跨 Runtime 适配**：TriSkill 是知识层（.md），不绑定 runtime。copilot-host 用原生 SKILL.md，TriMC 通过 Context Builder 注入
- **Q2: grill-me 阶段范围**：DISCOVERY 专用，非全流程。handoff 才覆盖全流程阶段间交接
