# AI智能体客服应答平台

一个面向客服场景的 Agent 工程化作品，用来展示我在 LLM 应用开发中的完整落地能力：对话入口、Prompt 管理、Tool Calling、RAG、简单 Memory、可扩展 Agent Runtime、SSE 流式交互，以及基础可观测性。

这个项目不是“只会聊天”的 Demo，而是一个可以直接运行、可调试、可扩展的 Agent 原型。当前版本聚焦在客服主链路：用户提问后，系统会进行意图与情绪分析，检索 FAQ，按需调用订单/工单工具，并把推理轨迹、工具结果、记忆状态一起返回给前端。

## 项目截图

### 首页展示

![Agent 首页展示](docs/images/agent-homepage.png)

### 对话与调试链路

![Agent 对话与调试链路](docs/images/agent-chat-debug.png)

## 项目简介

- 场景定位：电商/客服场景下的智能问答与工单协同
- 项目目标：用最小可运行版本展示一个 Agent 应用从后端编排到前端交互的完整闭环
- 当前形态：FastAPI 后端 + 原生前端 + SSE 流式输出 + 本地知识库检索
- 适合展示的能力点：
  - LLM 接入与 Prompt 工程
  - Agent 编排与 Tool Calling
  - Memory 与多轮对话上下文处理
  - RAG 检索增强
  - 工程化调试、日志、Trace、Eval




## 技术架构

### 后端

- `FastAPI`：接口服务与 SSE 流式输出
- `OpenAI SDK`：兼容 OpenAI / DashScope 接口
- `ChromaDB`：向量知识库
- `scikit-learn`：TF-IDF fallback 检索

### 前端

- 原生 `HTML + CSS + JavaScript`
- `ReadableStream` 实现流式消息
- 多面板调试视图，适合展示 Agent 内部执行过程


## 核心功能
### 1. 对话入口

- `POST /agent/chat`：新的 Agent 对话入口，支持流式输出
- 前端支持：
  - 流式回复
  - 停止 / 重试
  - 调试信息展示

### 2. Prompt 模板管理

- `PromptManager`
- 自动扫描 `prompts/` 目录中的模板
- 当前已接管以下 Prompt：
  - `intent_sentiment.txt`
  - `knowledge_agent.txt`
  - `planner_agent.txt`
  - `executor_agent.txt`

### 3. Tool Calling

-  `ToolRegistry`，统一注册工具定义与执行函数
- 当前内置工具：
  - `query_order`：查询订单状态
  - `create_ticket`：创建客服工单
- 工具既支持规则式触发，也支持 LLM function calling

### 4. 简单 Memory

- session history
- 新增轻量级 memory snapshot：
  - 最近会话摘要 `summary`
  - 关键事实 `facts`
  - 例如最近订单号、最近工单号、用户诉求、情绪、紧急程度
- Memory 已接入执行链路，可在多轮对话中辅助补全订单号

### 5. RAG 检索增强
- 支持 FAQ Markdown 导入
- 默认检索链路：
  - 有 embedding 能力时：Chroma + 向量检索
  - 无 embedding 能力时：TF-IDF fallback

### 6. Trace、日志与错误处理
- 每轮对话生成 `trace_id`
- 将分析、检索、计划、执行、工具调用整合为结构化 trace
- 日志中按阶段记录：
  - `analysis`
  - `knowledge`
  - `plan`
  - `execute`
- 前端可查看：
  - Plan
  - ReAct 轨迹
  - 检索命中
  - 工具调用结果
  - 原始 JSON

