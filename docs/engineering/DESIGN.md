# TriSkill 工程设计

## 技术架构

```
Copilot-host 原生加载
  └── skills/*/SKILL.md          ← Copilot 自动加载
  └── YAML frontmatter metadata   ← 控制 model-invocation, skill-selection

未来：TriMC Context Builder
  └── 遍历 skills/ 目录
  └── 注入 Claude Code 上下文
  └── skill 定义不变，注入方式变化
```

## Skill 文件格式

每个 skill 为单文件 `SKILL.md`：

```yaml
---
name: tri-ask
description: 赛博公司 Agent Skill 总路由……
model-invocation: false       # 用户显式调用
skill-selection: true          # 允许模型推荐此 skill
---
# tri-ask Skill

## 触发条件
...

## 路由流程
...
```

## 分层依赖

- **grilling** (模型调用原语) ← tri-grill-me, tri-grill-docs 依赖
- **tri-ask** (总路由) ← 引用所有 skill 但无运行时依赖
- **tri-handoff** (会话桥接) ← 无依赖

## vendor 策略

- `reference/mattpocock-skills/` → 冻结基线（MIT）
- `TriSkill/vendor/mattpocock-skills/` → 快照 + 独立演进
- 不就改 vendor 文件，自有逻辑全部写入 `skills/` 下 tri- 前缀文件
