> **来源**：agent-mind-awaken `commit db819ec` · 本文件随主项目版本更新，版本对应关系见 [LEVEL.md](../LEVEL.md)

# M7 行动系统 (Action System) 概要设计

## 1. 模块定位与职责 (Module Role & Responsibilities)

**M7 行动系统** 是智能体的执行适配层。它负责将 M6 产出的 ActionIntent 安全、稳定地落地为可执行操作，并将结果标准化回传给 M8。M7 的核心能力之一是**流程驱动执行**：优先查找并执行已固化的任务流程（WorkflowImpl），而非每次依赖 LLM 临时推断执行步骤。M7 不负责能力演化治理，重点是"当下执行"的正确性、可控性与可观测性。

**核心职责**：
1.  **流程路由 (Workflow Routing)**：收到 ActionIntent 后，优先在 WorkflowRegistry 中查找已注册的任务流程；命中则走流程驱动执行，未命中则走单步工具调用。
2.  **意图落地 (Grounding)**：将高层意图或流程步骤映射为具体的 Skill 调用或 API/Function 调用参数。
3.  **Skill 编排 (Skill Orchestration)**：在流程驱动模式下，按 WorkflowImpl 定义的步骤序列，依次调用对应的 Skill，并在关键节点执行 HITL 门控。
4.  **工具与技能管理 (Tool & Skill Management)**：维护 ToolRegistry（原子工具）和 SkillRegistry（封装能力单元），两者独立演化。
5.  **执行治理 (Execution Guard)**：执行参数校验、权限控制、速率限制和策略校验。
6.  **容错恢复 (Fault Tolerance)**：处理超时、网络抖动与临时错误，进行可控重试与熔断降级。
7.  **结果归一 (Result Normalization)**：统一 ActionResult 结构，便于 M8/M10 消费与评估。

## 2. 架构设计 (Architecture Design)

### 2.0 三层知识分离原则

M7 的流程执行建立在三层严格分离的知识结构之上，由 M4 程序记忆存储，M7 运行时加载：

```text
┌─────────────────────────────────────────────────────────────┐
│  第一层：ProcessDescription（流程描述层）                    │
│  · 记录原始业务要求：目的、规范、质量标准                    │
│  · 业务语言书写，不涉及技术实现                              │
│  · 变化频率低，修改需业务确认；用于执行审查与合规检查        │
├─────────────────────────────────────────────────────────────┤
│  第二层：WorkflowImpl（流程实现层，BPMN）                    │
│  · 描述分几步完成、每步调用哪个 Skill                        │
│  · 技术语言书写，可持续迭代优化                              │
│  · 由 M9 固化 + M10 版本管理；M7 运行时加载执行             │
├─────────────────────────────────────────────────────────────┤
│  第三层：Skill Implementation（Skill 实现层）                │
│  · 原子能力封装，对调用方隐藏内部工具细节                    │
│  · 工具替换只在此层发生，上层 Workflow 不感知                │
│  · 注册于 SkillRegistry，独立于 WorkflowImpl 演化           │
└─────────────────────────────────────────────────────────────┘
```

**步骤绑定策略**（分级约定，非强制）：`skillBinding`（推荐）——调用已封装的 Skill；`toolBinding`（允许）——直接调用原子工具，适用于初期或暂不具备 Skill 开发能力的 Agent；**复合逻辑**（跨多工具）必须封装为 Skill 后再调用。Skill 化由 M9 学习模块观察高频模式后自动提出建议。

### 2.1 执行架构总览

```text
┌──────────────────────────────────────────────────────────────┐
│                   M7 行动系统 (Action System)                │
└────────────────────────────┬─────────────────────────────────┘
                             │ ActionIntent (from M6)
                             ▼
                  ┌──────────────────────┐
                  │   WorkflowRouter     │  ← 查 WorkflowRegistry
                  └──────────┬───────────┘
              命中流程        │         未命中流程
         ┌───────────────────┤   ┌────────────────────┐
         ▼                   │   ▼                    │
┌─────────────────┐         │  ┌──────────────────┐  │
│  WorkflowRunner │         │  │  IntentTranslator│  │
│  (BPMN 步骤执行)│         │  └────────┬─────────┘  │
│  逐步调用 Skill │         │           │             │
└────────┬────────┘         │           ▼             │
         │                  │  ┌──────────────────┐  │
         ▼                  │  │  ToolRegistry    │  │
┌─────────────────┐         │  │  直接工具调用    │  │
│  SkillRegistry  │         │  └────────┬─────────┘  │
│  Skill 路由     │         │           │             │
└────────┬────────┘         └───────────┘             │
         │                              │             │
         ▼                              ▼             │
┌────────────────────────────────────────────────┐   │
│               PolicyGuard                      │   │
│  · 参数校验 · 权限控制 · 风险分级              │   │
│  · HIGH 风险 → HITL 门控（等待用户确认）       │   │
└────────────────────────┬───────────────────────┘   │
                         │                           │
                         ▼                           │
               ┌──────────────────────┐              │
               │   ActionRunner       │◄─────────────┘
               │   · Rate Limiter     │
               │   · Circuit Breaker  │
               │   · Retry Logic      │
               └──────────┬───────────┘
                          │
                          ▼
               ┌──────────────────────┐
               │  Result Normalizer   │
               │  + Telemetry Emitter │
               └──────────┬───────────┘
                          ▼
                 ActionResult (to M8)
```

### 2.2 核心组件

1.  **WorkflowRegistry（流程注册表）**：
    *   维护任务类型 → WorkflowImpl（BPMN）的映射关系。
    *   支持流程版本热更新（由 M10 推送）；旧版本保留可回滚。
    *   查询接口：`resolve(intent_type) -> WorkflowImpl | null`

2.  **WorkflowRunner（流程执行器）**：
    *   解析 BPMN 步骤序列，按顺序驱动 Skill 调用。
    *   在步骤间传递上下文（前一步输出作为下一步输入）。
    *   在 HITL 节点暂停，等待用户确认后继续。
    *   执行完毕汇总所有步骤结果，输出完整 ActionResult。

3.  **SkillRegistry（技能注册表）**：
    *   维护所有 Skill 的接口定义（输入/输出 Schema）。
    *   Skill 内部封装具体工具调用，对上层 Workflow 透明。
    *   支持 Skill 独立升级，不影响引用它的 WorkflowImpl。

4.  **ToolRegistry（工具注册表）**：
    *   维护所有可用原子工具的 Schema（JSON Schema）。
    *   仅供 Skill 实现层调用，不对 Workflow 直接暴露。
    *   支持动态加载/卸载工具插件。

5.  **IntentTranslator（意图翻译器）**：
    *   无预定义流程时，将 ActionIntent 直接转换为 ToolCallRequest。
    *   在信息不足时请求补全或返回可恢复错误。

6.  **PolicyGuard（策略闸门）**：
    *   校验操作是否触发禁止规则（如高危文件写入、越权网络访问）。
    *   对高风险动作执行 HITL 二次确认（由 M6/M11 策略决定风险阈值）。

7.  **Sandbox（沙箱）**：
    *   对于 Python 代码执行，使用 Docker 或 gVisor 容器。
    *   对于文件操作，限制在特定工作目录下。

## 3. 关键数据流 (Key Data Flow)

### 3.1 流程驱动执行（命中已注册流程）
1.  M6 传入 `ActionIntent(action="email.send", context={...})`
2.  `WorkflowRouter` 查 WorkflowRegistry → 命中 `EmailWorkflow v2.1`
3.  从 M4 加载 WorkflowImpl BPMN 步骤序列
4.  `WorkflowRunner` 逐步执行：
    *   Step 1: 调用 `CheckInboxSkill` → SkillRegistry → Skill 内部调用 IMAP.fetch()
    *   Step 2: 调用 `DraftEmailSkill` → Skill 内部调用 LLM.draft()
    *   Step 3: 调用 `ComplianceCheckSkill` → Skill 内部调用 PolicyEngine.validate()
    *   HITL 门控：展示预览，等待用户确认
    *   Step 4: 调用 `SendEmailSkill` → Skill 内部调用 SMTP.send()
5.  `ResultNormalizer` 汇总所有步骤结果 → ActionResult (to M8)

### 3.2 单步工具调用（未命中流程）
1.  M6 传入 `ActionIntent(action="web_search", payload={"query": "agent architecture"})`
2.  `WorkflowRouter` 查 WorkflowRegistry → 未命中，转单步模式
3.  `IntentTranslator` 生成标准 `ToolCallRequest`
4.  `PolicyGuard` 检查参数与策略约束
5.  `ActionRunner` 发起调用，超时则重试
6.  `ResultNormalizer` 统一封装 `ActionResult`

## 4. 接口定义 (Interface Definition)

### 4.1 输入接口
*   `execute(intent: ActionIntent) -> ActionResult`

#### ActionIntent 数据结构
```json
{
  "intent_id": "intent_001",
  "action": "web_search",
  "payload": {"query": "OpenClaw"},
  "priority": "NORMAL",
  "constraints": {
    "timeout_ms": 5000,
    "max_retry": 2
  }
}
```

### 4.2 输出数据结构
*   **ActionResult**:
    ```json
    {
      "id": "act_res_001",
      "status": "SUCCESS",
      "data": "Search results: ...",
      "error": null,
      "cost": 0.05,
      "duration_ms": 1200,
      "executor": "http_executor"
    }
    ```

## 5. 依赖关系
*   **上游模块**：M6（提供意图）、M11（执行策略约束 + HITL 门控策略）。
*   **下游模块**：OpenClaw（实际工具执行）、M8（接收反馈并归档）。
*   **关联模块**：
    *   M4（存储 ProcessDescription / WorkflowImpl / DMN 决策表）。
    *   M9（检测高频模式，提交流程固化申请）。
    *   M10（管理 WorkflowImpl 版本，向 WorkflowRegistry 推送更新）。
    *   M13（连续失败时上报元认知告警）。
