> **来源**：agent-mind-awaken `commit db819ec` · 本文件随主项目版本更新，版本对应关系见 [LEVEL.md](../LEVEL.md)

# M4 多模记忆体系 (Multimodal Memory System) 概要设计

## 1. 模块定位与职责 (Module Role & Responsibilities)

**M4 多模记忆体系** 是智能体的“知识仓库”。它不仅存储数据，更负责对数据进行**索引 (Indexing)**、**关联 (Association)** 和 **检索 (Retrieval)**。M4 实现了从瞬时感知到长期知识的转化，支持 M5 推理系统进行基于经验的决策。

**核心职责**：
1.  **分级存储 (Hierarchical Storage)**：
    *   **感觉记忆 (Sensory Memory)**：极短期的原始信号缓冲（< 1s，由 M1/M2 处理）。
    *   **工作记忆 (Working Memory)**：当前任务相关的活跃上下文（由 M3 维护，M4 负责快照持久化）。
    *   **情景记忆 (Episodic Memory)**：基于时间线的自传体记忆（"我昨天做了什么"）。
    *   **语义记忆 (Semantic Memory)**：脱离上下文的事实与知识（"Python 是一种编程语言"）。
    *   **程序记忆 (Procedural Memory)**：固化的技能与 SOP（"如何写一个 Flask 接口"）。
2.  **智能索引 (Smart Indexing)**：
    *   **语义索引**: 向量相似度检索。
    *   **关联索引**: 知识图谱实体链接。
    *   **元数据索引**: 时间、地点、来源等多维过滤。
3.  **按需加载 (On-Demand Loading)**：根据 M3/M5 的请求，动态从冷存储 (S3) 加载数据到热存储 (Redis/Memory)。

## 2. 架构设计 (Architecture Design)

```text
┌─────────────────────────────────────────────────────────────┐
│              M4 多模记忆体系 (Memory System)                │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│  记忆控制器 (Memory Controller)                             │
│  - 负责路由读写请求，管理索引策略                           │
└──────────────┬───────────────────────────────┬──────────────┘
               │                               │
       ┌───────▼───────┐               ┌───────▼───────┐
       │ 写入流水线    │               │ 检索流水线    │
       │ (Write Pipe)  │               │ (Read Pipe)   │
       └───────┬───────┘               └───────┬───────┘
               │                               │
┌──────────────▼───────────────────────────────▼──────────────┐
│  记忆存储层 (Storage Layer)                                 │
│                                                             │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐        │
│  │ Episodic    │   │ Semantic    │   │ Procedural  │        │
│  │ (MongoDB)   │   │ (VectorDB)  │   │ (GraphDB)   │        │
│  └─────────────┘   └─────────────┘   └─────────────┘        │
│                                                             │
│  ┌─────────────┐   ┌─────────────┐                          │
│  │ Raw Data    │   │ Archive     │                          │
│  │ (S3)        │   │ (DataLake)  │                          │
│  └─────────────┘   └─────────────┘                          │
└─────────────────────────────────────────────────────────────┘
```

### 2.1 核心组件
1.  **MemoryController**：统一入口，根据请求类型分发到不同的存储引擎。
2.  **EpisodicStore (MongoDB)**: 存储结构化事件日志，关键字段（如 `event_type`, `related_entity`）必须对齐 **Ontology** 定义的概念。
3.  **SemanticStore (VectorDB)**: 存储知识片段的 Embedding，用于语义召回。
4.  **KnowledgeGraph (GraphDB)**:
    *   **Ontology Layer**: 存储领域本体定义（如 `ResearchReport` 类）。
    *   **Instance Layer**: 存储具体实例及其关系（如 `Report_20231027` -[HAS_TOPIC]-> `AI_Agent`）。
5.  **ProceduralStore (BPMN Engine / GraphDB)**: 使用标准流程描述语言 (BPMN/SOP) 存储技能。

## 3. 关键数据流 (Key Data Flow)

### 3.1 记忆写入流 (Write Flow)
1.  **输入**：M3 传入 `WorkingMemorySnapshot`（例如：“昨天写了一篇关于 AI Agent 的研究报告”）。
2.  **本体抽象 (Ontology Abstraction)**:
    *   识别核心概念：`ResearchReport` (Entity), `Write` (Action), `Yesterday` (Time)。
    *   映射到本体库：确认 `ResearchReport` 是已定义的业务实体。
3.  **分流存储**:
    *   **情景记忆**: 存入 MongoDB，记录 `Action: Write`, `Object: Report_UUID`。
    *   **图谱关联**: 在 GraphDB 中创建节点 `(:ResearchReport {id: Report_UUID})`，并建立边 `(:User)-[:WROTE]->(:ResearchReport)`。
    *   **语义索引**: 对报告内容向量化，存入 VectorDB，并关联 `Report_UUID`。

### 3.2 记忆检索流 (Read Flow)
1.  **输入**：M5 请求 “找出我最近写的关于 Agent 的报告”。
2.  **语义召回**: VectorDB 检索 “Agent 报告” 相关的向量。
3.  **图谱扩展**: GraphDB 查询 `MATCH (u:User)-[:WROTE]->(r:ResearchReport)` 且时间在最近一周。
4.  **结果融合**: 合并向量与图谱结果，返回完整的记忆对象。

### 3.3 程序记忆执行流 (Procedural Flow)
1.  **定义**: 使用 BPMN 2.0 标准定义 “撰写研究报告” 的 SOP (Standard Operating Procedure)。
2.  **存储**: 将 BPMN XML 解析为图结构存入 ProceduralStore。
3.  **执行**: M5/M6 决策时，加载该流程图，推导下一步行动（如 “搜集资料” -> “大纲撰写”）。

## 4. 接口定义 (Interface Definition)

### 4.1 外部接口
*   `remember(content: Any, memory_type: Enum, metadata: Dict)`
*   `recall(query: str, filters: Dict, limit: int) -> List[MemoryItem]`
*   `forget(memory_id: str)`

## 5. 依赖关系
*   **上游模块**：M3 (提供工作记忆快照), M9 (提供经过学习提炼的知识)。
*   **下游模块**：M5 (消费检索结果), M6 (决策依据)。
