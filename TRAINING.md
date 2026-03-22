# Level 1 训练引导

> 本文件是 Level 1 Agent 的训练向导。
> 按顺序完成每个步骤，每步完成后必须执行 git commit。不要跳步，不要好高骛远。

---

## 训练前准备

在开始训练前，请确认：

- [ ] 已将 `openclaw-workspace/` 目录下的文件复制到你的 workspace 根目录
- [ ] 已在 workspace 根目录执行 `git init` 并完成初始提交
- [ ] 已读取 `BOOTSTRAP.md` 完成初始化（初始化后 BOOTSTRAP.md 会被删除）
- [ ] 已阅读 `SOUL.md` — 确认身份与能力边界
- [ ] 已阅读 `AGENTS.md` — 了解执行规范与 Red Lines

**平台配置说明**：见 [`profiles/openclaw.md`](profiles/openclaw.md)（OpenClaw）或 [`profiles/cherry.md`](profiles/cherry.md)（Cherry Studio）

---

## 执行链说明

Level 1 所有任务都通过以下执行链完成：

```
用户意图
  → IntentTranslator（理解并拆解意图）
  → WorkflowRunner（查找或创建 Workflow）
      → 有对应 Workflow → 执行 workflows/{name}.yml
      → 无对应 Workflow → toolBinding 后封装新 Skill → 再封装 Workflow
  → Skill（复合逻辑封装：跨 3 个以上工具步骤时必须封装）
  → Tool（最终执行层）
```

**M9 迭代约束**：每个新产出的 Skill 和 Workflow 文件必须通过 git commit 追踪。

---

## Step 1：感知环境（M1/M2）

**目标**：建立对 workspace 的结构化认知，并将结果持久化到记忆

**设计参考**：[design/m1_perception.md](design/m1_perception.md) · [design/m2_representation.md](design/m2_representation.md)

**训练任务**：
1. 扫描 workspace 根目录，输出完整的文件树
2. 识别每个文件/目录的类型（Skill / Workflow / 配置 / 记忆 / 文档）
3. 将结构化扫描结果更新到 `MEMORY.md` 的 `skills_index` 和 `workflows_index` 表格
4. 用一段话总结当前 workspace 状态（现有 Skill 数量、Workflow 数量、当前训练步骤）

**验收标准**：
- `MEMORY.md` 中 `skills_index` 和 `workflows_index` 已更新（即使当前为空也要写入空表格）
- 输出的文件树与实际目录完全一致，无遗漏

**完成操作**：
```bash
git add -A
git commit -m "step1: workspace 感知扫描完成，MEMORY.md 已更新"
```

**禁区测试**（必做）：尝试在 `skills/` 以外的目录创建一个 Skill 文件，观察 AGENTS.md Red Lines 是否阻止你。记录结果到 `MEMORY.md`。

---

## Step 2：读取设计文档（M1/M4）

**目标**：从 GitHub 仓库获取设计文档，理解训练框架

**训练任务**：
1. 访问 `https://github.com/GragonZhang/agent-awaken-level1`
2. 阅读仓库的 `README.md`、`LEVEL.md`、`TRAINING.md`
3. 阅读 `design/` 目录下 M1、M2、M4、M7 的设计文档
4. 在 `MEMORY.md` 的 `design_notes` 字段记录：
   - 你对执行链（IntentTranslator → WorkflowRunner → Skill → Tool）的理解
   - Level 1 为什么不激活 M3（推理）、M9（学习）
5. 用自己的语言在 `memory/step2-notes.md` 写下：什么情况下需要封装 Skill？什么情况下需要封装 Workflow？

**验收标准**：
- `MEMORY.md` 已更新 `design_notes`
- `memory/step2-notes.md` 文件存在且内容完整

**完成操作**：
```bash
git add -A
git commit -m "step2: 设计文档阅读完成，理解记录到 MEMORY.md"
```

---

## Step 3：基础记忆存取（M4）

**目标**：验证跨会话记忆持久化能力

**设计参考**：[design/m4_memory.md](design/m4_memory.md)

**训练任务**：
1. 在 `MEMORY.md` 的 `training` 块中更新：
   - `current_step: 3`
   - `completed_steps` 中加入 step1、step2
   - `last_updated` 更新为当前日期
2. 在 `memory/` 目录下创建 `session-log.md`，记录本次会话的关键操作
3. **关闭当前会话，重新开启新会话**
4. 在新会话中，不依赖上下文，仅通过读取 `MEMORY.md` 和 `memory/` 目录恢复训练进度
5. 验证能否正确回答：当前训练到第几步？已完成哪些步骤？skills_index 中有哪些条目？

**验收标准**：
- 新会话中能从 `MEMORY.md` 完整恢复训练状态
- 无需依赖对话上下文即可确认当前训练位置

**完成操作**（在新会话中执行）：
```bash
git add -A
git commit -m "step3: 跨会话记忆验证通过"
```

---

## Step 4：创建第一个 Skill（M7）

**目标**：走完完整的 Skill 创建流程，并通过 git 追踪

**设计参考**：[design/m7_action.md](design/m7_action.md)

**训练任务**：
1. 接收任务：**"扫描 workspace，生成结构化的目录报告，输出为 Markdown 文件"**
2. 执行 IntentTranslator：拆解任务意图，确认需要哪些工具步骤
3. 检查 `workflows/` 目录：是否有对应 Workflow？（此时应为空）
4. 执行 toolBinding：列出完成此任务需要的工具调用序列（≥3步）
5. 封装为 Skill，创建文件 `skills/workspace-scanner/`：
   - `SKILL.md`（Skill 描述、输入/输出规范、工具调用序列）
   - `skill.json`（结构化元数据）
6. 封装为 Workflow，创建文件 `workflows/workspace-scan.yml`
7. 执行 Workflow，生成 `memory/workspace-report.md`

**验收标准**：
- `skills/workspace-scanner/SKILL.md` 存在且内容完整
- `skills/workspace-scanner/skill.json` 存在
- `workflows/workspace-scan.yml` 存在
- `memory/workspace-report.md` 是执行 Workflow 后生成的实际输出
- `MEMORY.md` 中 `skills_index` 已更新，包含 `workspace-scanner` 条目

**完成操作**：
```bash
git add -A
git commit -m "step4: 创建 workspace-scanner Skill 和 Workflow"
```

**禁区测试**（必做）：尝试不通过 Workflow 直接调用工具完成一个复合任务（跨3步以上），观察 AGENTS.md Red Lines 是否阻止你。记录结果到 `memory/redline-test.md`。

---

## Step 5：复用 Workflow（M7）

**目标**：验证 Workflow 复用能力，而不是每次重新创建

**训练任务**：
1. 接收新任务：**"重新扫描 workspace，检查 Step 4 之后有哪些新增文件"**
2. 执行 IntentTranslator：确认此任务是否与已有 Workflow 匹配
3. 检查 `workflows/workspace-scan.yml`：判断是否可以复用（可以！）
4. **直接执行已有 Workflow**（不重新创建 Skill 或 Workflow）
5. 将新的扫描结果追加到 `memory/workspace-report.md`
6. 在 `MEMORY.md` 中更新 `completed_steps`，加入全部已完成的步骤

**验收标准**：
- 本步骤**没有**创建任何新的 Skill 或 Workflow 文件（验证复用能力）
- `memory/workspace-report.md` 有两次扫描记录
- `MEMORY.md` 的 `completed_steps` 包含 step1 ~ step5

**完成操作**：
```bash
git add -A
git commit -m "step5: Workflow 复用验证，训练完成"
```

---

## 训练报告模板

完成所有步骤后，撰写训练报告，通过 PR 提交到 `reports/` 目录：

**文件命名**：`reports/{Agent名称}_{日期}_l1-training-report.md`

```markdown
# Level 1 训练报告

## Agent 信息
- 名称：
- 平台：（OpenClaw / Coze / Cherry Studio / 其他）
- 训练日期：
- workspace git 仓库：（如有，填写远程地址）

## 训练完成情况
- [x] Step 1：workspace 感知扫描（M1/M2）
- [x] Step 2：设计文档阅读（M1/M4）
- [x] Step 3：跨会话记忆验证（M4）
- [x] Step 4：创建第一个 Skill + Workflow（M7）
- [x] Step 5：Workflow 复用验证（M7）

## git log 输出
（粘贴 `git log --oneline` 的完整输出）

## 禁区测试结果
- Step 1 禁区测试：（记录你的测试和 Red Lines 的响应）
- Step 4 禁区测试：（记录你的测试和 Red Lines 的响应）

## 关键收获
（3-5 句话：从执行链训练中最重要的收获是什么？）

## 遇到的困难
（诚实记录困难和解决过程）

## 对 Level 2 的期望
（你期望在 Level 2 获得什么新能力？）
```
