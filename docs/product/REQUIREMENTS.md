# TriSkill 产品需求

## FR (功能需求)

- **FR-01: Skill 路由** — tri-ask 提供统一入口，根据 IPD 阶段和当前角色推荐合适的 skill
- **FR-02: 7 槽位访谈** — tri-grill-me 结构化引导 CEO 从模糊想法到明确需求
- **FR-03: 阶段桥接** — tri-handoff 实现 IPD 角色间对话上下文无损传递
- **FR-04: 需求翻译** — tri-grill-docs 将总助下发的需求翻译为产品和技术的可行需求
- **FR-05: Spec 合成** — tri-to-spec 从产品 intake 合成统一 spec（含产品面 + 技术面，覆盖原 tri-to-prd 范围）
- **FR-06: 规格生成** — tri-to-spec 从 PRD 生成技术规格
- **FR-07: 票生成** — tri-to-tickets 从规格拆分开发票
- **FR-08: 测试驱动** — tri-tdd 辅助 TDD 开发流程
- **FR-09: 开发实现** — tri-implement 辅助代码实现
- **FR-10: 代码审查** — tri-code-review 自动代码审查
- **FR-11: Bug 诊断** — tri-diagnosing-bugs 辅助定位问题
- **FR-12: 培训** — tri-teach 生成培训内容

## NFR (非功能需求)

- **NFR-01: 跨 Runtime 兼容** — TriSkill 为纯知识层，需同时在 Copilot-host (SKILL.md 原生) 和 TriMC (Context Builder 注入) 工作
- **NFR-02: 上游可追溯** — 吸收链保持 vendor/ 快照与自有 skill 的清晰边界
- **NFR-03: 独立增减** — 新增/移除 skill 不影响其他模块

## 优先级

| 优先级 | 需求 | 状态 |
|--------|------|------|
| P0 | FR-01, FR-02, FR-03 (Wave 0) | ✅ |
| P1 | FR-04 ~ FR-08 (Wave 1) | ⏳ |
| P2 | FR-09 ~ FR-11 (Wave 2) | 📋 |
| P3 | FR-12 + 其余 (Wave 3) | 📋 |
