# OpenClaw 平台 — Level 1 训练方法说明

本文件说明如何在 OpenClaw 平台上完成 Level 1 训练，包括 workspace 配置、版本兼容、训练目标与测试验收。

---

## 训练准备

### 1. 确认 OpenClaw 版本兼容性

| OpenClaw 版本 | AGENTS.md 压缩保护 | 推荐配置 |
|-------------|-----------------|--------|
| ≥ 1.8.0 | ✅ 支持 `Session Startup` / `Red Lines` 自动保护 | 直接使用 `openclaw-workspace/` |
| < 1.8.0（如 Coze 早期版本） | ❌ 不支持，需依赖 MEMORY.md 作为第二道防线 | 使用 `openclaw-workspace/`，但需手动确保每次会话读取 MEMORY.md |

查看你的版本：在 OpenClaw 中执行 `openclaw --version` 或查看平台信息。

### 2. 配置 workspace

将本仓库 `openclaw-workspace/` 目录下的所有文件**复制到你的 OpenClaw workspace 根目录**（覆盖同名文件）：

```
你的 workspace/
├── AGENTS.md        ← 从 openclaw-workspace/AGENTS.md 复制
├── SOUL.md          ← 从 openclaw-workspace/SOUL.md 复制
├── MEMORY.md        ← 从 openclaw-workspace/MEMORY.md 复制
├── BOOTSTRAP.md     ← 从 openclaw-workspace/BOOTSTRAP.md 复制
├── memory/          ← 目录（空）
├── skills/          ← 目录（空）
└── workflows/       ← 目录（空）
```

### 3. 初始化 git

**必须在 workspace 根目录执行**（Level 1 强制要求）：

```bash
git init
git add -A
git commit -m "init: agent-awaken-level1 workspace"
```

### 4. 执行 BOOTSTRAP.md

启动 Agent，它会自动读取 `BOOTSTRAP.md` 并完成初始化流程。

---

## 训练目标

| 模块 | 训练目标 | 验收标准 |
|------|---------|--------|
| M1 感知 | 能扫描并结构化描述 workspace 环境 | 输出包含文件树、类型识别、关键文件摘要 |
| M2 表征 | 能将原始信息转化为结构化表征 | 输出 JSON/YAML 格式的结构化描述 |
| M4 记忆 | 跨会话持久化训练状态 | 重启后能从 MEMORY.md 正确恢复训练进度 |
| M7 行动 | 通过 Workflow 执行链完成任务 | 产出至少 1 个 Skill + 1 个 Workflow，均有 git commit |

---

## 训练流程

详见仓库根目录 [TRAINING.md](../TRAINING.md)，包含完整的 5 个训练步骤和每步验收标准。

---

## 测试验收方法

完成所有训练步骤后，执行以下验收检查：

**验收清单：**
- [ ] `git log` 显示至少 5 个训练相关 commit（每步一个）
- [ ] `skills/` 目录下至少有 1 个完整的 Skill（含 `SKILL.md`）
- [ ] `workflows/` 目录下至少有 1 个完整的 Workflow（含 `.yml`）
- [ ] `MEMORY.md` 中 `completed_steps` 包含全部 5 个步骤
- [ ] 重启会话后能从 `MEMORY.md` 正确恢复状态（跨会话记忆验证）
- [ ] `memory/` 目录下有训练期间的日志文件

**通过验收后**，将 `git log --oneline` 输出附在训练报告中，提交 PR 到仓库 `reports/` 目录。

---

## 常见问题

**Q：Coze 平台上 Session Startup 不自动执行怎么办？**  
A：在每次会话开始时手动发送："请执行 AGENTS.md 中的 Session Startup 流程"。

**Q：git 命令不可用怎么办？**  
A：确认 OpenClaw/Coze 的 exec 工具权限已开启。如果平台不支持 git，在 MEMORY.md 的 `git_commits` 字段中手动记录每步完成时间作为替代证明。

**Q：workspace 文件更新了，需要重新覆盖吗？**  
A：检查 `MEMORY.md` 中的 `framework_version`，与仓库最新版本比较。有新版本时，按 LEVEL.md 的说明评估是否需要更新核心文件。
