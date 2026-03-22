> **来源**：agent-mind-awaken `commit db819ec` · 本文件随主项目版本更新，版本对应关系见 [LEVEL.md](../LEVEL.md)

# M1 感知系统 (Perception System) 概要设计

## 1. 模块定位与职责 (Module Role & Responsibilities)

**M1 感知系统** 是智能体认知闭环的“感官门户” (Sensory Gateway)。它负责从外部环境（如 OpenClaw 平台、操作系统、网络流）中捕获原始信号，并将其转化为认知系统内部可理解的标准格式（Standardized RawSignal）。

**核心职责**：
1.  **多源接入 (Multi-source Ingestion)**：支持 HTTP、WebSocket、System Log、File Watcher 等多种协议接入。
2.  **协议适配 (Protocol Adaptation)**：屏蔽底层平台的差异（如 OpenClaw vs. AutoGPT），对外提供统一的信号接口。
3.  **信号归一化 (Signal Normalization)**：将异构数据（文本、图像、结构化对象）转化为统一的 `RawSignal` 数据结构。
4.  **流量分发 (Traffic Dispatching)**：
    *   **热路径 (Hot Path)**：推送到 Redis 供 M3 注意模块实时处理。
    *   **流路径 (Stream Path)**：推送到 Kafka 供 M9 学习模块离线分析。

## 2. 架构设计 (Architecture Design)

M1 采用 **适配器模式 (Adapter Pattern)** + **管道过滤器模式 (Pipeline Filter Pattern)**。

### 2.1 系统架构图 (System Architecture)

```text
┌─────────────────────────────────────────────────────────────┐
│               M1 感知系统 (Perception System)               │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌──────────────────────┐   ┌──────────────────────────────────┐
│  外部环境源          │   │  感知接入处理 (Processing)       │
│  (External World)    │   │                                  │
├──────────────────────┤   │  ┌──────────────┐  ┌───────────┐ │
│ 1. OpenClaw Platform │──►│  │ Adapters     │─►│ Normalizer│ │
│    (HTTP/WS)         │   │  └──────────────┘  └─────┬─────┘ │
├──────────────────────┤   │                          │       │
│ 2. Operating System  │──►│  ┌──────────────┐  ┌─────▼─────┐ │
│    (Syscall/Log)     │   │  │ Dispatcher   │◄─│ Buffer    │ │
├──────────────────────┤   │  └──────┬───────┘  └───────────┘ │
│ 3. IoT Sensors       │──►│         │                        │
│    (MQTT)            │   └─────────┼────────────────────────┘
└──────────────────────┘             │
                                     │ 分发 (Dispatch)
                                     ▼
                           ┌──────────────────────────────────┐
                           │  内部总线 (Internal Bus)         │
                           ├─────────────────┬────────────────┤
                           │  Redis (Hot)    │  Kafka (Stream)│
                           │  --> M3         │  --> M9        │
                           └─────────────────┴────────────────┘
```

### 2.2 核心组件详解
1.  **Source Adapters (源适配器)**：
    *   `OpenClawAdapter`：专门处理 OpenClaw 平台的 Task Request、User Feedback、Tool Execution Result。
    *   `SystemMonitorAdapter`：监控 CPU/Mem 使用率、磁盘 I/O。
    *   `GenericStreamAdapter`：通用的日志流接入。
2.  **Signal Normalizer (信号归一化器)**：
    *   负责添加时间戳 (Timestamp)、生成唯一 ID (UUID)、标记来源 (Source Type)。
    *   对大文本进行初步截断或摘要（可选）。
3.  **Signal Dispatcher (信号分发器)**：
    *   根据信号的优先级 (Priority) 和类型 (Type) 决定路由策略。

## 3. 关键数据流 (Key Data Flow)

### 3.1 实时交互流 (OpenClaw -> M3)
1.  **输入**：OpenClaw 通过 HTTP POST 发送用户指令 `{ "user_input": "分析日志", "session_id": "sess_001" }`。
2.  **适配**：`OpenClawAdapter` 接收请求，识别为 `USER_INSTRUCTION` 类型。
3.  **归一化**：转化为 `RawSignal` 对象：
    ```json
    {
      "id": "sig_12345",
      "timestamp": 1715000000,
      "source": "openclaw",
      "type": "text/instruction",
      "payload": "分析日志",
      "meta": { "session_id": "sess_001" }
    }
    ```
4.  **分发**：
    *   写入 Redis List `m1:input:queue`。
    *   发布 Redis Pub/Sub `m1:signal:new` 通知 M3。

### 3.2 异步日志流 (System -> M9)
1.  **输入**：操作系统产生一条 Error Log。
2.  **适配**：`SystemMonitorAdapter` 捕获日志行。
3.  **归一化**：转化为 `RawSignal` 对象，类型为 `system/log`。
4.  **分发**：写入 Kafka Topic `agent.raw.logs`。

## 4. 接口定义 (Interface Definition)

### 4.1 外部输入接口 (Input Interface)
*   `POST /api/v1/signal/ingest`: 通用信号接收端点。
*   `WS /ws/v1/signal/stream`: 实时信号流连接。

### 4.2 内部输出接口 (Output Interface)
*   `ISignalDispatcher.dispatch(signal: RawSignal)`: 内部组件调用分发逻辑。

## 5. 扩展性设计 (Extensibility)
*   **新平台接入**：只需实现 `ISignalSource` 接口并注册到 `AdapterFactory`，无需修改核心逻辑。
*   **新协议支持**：通过插件机制加载新的协议解析器（如 gRPC, GraphQL）。
