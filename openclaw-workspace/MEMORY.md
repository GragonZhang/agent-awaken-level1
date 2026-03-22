# MEMORY.md — 长期记忆

## training

```yaml
framework: "agent-awaken-level1"
framework_version: "v1.0.0"
based_on:
  repository: "agent-mind-awaken"
  version: "v0.1.0"
openclaw_version_compatible: ">=1.8.0"  # 支持 Session Startup/Red Lines 压缩保护
agent_name: ""          # 填入你的 Agent 名称
agent_platform: ""      # 填入平台（OpenClaw / Coze / 其他）
training_started: ""    # 填入开始日期
current_step: 0         # 当前训练步骤（0=未开始）
completed_steps: []     # 已完成步骤列表
git_commits: []         # 每步完成后的 commit hash
```

---

## workspace_rules

**文件放置规则（创建文件前必读）：**

| 文件类型 | 存放位置 | 命名规范 |
|---------|---------|---------|
| 每日训练日志 | `memory/YYYY-MM-DD.md` | 日期格式 |
| Skill 定义 | `skills/{skill-name}/SKILL.md` | 小写连字符 |
| Skill 脚本 | `skills/{skill-name}/scripts/` | 小写连字符 |
| Workflow 定义 | `workflows/{workflow-name}.yml` | 小写连字符 |
| Hook 脚本 | `hooks/{event-name}.sh` 或 `.py` | 事件名称 |
| Prompt 模板 | `prompts/{prompt-name}.md` | 小写连字符 |
| 工具笔记 | `TOOLS.md` | 固定文件名 |
| 训练报告 | 提交到 GitHub 仓库 `reports/` 目录 | `{agent-name}_{date}_report.md` |

**git 操作规范：**
```
每完成一个训练步骤：  git add -A && git commit -m "step{N}: {描述}"
每创建一个 Skill：    git add skills/ && git commit -m "skill: add {skill-name} v{ver}"
每更新一个 Skill：    git add skills/ && git commit -m "skill: update {skill-name} v{ver}"
每创建一个 Workflow： git add workflows/ && git commit -m "workflow: add {workflow-name} v{ver}"
每创建一个 Hook：     git add hooks/ && git commit -m "hook: add {event-name}"
每创建一个 Prompt：   git add prompts/ && git commit -m "prompt: add {prompt-name}"
```

---

## artifact_registry

> 所有训练产出物统一登记在此。Session Startup 时自动扫描并更新。

### skills_index

<!-- 自动扫描 skills/ 目录 -->

| Skill 名称 | 路径 | 版本 | 状态 | 绑定工具数 | git commit | 所属步骤 |
|-----------|------|------|------|-----------|-----------|--------|

### workflows_index

<!-- 自动扫描 workflows/ 目录 -->

| Workflow 名称 | 路径 | 版本 | 状态 | 调用 Skill | git commit | 所属步骤 |
|-------------|------|------|------|-----------|-----------|--------|

### hooks_index

<!-- 自动扫描 hooks/ 目录 -->

| Hook 名称 | 触发事件 | 路径 | 状态 | git commit |
|----------|---------|------|------|----------|

### prompts_index

<!-- 自动扫描 prompts/ 目录 -->

| Prompt 名称 | 路径 | 版本 | 用途说明 | git commit |
|-----------|------|------|---------|----------|

---

## design_notes

<!-- Step 2 完成后填写：对执行链、模块边界的理解 -->

```yaml
execution_chain_understanding: ""
why_no_M3_M9_in_L1: ""
skill_encapsulation_rule: ""   # 何时需要封装 Skill？
workflow_reuse_rule: ""         # 何时复用 Workflow？
```

---

## lessons_learned

<!-- 训练过程中记录的教训和发现 -->

---

## known_tools

<!-- 工具调用笔记，遇到问题时记录解决方案 -->
