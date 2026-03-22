# Skill 设计文档模板

> 本文件是所有 Skill 开发的设计文档模板。
> 在 `skills/{skill-name}/references/` 目录下按此模板创建三个文档：
> `REQUIREMENTS.md`、`HLD.md`、`LLD.md`

---

## 一、需求文档模板（REQUIREMENTS.md）

复制以下内容到 `skills/{skill-name}/references/REQUIREMENTS.md`，并填写：

```markdown
# {Skill 名称} — 需求文档

版本: 0.1
日期: {YYYY-MM-DD}
状态: draft | approved

---

## 1. 问题陈述

> 一句话描述这个 Skill 要解决的问题。

{填写}

---

## 2. 使用场景

| 编号 | 用户说什么 | 期望的 Skill 行为 |
|------|-----------|-----------------|
| UC-1 | {例：列出所有 .md 文件} | {例：扫描 workspace，输出文件树} |
| UC-2 | {填写} | {填写} |

---

## 3. 功能需求

| 编号 | 需求描述 | 优先级 |
|------|---------|--------|
| FR-1 | {填写} | Must / Should / Could |
| FR-2 | {填写} | |

---

## 4. 非功能需求

- **执行时间**：{预期完成时间，如 <5s}
- **输出格式**：{Markdown / JSON / 文件 / 其他}
- **依赖**：{需要哪些工具或环境}

---

## 5. 边界条件

> 哪些情况下 Skill 不应被触发，或应返回错误？

- {例：workspace 目录不存在时返回错误}
- {填写}

---

## 6. 审批记录

| 日期 | 状态 | 备注 |
|------|------|------|
| {YYYY-MM-DD} | draft | 初稿 |
```

---

## 二、概要设计模板（HLD.md）

复制以下内容到 `skills/{skill-name}/references/HLD.md`，并填写：

```markdown
# {Skill 名称} — 概要设计

版本: 0.1
日期: {YYYY-MM-DD}
依赖需求: REQUIREMENTS.md
状态: draft | approved

---

## 1. 执行链

> 说明 Skill 的工具调用顺序（IntentTranslator → 工具序列）。

```
输入
  → 工具1（{tool-name}）：{作用}
  → 工具2（{tool-name}）：{作用}
  → [条件] 工具3（{tool-name}）：{作用，仅在X情况执行}
  → 输出
```

---

## 2. 组件决策

| 组件 | 是否需要 | 判断依据 |
|------|---------|---------|
| Script (`scripts/`) | Yes / No | {例：rotate_pdf.py 会被重复写，需要固化} |
| Reference (`references/`) | Yes / No | {例：需要 schema 知识} |
| Asset (`assets/`) | Yes / No | {例：需要模板文件} |

---

## 3. Skill 边界

**Skill 内**（由本 Skill 处理）：
- {填写}

**Skill 外**（调用者负责或超出范围）：
- {填写}

---

## 4. 依赖关系

| 依赖对象 | 类型 | 说明 |
|---------|------|------|
| {skill-name} | 已有 Skill | {调用目的} |
| {tool-name} | 工具 | {使用方式} |

---

## 5. 评审门

- [ ] 执行链已确认
- [ ] Skill 边界已确认
- [ ] 依赖无遗漏
- [ ] 用户批准

评审人批准日期：{YYYY-MM-DD}
```

---

## 三、详细设计模板（LLD.md）

复制以下内容到 `skills/{skill-name}/references/LLD.md`，并填写：

```markdown
# {Skill 名称} — 详细设计

版本: 0.1
日期: {YYYY-MM-DD}
依赖设计: HLD.md
状态: draft | approved

---

## 1. SKILL.md Frontmatter 设计

```yaml
name: "{skill-name}"
version: "0.1.0-draft"
description: "{触发条件 + 功能描述，这是 OpenClaw 的触发机制，必须完整}"
created_at: "{YYYY-MM-DD}"
updated_at: "{YYYY-MM-DD}"
status: "draft"
bound_tools:
  - {tool-name-1}
  - {tool-name-2}
parent_workflow: "skill-dev"
```

---

## 2. 工具调用详细设计

### 步骤 1：{工具名}

```
输入参数:
  {param1}: {类型} — {说明}
  {param2}: {类型} — {说明}

预期输出:
  {描述输出格式}

错误处理:
  - 情况：{描述} → 行为：{如何处理}
```

### 步骤 2：{工具名}

{同上格式}

---

## 3. Script 接口设计（如需要）

文件路径：`scripts/{script-name}.py`

```
输入：{命令行参数或标准输入}
输出：{标准输出格式}
退出码：0=成功，1=失败，2=参数错误
```

---

## 4. 错误处理矩阵

| 错误情况 | 检测方式 | 处理行为 | 用户提示 |
|---------|---------|---------|---------|
| {例：目录不存在} | {检查路径} | {返回错误} | {提示用户} |

---

## 5. 测试用例设计

| 用例ID | 类型 | 输入 | 预期输出 | 通过标准 |
|--------|------|------|---------|---------|
| TC-01 | 正常路径 | {填写} | {填写} | {填写} |
| TC-02 | 正常路径 | {填写} | {填写} | {填写} |
| TC-03 | 异常路径 | {填写} | {填写} | {填写} |

---

## 6. 测试记录

<!-- 开发完成后，将实际测试结果填写到此处 -->

| 用例ID | 实际输出 | 结果 | 执行日期 | 备注 |
|--------|---------|------|---------|------|
| TC-01 | | Pass/Fail | | |
| TC-02 | | Pass/Fail | | |
| TC-03 | | Pass/Fail | | |

测试通过日期：{YYYY-MM-DD}
测试执行人：{Agent 名称}
```
