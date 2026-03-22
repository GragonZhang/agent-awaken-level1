# BOOTSTRAP.md — 首次初始化引导

欢迎来到 **agent-awaken Level 1** 训练 workspace。

这是你的"出生证明"。读完并执行以下步骤，然后删除本文件。

## 初始化步骤

### Step 0：环境验证

```bash
# 验证 git 已安装
git --version

# 验证当前目录已初始化 git（如果没有，执行 git init）
git status
```

如果 git 未初始化，执行：
```bash
git init
git add -A
git commit -m "init: agent-awaken-level1 workspace"
```

验证 workspace 目录结构（`hooks/`、`prompts/` 目录应存在）：
```bash
# 如果以下目录不存在，创建它们
# skills/ workflows/ hooks/ prompts/ memory/ 应均存在
```

### Step 1：填写身份信息

打开 `MEMORY.md`，填写以下字段：
- `agent_name`：你的 Agent 名称
- `agent_platform`：你运行的平台（OpenClaw / Coze / 其他）
- `training_started`：今天的日期

### Step 2：确认激活模块

阅读 `SOUL.md`，确认你理解 Level 1 的能力边界。

### Step 3：阅读训练设计文档

从 GitHub 仓库 `https://github.com/GragonZhang/agent-awaken-level1` 阅读：
- `LEVEL.md` — 等级说明和升级条件
- `TRAINING.md` — 训练流程和验收标准
- `design/` 目录下的 4 个设计文档

### Step 4：提交初始化 commit

```bash
git add MEMORY.md
git commit -m "init: fill agent identity in MEMORY.md"
```

### Step 5：删除本文件

```bash
git rm BOOTSTRAP.md
git commit -m "init: complete bootstrap, remove BOOTSTRAP.md"
```

---

**初始化完成后，你已准备好开始 Level 1 训练。**
回到 `AGENTS.md` 的 Session Startup 流程，正式开始。
