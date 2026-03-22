---
name: "skill-dev"
version: "1.0.0"
description: >
  L1 workspace 标准 Skill 开发流程。当需要创建新 Skill、开发 Skill、新建 Skill、
  author a skill、create a skill、write a skill 时触发。
  本 Skill 覆盖 OpenClaw 内置 skill-creator 的行为，强制执行需求→概要设计→
  详细设计→开发→测试→发布的完整开发周期，禁止跳过任何阶段直接生成 SKILL.md。
created_at: ""
updated_at: ""
status: "active"
bound_tools: []
parent_workflow: "skill-dev"
---

# skill-dev — L1 Skill 标准开发流程

## ⚠️ 关于 OpenClaw 内置 skill-creator

OpenClaw 内置了 `skill-creator` Skill，会在识别到"create a skill"等短语时直接触发，
**跳过需求分析和设计阶段直接生成 SKILL.md**。

**本 workspace 已覆盖该行为。** workspace 级 Skill 优先级高于内置 Skill（见 OpenClaw Skills 优先级规则）。
当用户要求创建 Skill 时，必须执行本 Skill 定义的标准开发流程。

**禁止**：
- 直接调用 skill-creator 跳过设计阶段
- 在没有 REQUIREMENTS.md、HLD.md、LLD.md 的情况下创建 SKILL.md
- 在没有通过测试的情况下将 version 升为 1.0.0

---

## 标准开发流程

所有 Skill 开发必须执行 `workflows/skill-dev.yml`，分为 6 个阶段：

```
阶段 1: 需求分析  → REQUIREMENTS.md + git commit
阶段 2: 概要设计  → HLD.md + 用户评审门 + git commit
阶段 3: 详细设计  → LLD.md（含测试用例设计）+ git commit
阶段 4: 开发实现  → SKILL.md (v0.1.0-draft) + Scripts + git commit
阶段 5: 测试验收  → 执行测试用例 + 测试记录 + 用户确认门
阶段 6: 发布      → version 升为 1.0.0 + 注册 artifact_registry + git commit
```

每个阶段完成后必须 git commit，不得合并阶段。

---

## 设计文档规范

每个 Skill 的 `references/` 目录下必须包含三个文档：

| 文档 | 阶段 | 作用 |
|------|------|------|
| `REQUIREMENTS.md` | 需求分析 | 问题陈述、使用场景、功能需求、边界条件 |
| `HLD.md` | 概要设计 | 执行链、组件决策、Skill 边界、依赖关系 |
| `LLD.md` | 详细设计 | 工具调用详设、Script 接口、错误处理矩阵、测试用例 + 测试记录 |

模板文件：`skills/skill-dev/references/DESIGN-TEMPLATE.md`

---

## SKILL.md Frontmatter 规范

L1 workspace 中的 SKILL.md **必须**使用扩展 frontmatter（超出 OpenClaw 最小要求）：

```yaml
---
name: "{skill-name}"
version: "0.1.0-draft"     # 初始版本；通过测试后升为 1.0.0
description: "..."          # OpenClaw 触发机制，必须完整描述触发条件
created_at: "{YYYY-MM-DD}"
updated_at: "{YYYY-MM-DD}"
status: "draft"             # draft → active；废弃时设为 deprecated
bound_tools: []             # 此 Skill 绑定的工具名称列表
parent_workflow: "skill-dev"
---
```

> **注意**：OpenClaw 的 skill-creator 生成的模板只包含 `name` 和 `description`。
> 如果使用了 skill-creator 的 init_skill.py 脚本，**必须手动补充上述扩展字段**，
> 否则视为违反 Red Lines（artifact_registry 无法正确登记）。

---

## 何时可以跳过阶段

L1 训练期间：**不允许跳过任何阶段**。

以下是 skill-creator 文档中提到的可跳过情况及 L1 对应处理：

| skill-creator 允许跳过 | L1 处理方式 |
|----------------------|------------|
| Step 1（需求已清晰时） | 仍需写 REQUIREMENTS.md，可简短 |
| Step 3（Skill 已存在时）| 进入迭代流程，仍需更新 LLD.md |
| Step 5（打包）| L1 不使用 .skill 打包，用 git commit 替代 |

---

## 参考文档

- 设计文档模板：`references/DESIGN-TEMPLATE.md`
- Workflow 定义：`../../workflows/skill-dev.yml`
- OpenClaw skill-creator 原始说明：`{openclaw}/skills/skill-creator/SKILL.md`（仅参考，不执行）
