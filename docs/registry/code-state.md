# TriSkill Code State Registry

## 代码结构

```
TriSkill/
├── skills/                        ← 自有 skill 定义
│   ├── engineering/
│   │   ├── tri-ask/SKILL.md       ← 总路由（9.4KB）
│   │   ├── tri-grill-docs/SKILL.md  ← CPO Wave 1
│   │   ├── tri-to-spec/SKILL.md   ← CPO/CTO Wave 1
│   │   ├── tri-to-tickets/SKILL.md  ← CPO/CTO Wave 1
│   │   ├── tri-tdd/               ← CTO Wave 1
│   │   │   ├── SKILL.md
│   │   │   ├── tests.md
│   │   │   └── mocking.md
│   │   ├── tri-implement/SKILL.md ← CTO Wave 2
│   │   ├── tri-code-review/SKILL.md ← CTO Wave 2
│   │   ├── tri-diagnosing-bugs/SKILL.md ← CTO Wave 2
│   │   ├── tri-teach/SKILL.md     ← RAndDTrainer Wave 2
│   │   ├── tri-codebase-design/   ← CTO Wave 3A
│   │   │   ├── SKILL.md
│   │   │   ├── DEEPENING.md
│   │   │   └── DESIGN-IT-TWICE.md
│   │   ├── tri-domain-modeling/   ← CTO Wave 3A
│   │   │   ├── SKILL.md
│   │   │   ├── CONTEXT-FORMAT.md
│   │   │   └── ADR-FORMAT.md
│   │   ├── tri-prototype/         ← CTO Wave 3A
│   │   │   ├── SKILL.md
│   │   │   ├── LOGIC.md
│   │   │   └── UI.md
│   │   ├── tri-wayfinder/SKILL.md  ← CTO Wave 3B
│   │   ├── tri-triage/             ← CTO Wave 3C
│   │   │   ├── SKILL.md
│   │   │   ├── AGENT-BRIEF.md
│   │   │   └── OUT-OF-SCOPE.md
│   │   └── tri-improve-codebase-architecture/  ← CTO Wave 3C
│   │       ├── SKILL.md
│   │       └── HTML-REPORT.md
│   └── productivity/
│       ├── tri-handoff/SKILL.md   ← 会话桥接（2.4KB）
│       ├── tri-grill-me/SKILL.md  ← 7 槽位访谈（3.6KB）
│       ├── grilling/SKILL.md      ← 访谈原语（0.8KB，vendor）
│       ├── tri-research/SKILL.md  ← 全角色 Wave 3B
│       └── tri-writing-great-skills/  ← CTO Wave 3D
│           ├── SKILL.md
│           └── GLOSSARY.md
├── vendor/                        ← 上游快照
│   └── mattpocock-skills/         ← 39 个 SKILL.md
├── docs/
│   ├── registry/                  ← 三层 registry
│   ├── product/                   ← 产品文档
│   ├── engineering/               ← 工程设计
│   └── analysis/                  ← 吸收分析报告
├── README.md
└── AGENTS.md
```

## Git 健康

| 维度 | 状态 |
|------|------|
| 自有 skill 定义 | 18 个 SKILL.md + 16 个子文件，纯 Markdown，无代码 |
| vendor 依赖 | 快照 + 独立演进，不修改上游文件 |
| 测试 | 无需代码测试（纯知识层） |
| 格式 | YAML frontmatter + Markdown body |

## 里程碑

| 日期 | 里程碑 | 内容 |
|------|--------|------|
| 2026-07-10 | Wave 0 | tri-ask / tri-handoff / tri-grill-me / grilling |
| 2026-07-10 | Wave 1 | tri-grill-docs / tri-to-spec / tri-to-tickets / tri-tdd |
| 2026-07-10 | Wave 2 | tri-implement / tri-code-review / tri-diagnosing-bugs / tri-teach |
| 2026-07-11 | Wave 3A | tri-codebase-design / tri-domain-modeling / tri-prototype（各 3 文件，共 9 文件） |
| 2026-07-11 | Wave 3B | tri-research / tri-wayfinder（各 1 文件） |
| 2026-07-11 | Wave 3C | tri-triage（3 文件）/ tri-improve-codebase-architecture（2 文件） |
| 2026-07-11 | Wave 3D | tri-writing-great-skills（SKILL.md + GLOSSARY.md，2 文件）；tri-setup 延期 |

## 质量风险

| 风险 | 级别 | 说明 |
|------|------|------|
| 上游变更追踪 | LOW | vendor 快照后独立演进，上游 breaking change 需人工评估 |
| skill 间引用完整性 | LOW | tri-ask 路由引用了 Wave 3B+ 尚未产出的 skill，标记为 📋 |
| 跨 Runtime 适配 | MEDIUM | copilot-host 已验证；TriMC Claude Code 注入格式待 CTO Phase 2 设计 |
| Wave 3A 跨 skill 术语一致性 | LOW | tri-codebase-design 定义的 8 个核心术语已被 tri-domain-modeling 和 tri-prototype 引用，新增技能需保持一致 |
