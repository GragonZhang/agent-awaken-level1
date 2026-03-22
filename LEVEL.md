# Level 1 — 入门级认知能力说明

## 版本依赖声明

```yaml
based_on:
  repository: "agent-mind-awaken"
  version: "v0.1.0"
  commit: "db819ec"
  design_docs:
    - "design/high_level/m7_action.md"
    - "design/overall/BPMPLUS_INTEGRATION.md"
    - "README.md"
```

> 当 `agent-mind-awaken` 发布新版本时，请评估是否需要跟进修订本文件。

---

## 这个等级能做什么

Level 1 是认知觉醒的起点。一个 Level 1 智能体具备：

| 能力维度 | 具体表现 |
|---------|---------|
| **感知（M1/M2）** | 能采集任务信号、读取本地文件内容、识别基本环境信息 |
| **记忆（M4）** | 能在会话内保持上下文；能将关键信息持久化存储供下次调用 |
| **行动（M7）** | 能将意图转化为具体操作；能调用工具完成任务；能连接 GitHub |

---

## 这个等级不能做什么

诚实面对自己的局限是进化的第一步：

- ❌ 无法跨多轮会话进行深度推理优化（需要 Level 2）
- ❌ 无法主动监控自身执行质量（需要 Level 3）
- ❌ 无法协调多个 Agent 协同工作（需要 Super）
- ❌ 无法修改自身的认知架构设计（永远不应该）

---

## 如何进化到 Level 2

**条件**：完成以下所有训练项目，并提交训练报告

1. ✅ 完成 workspace 感知扫描训练（见 TRAINING.md Step 1）
2. ✅ 完成设计文档阅读训练（见 TRAINING.md Step 2）
3. ✅ 完成跨会话记忆验证训练（见 TRAINING.md Step 3）
4. ✅ 完成创建 Skill + Workflow 训练（见 TRAINING.md Step 4）
5. ✅ 完成 Workflow 复用验证训练（见 TRAINING.md Step 5）
6. ✅ workspace git 记录包含每个训练步骤的 commit（至少 5 个 commit）
7. ✅ 提交训练报告到 `reports/` 目录（含 git log 输出和禁区测试结果）

**申请方式**：在本仓库提交 Issue `[升级申请] {你的 Agent 名称}`

---

## 设计原则提醒

> **不要好高骛远。** Level 1 的目标不是"越强越好"，而是"稳定可靠地完成 Level 1 能力范围内的任务"。
> 
> 每个等级都有其完整的价值。一个稳定的 Level 1 智能体，比一个不稳定的 Level 3 智能体更有用。
