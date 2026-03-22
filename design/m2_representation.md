> **来源**：agent-mind-awaken `commit db819ec` · 本文件随主项目版本更新，版本对应关系见 [LEVEL.md](../LEVEL.md)

# M2 表征工程系统 (Representation System) 概要设计

## 1. 模块定位与职责 (Module Role & Responsibilities)

**M2 表征工程系统** 是智能体的“认知编码器”。它位于感知系统 (M1) 之后，注意力模块 (M3) 之前。其核心任务是将 M1 捕获的原始信号（文本、图像、日志）转化为机器可理解、可计算的高维向量表征 (Vector Representation) 和语义结构 (Semantic Structure)。

**核心职责**：
1.  **多模态编码 (Multimodal Encoding)**：利用预训练模型 (LLM, CLIP, ViT) 将非结构化数据转化为 Embedding 向量。
2.  **语义解析 (Semantic Parsing)**：从原始文本中提取关键实体 (Entity)、意图 (Intent) 和情感倾向 (Sentiment)。
3.  **特征对齐 (Feature Alignment)**：将不同模态（如“看到报错截图”和“读取到报错日志”）的特征映射到统一的语义空间。
4.  **上下文压缩 (Context Compression)**：对过长的输入进行摘要或关键信息提取，减轻后续模块的负载。

## 2. 架构设计 (Architecture Design)

```text
┌─────────────────────────────────────────────────────────────┐
│              M2 表征工程系统 (Representation)               │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌──────────────────────┐   ┌──────────────────────────────────┐
│  输入信号源          │   │  表征处理流水线 (Pipeline)       │
│  (Input Sources)     │   │                                  │
├──────────────────────┤   │  ┌──────────────┐  ┌───────────┐ │
│ 1. RawSignal (Text)  │──►│  │ Text Encoder │─►│ Semantic  │ │
│    (from M1)         │   │  └──────────────┘  │ Parser    │ │
├──────────────────────┤   │                    └─────┬─────┘ │
│ 2. RawSignal (Image) │──►│  ┌──────────────┐        │       │
│    (from M1)         │   │  │ Image Encoder│──────┐ │       │
├──────────────────────┤   │  └──────────────┘      ▼ ▼       │
│ 3. RawSignal (Log)   │──►│  ┌──────────────┐  ┌───────────┐ │
│    (from M1)         │   │  │ Log Parser   │─►│ Aligner   │ │
└──────────────────────┘   │  └──────────────┘  └─────┬─────┘ │
                           └──────────────────────────┼───────┘
                                                      │
                                     ┌────────────────▼────────────────┐
                                     │  输出：认知特征 (Cognitive Feature)│
                                     │  - Embedding Vector             │
                                     │  - Structured Semantics         │
                                     └─────────────────────────────────┘
```

### 2.1 核心组件
1.  **Encoders (编码器组)**：
    *   `TextEncoder`：基于 LLM (如 OpenAI Embedding API / BERT) 生成文本向量。
    *   `ImageEncoder`：基于 CLIP/ViT 生成图像特征向量。
2.  **Parsers (解析器组)**：
    *   `SemanticParser`：基于 LLM 进行意图识别 (Intent Recognition) 和 命名实体识别 (NER)。
    *   `LogParser`：利用正则表达式或 Grok 模式提取日志中的 Error Code, Timestamp, StackTrace。
3.  **Feature Aligner (特征对齐器)**：
    *   负责将多模态特征进行融合 (Fusion)，例如将截图特征与 OCR 文本特征合并。

## 3. 关键数据流 (Key Data Flow)

### 3.1 文本指令处理流
1.  **输入**：M1 传来 `RawSignal(type="text", payload="帮我看看 database.log 里的错误")`。
2.  **编码**：`TextEncoder` 生成向量 `v_text` (1536维)。
3.  **解析**：`SemanticParser` 提取：
    *   Intent: `ANALYZE_ERROR`
    *   Target: `database.log`
4.  **输出**：生成 `CognitiveFeature` 对象，传递给 M3。

### 3.2 图像/日志处理流
1.  **输入**：M1 传来一张错误截图。
2.  **编码**：`ImageEncoder` 生成向量 `v_img`。
3.  **对齐**：若同时存在相关的文本描述，`Aligner` 计算两者相似度，确认指代关系。
4.  **输出**：生成包含视觉特征和语义标签的 `CognitiveFeature`。

## 4. 接口定义 (Interface Definition)

### 4.1 输入接口
*   `process(signal: RawSignal) -> CognitiveFeature`

### 4.2 输出数据结构
*   **CognitiveFeature**:
    ```json
    {
      "id": "feat_123",
      "source_signal_id": "sig_001",
      "vector": [0.1, 0.2, ...],
      "semantics": {
        "intent": "QUERY",
        "entities": ["db_log"],
        "sentiment": "NEGATIVE"
      },
      "modality": "TEXT"
    }
    ```

## 5. 依赖关系
*   **依赖模型**：OpenAI API / Local LLM (Ollama) / HuggingFace Models。
*   **下游模块**：M3 注意模块 (消费 Feature)。
*   **上游模块**：M1 感知系统 (提供 RawSignal)。
