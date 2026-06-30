# 阶段5：LLM应用开发（8周）⭐ 核心阶段

> 从零代码平台到编程框架，从简单应用到企业级系统

## 📖 前置学习资料

### 必读文档
- [LangChain 官方文档](https://python.langchain.com/docs/get_started/introduction) - LangChain 入门
- [Dify 官方文档](https://docs.dify.ai/zh-hans) - 零代码 AI 应用搭建
- [Coze 使用指南](https://www.coze.cn/docs/guides/welcome) - 扣子 AI Bot 开发
- [LangGraph 文档](https://langchain-ai.github.io/langgraph/) - 构建有状态的 Agent
- [MCP 官方文档](https://modelcontextprotocol.io/) ⭐ - Model Context Protocol 标准

### 推荐视频
- [Dify 快速上手教程](https://www.bilibili.com/video/BV1CK4y1U7jQ/)
- [LangChain 实战教程](https://www.bilibili.com/video/BV1Gu411o7zS/)
- [从 0 到 1 搭建 RAG 系统](https://www.bilibili.com/video/BV1Eu411o7zQ/)
- [MCP 入门教程](https://www.youtube.com/watch?v=MCP_intro) - Model Context Protocol 介绍

---

## 📅 学习时间线
- **总时长**：8周（56天）
- **每日投入**：2小时
- **周末投入**：4-5小时
- **重要性**：⭐⭐⭐⭐⭐（最核心阶段）

## ✅ 量化目标
- [ ] 用 Dify 搭建 3 个零代码 AI 应用（聊天机器人/知识库/工作流）
- [ ] 用 Coze 开发 2 个实用 Bot（个人助理/行业专家）
- [ ] 用 LangChain 从零搭建 1 个企业级 RAG 系统（10 万+ 文档）
- [ ] 用 LangGraph 开发 3 个复杂 Agent（多步推理/工具调用/多 Agent 协作）
- [ ] 完成 1 次 LLM 微调（困惑度降低 >20%）

---

## 📚 学习路径：从易到难

### Week 1-2: 零代码平台实践（14天）⭐ 快速上手

#### Day 1-3: Dify 快速入门
- [ ] **Dify 基础**：
  - 安装与部署（Docker/云服务）
  - 界面导览：应用/数据集/提示词/模型
  - 连接 LLM（OpenAI/Azure/本地模型）
- [ ] **创建第一个应用**：
  - 聊天助手（Chat Bot）
  - 提示词模板设计
  - 对话历史管理
- **项目1**：搭建一个旅游规划助手

#### Day 4-7: Dify 知识库应用
- [ ] **知识库创建**：
  - 上传文档（PDF/Word/Markdown）
  - 文档切块策略
  - Embedding 模型选择
- [ ] **RAG 应用搭建**：
  - 检索模式配置
  - 引用溯源设置
  - 答案质量优化
- [ ] **工作流编排**：
  - 节点类型：LLM/知识检索/代码执行/条件分支
  - 变量传递
  - 错误处理
- **项目2**：公司文档问答系统（1000+ 文档）

#### Day 8-10: Coze 平台实践
- [ ] **Coze 基础**：
  - 创建 Bot
  - 人设（Persona）设计
  - 开场白与引导
- [ ] **插件使用**：
  - 内置插件：搜索/天气/翻译
  - 自定义插件（API 接口）
- [ ] **知识库集成**：
  - 上传知识文档
  - 检索配置
- **项目3**：健康咨询 Bot

#### Day 11-14: 零代码平台进阶
- [ ] **Dify 高级功能**：
  - 工作流模式 vs 对话模式
  - 多模态输入（图片/语音）
  - API 集成与发布
- [ ] **Coze 工作流**：
  - 触发器与定时任务
  - 多步骤工作流
  - 与飞书/钉钉集成
- [ ] **平台对比**：
  - Dify vs Coze vs FastGPT
  - 各自优缺点
  - 应用场景选择
- **项目4**：自动化客服系统（Coze + 飞书）

---

### Week 3-4: LangChain 框架入门（14天）⭐ 编程基础

#### Day 15-17: LangChain 核心概念
- [ ] **安装与配置**：
  ```python
  pip install langchain langchain-openai langchain-community
  ```
- [ ] **核心组件**：
  - LLMs vs Chat Models
  - Prompt Templates
  - Output Parsers
  - Chains（顺序链/路由链）
- [ ] **第一个 LangChain 应用**：
  - 调用 OpenAI API
  - 设计提示词模板
  - 解析结构化输出
- **实践**：实现一个智能翻译助手

#### Day 18-21: LangChain 文档处理
- [ ] **文档加载器**：
  - PyPDFLoader/UnstructuredLoader
  - WebBaseLoader（爬取网页）
  - CSVLoader/JSONLoader
- [ ] **文本分割器**：
  - RecursiveCharacterTextSplitter
  - TokenTextSplitter
  - MarkdownHeaderTextSplitter
- [ ] **Embedding 模型**：
  - OpenAI Embeddings
  - HuggingFace Embeddings
  - 本地 Embedding 模型（bge/m3e）
- **实践**：处理 1000 个 PDF 文件并向量化

#### Day 22-25: LangChain 向量数据库
- [ ] **向量数据库集成**：
  - Chroma（轻量级，适合开发）
  - Faiss（高性能）
  - Pinecone/Milvus（生产级）
- [ ] **检索器（Retriever）**：
  - 相似度检索
  - MMR（最大边际相关性）
  - 多查询检索
  - 上下文压缩检索
- [ ] **检索评估**：
  - Recall/Precision
  - MRR/NDCG
- **项目5**：构建向量搜索引擎

#### Day 26-28: LangChain RAG 系统与 MCP 协议
- [ ] **RAG 架构**：
  ```
  用户查询 → 检索相关文档 → 构建提示词 → LLM 生成答案
  ```
- [ ] **RAG 优化技巧**：
  - 重排序（Reranker）
  - 混合检索（BM25 + 向量检索）
  - 查询改写
  - 引用溯源
- [ ] **对话式 RAG**：
  - 对话历史管理
  - ConversationalRetrievalChain
  - 记忆模块（Memory）
- [ ] **MCP（Model Context Protocol）入门** ⭐：
  - MCP 是什么（标准化的上下文协议）
  - MCP 的架构：Client ↔ Protocol ↔ Server
  - MCP 的核心概念：Resources/Tools/Prompts
  - MCP vs 传统 API 的区别
- [ ] **使用 MCP 服务器**：
  - 安装 MCP SDK（Python/TypeScript）
  - 连接内置 MCP 服务器（文件系统/Git/数据库）
  - 在 LangChain 中集成 MCP 工具
- **项目6**：企业知识库问答系统（5 万文档）+ MCP 文件系统集成

---

### Week 5: LangGraph、MCP 与 Agent（7天）⭐ 进阶

#### Day 29-31: LangGraph 基础与 MCP 服务器开发
- [ ] **为什么需要 LangGraph**：
  - LangChain 的局限性（线性流程）
  - 图结构的优势（条件分支/循环/并行）
- [ ] **核心概念**：
  - State（状态）
  - Nodes（节点）
  - Edges（边）
  - Conditional Edges（条件边）
- [ ] **第一个 LangGraph 应用**：
  ```python
  from langgraph.graph import StateGraph
  
  workflow = StateGraph(AgentState)
  workflow.add_node("agent", call_model)
  workflow.add_node("action", take_action)
  workflow.add_conditional_edges("agent", should_continue)
  workflow.set_entry_point("agent")
  ```
- [ ] **开发自定义 MCP 服务器** ⭐：
  - MCP 服务器架构
  - 暴露 Resources（数据源）
  - 暴露 Tools（工具函数）
  - 暴露 Prompts（提示词模板）
  - 服务器配置与启动
- [ ] **MCP 服务器示例**：
  - 文件系统 MCP 服务器
  - 数据库查询 MCP 服务器
  - API 集成 MCP 服务器
- **实践**：实现一个简单的对话 Agent + 开发一个自定义 MCP 服务器（Notion/飞书/钉钉集成）

#### Day 32-35: LangGraph Agent 开发
- [ ] **工具调用 Agent**：
  - 工具定义与注册
  - Agent 决策逻辑
  - 工具执行与结果解析
- [ ] **ReAct Agent**：
  - Reasoning（推理）
  - Acting（行动）
  - Observation（观察）
  - 多轮推理循环
- [ ] **多 Agent 协作**：
  - 主管-工人架构
  - Agent 间通信
  - 任务分配与合并
- **项目7**：数据分析 Agent（自动生成图表）

---

### Week 6: 高级 Agent 与 Skill 开发（7天）⭐ 复杂应用

#### Day 36-38: 复杂工具链、Skill 与 MCP 集成
- [ ] **工具开发**：
  - 自定义工具（@tool 装饰器）
  - 工具参数验证
  - 错误处理
- [ ] **常用工具**：
  - 搜索工具（DuckDuckGo/Google/Bing）
  - 代码执行（Python REPL）
  - 数据库查询（SQL Agent）
  - API 调用工具
- [ ] **Skill 开发基础** ⭐：
  - Skill 是什么（可复用的 AI 能力单元）
  - Skill vs Tool vs Agent 的区别
  - Skill 的组成：提示词 + 工具 + 执行逻辑
- [ ] **开发第一个 Skill**：
  - 定义 Skill 接口
  - 编写 Skill 执行逻辑
  - 测试与调试
- [ ] **MCP 与 Skill 集成** ⭐：
  - 在 Skill 中使用 MCP 工具
  - MCP 工具的动态发现
  - Skill 通过 MCP 访问外部资源
  - 示例：Notion Skill（通过 MCP 读写 Notion）
- [ ] **工具链编排**：
  - 顺序调用
  - 并行调用
  - 条件调用
- **实践**：开发 10 个自定义工具 + 3 个 Skill（数据分析/文本处理/代码审查）+ 2 个 MCP 集成 Skill（文件系统/数据库）

#### Day 39-42: 记忆系统、规划与 Skill 库
- [ ] **记忆类型**：
  - 短期记忆（对话历史）
  - 长期记忆（向量数据库）
  - 实体记忆（知识图谱）
- [ ] **任务规划**：
  - Plan-and-Execute 架构
  - 任务分解
  - 子任务执行
  - 结果合并
- [ ] **Agent 评估**：
  - 任务完成率
  - 工具调用准确率
  - 响应时间
- [ ] **构建 Skill 库** ⭐：
  - Skill 的模块化设计
  - Skill 注册与发现机制
  - Skill 组合与编排
  - 常见 Skill 模式：
    - 数据处理 Skill（清洗/转换/聚合）
    - 内容生成 Skill（文章/报告/代码）
    - 交互 Skill（问答/对话/引导）
    - 集成 Skill（API 调用/数据库/文件系统）
- [ ] **Skill 最佳实践**：
  - 单一职责原则
  - 可配置性设计
  - 错误处理与日志
  - 文档与示例
- **项目8**：代码生成 Agent（需求 → 设计 → 编码 → 测试）+ Skill 库（包含 5 个可复用 Skill）

---

### Week 7: LLM 微调实战（7天）

#### Day 43-45: LoRA 微调
- [ ] **微调基础**：
  - 全量微调 vs 参数高效微调（PEFT）
  - LoRA 原理：低秩分解
  - QLoRA：4-bit 量化 + LoRA
- [ ] **LLaMA-Factory 使用**：
  - 安装与配置
  - 数据准备（Alpaca/ShareGPT 格式）
  - 一键微调
- [ ] **实践**：
  - 在情感分析任务上微调 LLaMA-2-7B
  - 困惑度评估
  - 推理速度测试
- **项目9**：客服对话模型微调（1 万条对话）

#### Day 46-49: 高级微调技术
- [ ] **指令微调**：
  - 指令数据集构建
  - Self-Instruct 数据增强
  - 多任务学习
- [ ] **对齐技术**：
  - RLHF 原理（PPO）
  - DPO（直接偏好优化）
  - 奖励模型训练
- [ ] **微调工具链**：
  - LLaMA-Factory
  - Axolotl
  - Unsloth（快速微调）
- **项目10**：垂直领域模型微调（法律/医疗/金融选一）

---

### Week 8: 综合项目与部署（7天）

#### Day 50-53: 企业级 RAG 系统
- [ ] **系统架构设计**：
  ```
  文档摄入 → 向量化 → 存储 → 检索 → 生成 → 评估
  ```
- [ ] **核心功能**：
  - 文档解析（PDF/Word/Excel）
  - 混合检索（BM25 + 向量检索）
  - Reranker 重排序
  - 多轮对话
  - 引用溯源
- [ ] **性能优化**：
  - 缓存策略
  - 批处理
  - 异步处理
- **项目11**：企业知识库系统（10 万文档）

#### Day 54-56: 验收作业
- [ ] 完成智能客服完整解决方案
- [ ] 撰写技术文档
- [ ] 部署上线

---

## 📁 文件结构

> [查看完整项目文件结构汇总 →](../file_structure.md) | [查看核心代码示例 →](../code_examples.md)

```
stage5/
├── README.md                           # 本文件
├── week1_2_no_code/                    # Week 1-2: 零代码平台
│   ├── dify_projects/
│   │   ├── project1_travel_bot/       # 旅游规划助手
│   │   ├── project2_doc_qa/           # 文档问答系统
│   │   └── workflow_examples/         # 工作流示例
│   ├── coze_projects/
│   │   ├── project3_health_bot/       # 健康咨询 Bot
│   │   ├── project4_customer_service/ # 自动化客服
│   │   └── plugins/                   # 自定义插件
│   └── platform_comparison.md         # 平台对比分析
├── week3_4_langchain/                  # Week 3-4: LangChain
│   ├── basics/
│   │   ├── llm_demo.py                # LLM 调用
│   │   ├── prompt_templates.py        # 提示词模板
│   │   ├── chains_demo.py             # 链组合
│   │   └── translation_assistant/     # 翻译助手
│   ├── document_processing/
│   │   ├── loaders_demo.py            # 文档加载器
│   │   ├── text_splitters.py          # 文本分割
│   │   ├── embeddings_demo.py         # Embedding 模型
│   │   └── process_1000_pdfs/         # PDF 处理项目
│   ├── vector_database/
│   │   ├── chroma_demo.py             # Chroma 使用
│   │   ├── faiss_demo.py              # Faiss 使用
│   │   ├── retriever_comparison.py    # 检索器对比
│   │   └── project5_vector_search/    # 向量搜索引擎
│   └── rag_system/
│       ├── simple_rag.py              # 简单 RAG
│       ├── hybrid_retrieval.py        # 混合检索
│       ├── conversational_rag.py      # 对话式 RAG
│       ├── mcp_integration/           # MCP 集成 ⭐
│       │   ├── mcp_client.py          # MCP 客户端
│       │   ├── filesystem_mcp.py      # 文件系统 MCP
│       │   └── database_mcp.py        # 数据库 MCP
│       └── project6_knowledge_base/   # 企业知识库
│           ├── data/
│           ├── ingest.py
│           ├── retrieve.py
│           ├── generate.py
│           └── app.py
├── week5_langgraph/                    # Week 5: LangGraph 与 MCP
│   ├── basics/
│   │   ├── state_graph_intro.py       # StateGraph 入门
│   │   ├── nodes_edges.py             # 节点与边
│   │   └── simple_agent.py            # 简单 Agent
│   ├── mcp_servers/                   # MCP 服务器开发 ⭐
│   │   ├── server_template.py         # 服务器模板
│   │   ├── filesystem_server.py       # 文件系统服务器
│   │   ├── database_server.py         # 数据库服务器
│   │   ├── notion_server.py           # Notion 集成
│   │   └── custom_server/             # 自定义服务器项目
│   ├── agents/
│   │   ├── tool_calling_agent.py      # 工具调用
│   │   ├── react_agent.py             # ReAct Agent
│   │   ├── multi_agent.py             # 多 Agent
│   │   └── project7_data_analyst/     # 数据分析 Agent
│   └── examples/
│       ├── customer_service_agent.py  # 客服 Agent
│       └── research_agent.py          # 研究 Agent
├── week6_advanced_agent/               # Week 6: 高级 Agent、Skill 与 MCP
│   ├── tools/
│   │   ├── custom_tools.py            # 自定义工具
│   │   ├── search_tools.py            # 搜索工具
│   │   ├── code_execution.py          # 代码执行
│   │   └── database_tools.py          # 数据库工具
│   ├── skills/                        # Skill 开发 ⭐
│   │   ├── base_skill.py              # Skill 基类
│   │   ├── data_processing_skill.py   # 数据处理 Skill
│   │   ├── content_generation_skill.py # 内容生成 Skill
│   │   ├── code_review_skill.py       # 代码审查 Skill
│   │   ├── mcp_skill.py               # MCP 集成 Skill ⭐
│   │   ├── skill_registry.py          # Skill 注册中心
│   │   └── skill_examples/            # Skill 示例
│   │       ├── data_analysis_skill.py
│   │       ├── report_generation_skill.py
│   │       ├── api_integration_skill.py
│   │       ├── notion_skill.py        # Notion Skill（MCP）
│   │       └── filesystem_skill.py    # 文件系统 Skill（MCP）
│   ├── memory/
│   │   ├── conversation_memory.py     # 对话记忆
│   │   ├── vector_memory.py           # 向量记忆
│   │   └── entity_memory.py           # 实体记忆
│   ├── planning/
│   │   ├── plan_and_execute.py        # 规划执行
│   │   └── task_decomposition.py      # 任务分解
│   └── project8_code_agent/           # 代码生成 Agent
│       ├── requirement_parser.py
│       ├── code_generator.py
│       ├── code_executor.py
│       ├── test_generator.py
│       └── skills/                    # 项目专用 Skill
│           ├── code_quality_skill.py
│           ├── test_generation_skill.py
│           └── refactor_skill.py
├── week7_finetuning/                   # Week 7: LLM 微调
│   ├── lora_basics/
│   │   ├── lora_demo.py               # LoRA 示例
│   │   ├── qlora_demo.py              # QLoRA 示例
│   │   └── peft_comparison.py         # PEFT 对比
│   ├── llama_factory/
│   │   ├── data_prepare.py            # 数据准备
│   │   ├── train_script.sh            # 训练脚本
│   │   └── project9_customer_service/ # 客服模型微调
│   └── advanced_finetuning/
│       ├── instruction_tuning.py      # 指令微调
│       ├── dpo_training.py            # DPO 训练
│       └── project10_vertical_domain/ # 垂直领域微调
├── week8_final_project/                # Week 8: 综合项目
│   ├── enterprise_rag/                # 企业级 RAG
│   │   ├── architecture.md
│   │   ├── document_ingestion/
│   │   ├── retrieval_engine/
│   │   ├── generation_service/
│   │   ├── api/
│   │   └── evaluation/
│   └── final_exam/                    # 验收作业
│       ├── problem_statement.md
│       ├── customer_service_system/
│       └── report.md
└── resources/
    ├── papers/                         # 参考论文
    ├── datasets/                       # 数据集
    └── models/                         # 模型权重
```

---

## 🎯 验收标准

### 1. 零代码平台应用（20分）

**Dify 应用（10分）**：
- [ ] 搭建知识库问答系统
- [ ] 支持 1000+ 文档
- [ ] 配置工作流（检索 → 重排序 → 生成）
- [ ] 答案准确率 >80%

**Coze Bot（10分）**：
- [ ] 开发实用 Bot（个人助理/行业专家）
- [ ] 集成至少 3 个插件
- [ ] 配置知识库
- [ ] 与飞书/钉钉集成

---

### 2. LangChain RAG 系统（30分）

**企业知识库问答系统**：
- [ ] **文档处理**：
  - 支持 PDF/Word/Markdown
  - 处理 5 万+ 文档
  - 智能切块（chunk size/overlap 优化）
- [ ] **检索系统**：
  - 混合检索（BM25 + 向量检索）
  - Reranker 重排序
  - Recall@10 >90%
- [ ] **生成系统**：
  - 多轮对话支持
  - 引用溯源
  - 答案准确率 >85%
- [ ] **性能要求**：
  - 检索延迟 <500ms
  - 生成延迟 <3s
  - 支持并发 100 QPS

**提交**：
- 完整代码（GitHub）
- 系统架构文档
- 测试报告（100 个测试问答对）

---

### 3. LangGraph Agent（30分）

**任务A：数据分析 Agent（10分）**
- [ ] 输入：自然语言查询 + 数据集
- [ ] 功能：数据清洗 → 分析 → 可视化
- [ ] 工具：Pandas/Matplotlib/Seaborn
- [ ] 自动生成分析报告

**任务B：代码生成 Agent（10分）**
- [ ] 输入：自然语言需求
- [ ] 流程：需求分析 → 设计 → 编码 → 测试 → 调试
- [ ] 工具：Code Interpreter/Python REPL
- [ ] 在 HumanEval 上 Pass@1 >60%

**任务C：多 Agent 协作 + Skill 库（15分）**
- [ ] 实现主管-工人架构
- [ ] 至少 3 个 Agent 协作
- [ ] 任务分配与合并
- [ ] **构建 Skill 库**（至少 5 个可复用 Skill）：
  - 数据处理 Skill（清洗/转换）
  - 内容生成 Skill（报告/文档）
  - 代码相关 Skill（审查/测试）
  - API 集成 Skill（外部服务调用）
  - 工作流编排 Skill（任务链）
- [ ] Skill 注册与发现机制
- [ ] Skill 组合示例（至少 2 个）
- [ ] 展示复杂任务完成过程

---

### 4. LLM 微调（20分）

**垂直领域模型微调**：
- [ ] 选择领域：法律/医疗/金融/客服
- [ ] 数据集：1 万+ 条高质量数据
- [ ] 方法：QLoRA 微调 LLaMA-2-7B
- [ ] 评估：
  - 困惑度降低 >20%
  - 领域问答准确率提升 >15%
  - 推理速度 <2s/query
- [ ] 模型可用（提供 Gradio/Streamlit demo）

---

### 5. 验收作业：智能客服完整解决方案（额外加分）

**系统架构**：
```
用户输入 → 意图识别 → 路由决策 → 处理（RAG/工具调用/闲聊） → 响应生成
```

**核心模块**：
1. **意图识别**（BERT 微调）- 15 类意图，准确率 >92%
2. **RAG 知识库** - FAQ/产品手册/历史工单，准确率 >88%
3. **工具调用** - 查订单/退款/转人工，成功率 >95%
4. **多轮对话** - 上下文记忆 + 槽位填充
5. **情感分析** - 识别情绪并安抚，准确率 >85%

**性能要求**：
- 平均响应时间 <3s
- 系统可用性 >99%
- 支持并发 500 QPS

**提交物**：
- 完整源码（GitHub 开源）
- 系统架构文档（20 页）
- API 文档（Swagger）
- 演示视频（10 分钟）
- 技术博客（5000 字）

---

## 📖 推荐学习资源

### 官方文档
- [LangChain Documentation](https://python.langchain.com/) ⭐ 必读
- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/) ⭐
- [MCP Documentation](https://modelcontextprotocol.io/) ⭐ Model Context Protocol
- [Dify Documentation](https://docs.dify.ai/zh-hans)
- [Coze Documentation](https://www.coze.cn/docs)
- [LLaMA-Factory GitHub](https://github.com/hiyouga/LLaMA-Factory)

### 开源项目
- [LangChain](https://github.com/langchain-ai/langchain) - AI 应用开发框架
- [LangGraph](https://github.com/langchain-ai/langgraph) - 构建有状态 Agent
- [MCP Servers](https://github.com/modelcontextprotocol/servers) ⭐ - 官方 MCP 服务器
- [MCP SDK](https://github.com/modelcontextprotocol/sdk) ⭐ - MCP 开发工具包
- [Dify](https://github.com/langgenius/dify) - 零代码 AI 应用平台
- [FastGPT](https://github.com/labring/FastGPT) - 知识库问答系统
- [Flowise](https://github.com/FlowiseAI/Flowise) - 可视化 LLM 应用搭建

### 论文（必读）
- **RAG**: "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks" (2020)
- **ReAct**: "ReAct: Synergizing Reasoning and Acting in Language Models" (2022)
- **LoRA**: "LoRA: Low-Rank Adaptation of Large Language Models" (2021)
- **Chain-of-Thought**: "Chain-of-Thought Prompting Elicits Reasoning in LLMs" (2022)

### 视频教程
- [LangChain 从入门到精通](https://www.bilibili.com/video/BV1Gu411o7zS/)
- [Dify 实战教程](https://www.bilibili.com/video/BV1CK4y1U7jQ/)
- [RAG 系统开发完整指南](https://www.bilibili.com/video/BV1Eu411o7zQ/)
- [LangGraph Agent 开发](https://www.bilibili.com/video/BV1xx4y1Z7jK/)

### 博客与文章
- [LangChain 中文教程](https://www.langchain.com.cn/)
- [RAG 技术详解](https://zhuanlan.zhihu.com/p/666619275)
- [Agent 开发最佳实践](https://zhuanlan.zhihu.com/p/678912345)

---

## 💡 学习建议

### 1. 学习路径：从易到难

**第一阶段（Week 1-2）：零代码平台快速上手**
- 目标：快速体验 AI 应用开发，建立信心
- 重点：Dify 和 Coze 的基本使用
- 产出：4 个可用的 AI 应用

**第二阶段（Week 3-4）：LangChain 编程基础**
- 目标：理解 AI 应用开发的核心概念
- 重点：文档处理/向量数据库/RAG 系统
- 产出：1 个企业级 RAG 系统

**第三阶段（Week 5-6）：LangGraph、MCP 与 Skill 开发**
- 目标：掌握复杂 Agent 开发和标准化协议
- 重点：状态管理/工具调用/MCP 服务器/Skill 库
- 产出：3 个复杂 Agent + 1 个 MCP 服务器 + 1 个 Skill 库

**第四阶段（Week 7-8）：微调与部署**
- 目标：完整的 AI 应用开发能力
- 重点：模型微调/系统优化/部署上线
- 产出：1 个完整的企业级系统

### 2. 零代码平台 vs 编程框架

**何时用零代码平台（Dify/Coze）**：
- ✅ 快速验证想法（MVP）
- ✅ 非技术人员使用
- ✅ 简单的知识库问答
- ✅ 工作流自动化

**何时用编程框架（LangChain/LangGraph）**：
- ✅ 复杂的业务逻辑
- ✅ 自定义检索策略
- ✅ 精细的控制流
- ✅ 与现有系统集成

**推荐路径**：
1. 用 Dify 快速搭建原型
2. 用 LangChain 实现核心功能
3. 用 LangGraph 处理复杂逻辑
4. 根据需求选择部署方案

### 3. RAG 系统开发技巧

**文档切块策略**：
```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,        # 根据模型上下文长度调整
    chunk_overlap=50,      # 10-20% 的重叠
    separators=["\n\n", "\n", "。", ".", " "]  # 按段落/句子切分
)
```

**检索优化**：
1. **混合检索**：BM25（关键词） + 向量检索（语义）
2. **Reranker**：用 Cross-Encoder 重排序
3. **查询改写**：用 LLM 改写用户查询
4. **元数据过滤**：按时间/类型/来源过滤

**评估指标**：
- **检索质量**：Recall@K, MRR, NDCG
- **生成质量**：人工评估 + 自动评估（ROUGE/BLEU）
- **端到端**：准确率/响应时间/用户满意度

### 4. LangGraph Agent 开发模式

**简单 Agent（单步工具调用）**：
```python
from langgraph.prebuilt import create_react_agent

agent = create_react_agent(
    model=llm,
    tools=[search_tool, calculator_tool]
)
```

**复杂 Agent（多步推理）**：
```python
from langgraph.graph import StateGraph

workflow = StateGraph(AgentState)
workflow.add_node("plan", plan_step)      # 规划
workflow.add_node("execute", execute_step)  # 执行
workflow.add_node("reflect", reflect_step)  # 反思
workflow.add_conditional_edges("reflect", should_continue)
```

**多 Agent 协作**：
```python
# 主管 Agent
supervisor = create_agent("supervisor", supervisor_prompt)

# 工人 Agents
researcher = create_agent("researcher", research_prompt)
coder = create_agent("coder", code_prompt)
tester = create_agent("tester", test_prompt)

# 编排
workflow.add_node("supervisor", supervisor_node)
workflow.add_node("researcher", researcher_node)
workflow.add_node("coder", coder_node)
workflow.add_conditional_edges("supervisor", route_to_worker)
```

### 5. MCP（Model Context Protocol）开发指南 ⭐

**什么是 MCP？**
- Anthropic 推出的标准化协议，用于连接 AI 应用和外部数据源/工具
- 类似于 LSP（Language Server Protocol），但专为 AI 设计
- 统一的接口，避免为每个服务写单独的集成代码

**MCP 架构**：
```
AI Application (Client)
        ↕
    MCP Protocol
        ↕
MCP Server (Resources + Tools + Prompts)
        ↕
External Service (File/Database/API)
```

**核心概念**：
1. **Resources**：数据源（文件/数据库/API）
2. **Tools**：可执行的函数（搜索/计算/调用API）
3. **Prompts**：提示词模板

**开发 MCP 服务器（Python）**：
```python
from mcp.server import Server, stdio_server
from mcp.types import Resource, Tool, TextContent

# 创建 MCP 服务器
app = Server("my-mcp-server")

# 1. 暴露 Resources
@app.list_resources()
async def list_resources() -> list[Resource]:
    return [
        Resource(
            uri="file:///documents/readme.md",
            name="README",
            mimeType="text/markdown"
        )
    ]

@app.read_resource()
async def read_resource(uri: str) -> str:
    # 读取资源内容
    with open(uri.replace("file://", ""), "r") as f:
        return f.read()

# 2. 暴露 Tools
@app.list_tools()
async def list_tools() -> list[Tool]:
    return [
        Tool(
            name="search_files",
            description="Search for files in the directory",
            inputSchema={
                "type": "object",
                "properties": {
                    "pattern": {"type": "string"}
                }
            }
        )
    ]

@app.call_tool()
async def call_tool(name: str, arguments: dict) -> list[TextContent]:
    if name == "search_files":
        pattern = arguments["pattern"]
        # 执行搜索逻辑
        results = search_files(pattern)
        return [TextContent(type="text", text=results)]

# 3. 暴露 Prompts
@app.list_prompts()
async def list_prompts():
    return [
        {
            "name": "code_review",
            "description": "Review code for quality",
            "arguments": [
                {"name": "language", "required": True}
            ]
        }
    ]

# 启动服务器
if __name__ == "__main__":
    stdio_server(app)
```

**在 LangChain 中使用 MCP**：
```python
from langchain_mcp import MCPToolkit

# 连接 MCP 服务器
mcp = MCPToolkit(server_path="./my_mcp_server.py")

# 获取 MCP 工具
tools = mcp.get_tools()

# 在 Agent 中使用
from langgraph.prebuilt import create_react_agent

agent = create_react_agent(
    model=llm,
    tools=tools  # MCP 提供的工具
)
```

**常见 MCP 服务器示例**：

1. **文件系统 MCP**：
   - Resources：文件列表
   - Tools：读取/写入/搜索文件
   - 用途：文档管理/代码仓库

2. **数据库 MCP**：
   - Resources：表结构/视图
   - Tools：查询/插入/更新
   - 用途：数据分析/报表生成

3. **Notion MCP**：
   - Resources：页面/数据库
   - Tools：读取/创建/更新页面
   - 用途：知识库集成

4. **GitHub MCP**：
   - Resources：仓库/Issue/PR
   - Tools：创建Issue/提交代码
   - 用途：代码协作

**MCP vs 传统 API 集成**：

| 特性 | 传统 API | MCP |
|------|---------|-----|
| 标准化 | 每个服务不同 | 统一协议 |
| 发现机制 | 手动配置 | 自动发现 |
| 工具描述 | 手写文档 | 结构化 Schema |
| 上下文共享 | 困难 | 原生支持 |
| 开发成本 | 高（每个服务单独开发） | 低（复用框架） |

**MCP 最佳实践**：
- ✅ 为每个外部服务创建独立的 MCP 服务器
- ✅ 使用清晰的工具描述（AI 需要理解）
- ✅ 提供 Schema 验证（避免参数错误）
- ✅ 实现错误处理和重试
- ✅ 添加日志和监控

**MCP 生态系统**：
- [官方 MCP 服务器](https://github.com/modelcontextprotocol/servers)：文件系统/Git/PostgreSQL/Slack 等
- [社区 MCP 服务器](https://github.com/topics/mcp-server)：各种集成
- [MCP SDK](https://github.com/modelcontextprotocol/sdk)：Python/TypeScript/Rust

---

### 6. LLM 微调实践

**数据准备**：
```json
[
  {
    "instruction": "你是一个法律顾问，帮助用户解答法律问题。",
    "input": "我想咨询劳动合同纠纷的问题。",
    "output": "好的，请详细描述您遇到的劳动合同纠纷情况..."
  }
]
```

**微调命令（LLaMA-Factory）**：
```bash
python src/train_bash.py \
    --stage sft \
    --model_name_or_path /path/to/llama-2-7b \
    --dataset your_dataset \
    --template default \
    --finetuning_type lora \
    --lora_rank 8 \
    --lora_alpha 16 \
    --output_dir ./output \
    --per_device_train_batch_size 4 \
    --gradient_accumulation_steps 4 \
    --num_train_epochs 3 \
    --learning_rate 5e-5
```

**评估方法**：
- **自动评估**：困惑度/BLEU/ROUGE
- **人工评估**：准确性/相关性/流畅性
- **A/B 测试**：对比基座模型与微调后模型

### 6. 常见问题与解决方案

**Q1：RAG 系统检索不准确？**
- 优化文档切块（调整 chunk_size/overlap）
- 使用更好的 Embedding 模型（bge-large-zh）
- 增加 Reranker
- 调整检索数量（Top-K）

**Q2：Agent 工具调用失败？**
- 检查工具描述是否清晰
- 使用 Few-shot 示例
- 限制工具数量（<10 个）
- 添加错误重试机制

**Q3：LLM 生成幻觉？**
- 强调"基于检索内容回答"
- 使用引用溯源
- 降低 Temperature（0.1-0.3）
- 增加"不知道就说不知道"提示

**Q4：微调后模型效果变差？**
- 检查数据质量（是否有噪声）
- 调整学习率（降低到 1e-5）
- 增加训练数据量
- 使用更小的 LoRA rank（4-8）

### 7. Skill 开发最佳实践 ⭐

**什么是 Skill？**
- Skill 是封装好的、可复用的 AI 能力单元
- 比 Tool 更高级（包含提示词 + 工具 + 执行逻辑）
- 比 Agent 更轻量（专注单一任务）

**Skill 基础结构**：
```python
from typing import Dict, Any
from abc import ABC, abstractmethod

class BaseSkill(ABC):
    """Skill 基类"""
    
    def __init__(self, name: str, description: str):
        self.name = name
        self.description = description
    
    @abstractmethod
    def execute(self, input_data: Dict[str, Any]) -> Dict[str, Any]:
        """执行 Skill 的核心逻辑"""
        pass
    
    def validate_input(self, input_data: Dict[str, Any]) -> bool:
        """验证输入参数"""
        pass

class DataAnalysisSkill(BaseSkill):
    """数据分析 Skill 示例"""
    
    def __init__(self):
        super().__init__(
            name="data_analysis",
            description="分析数据集并生成洞察报告"
        )
    
    def execute(self, input_data: Dict[str, Any]) -> Dict[str, Any]:
        """
        输入：{"data": DataFrame, "analysis_type": "descriptive"}
        输出：{"insights": [...], "visualizations": [...]}
        """
        # 1. 数据清洗
        cleaned_data = self._clean_data(input_data["data"])
        
        # 2. 数据分析
        insights = self._analyze(cleaned_data, input_data["analysis_type"])
        
        # 3. 生成可视化
        visualizations = self._create_visualizations(cleaned_data)
        
        return {
            "insights": insights,
            "visualizations": visualizations
        }
```

**Skill 注册与发现**：
```python
class SkillRegistry:
    """Skill 注册中心"""
    
    def __init__(self):
        self.skills = {}
    
    def register(self, skill: BaseSkill):
        """注册 Skill"""
        self.skills[skill.name] = skill
    
    def get(self, name: str) -> BaseSkill:
        """获取 Skill"""
        return self.skills.get(name)
    
    def list_all(self):
        """列出所有 Skill"""
        return [(name, skill.description) 
                for name, skill in self.skills.items()]

# 使用示例
registry = SkillRegistry()
registry.register(DataAnalysisSkill())
registry.register(ReportGenerationSkill())
registry.register(CodeReviewSkill())

# Agent 调用 Skill
skill = registry.get("data_analysis")
result = skill.execute({"data": df, "analysis_type": "descriptive"})
```

**Skill 组合与编排**：
```python
class SkillChain:
    """Skill 链式执行"""
    
    def __init__(self, skills: list):
        self.skills = skills
    
    def execute(self, input_data: Dict[str, Any]) -> Dict[str, Any]:
        """按顺序执行多个 Skill"""
        result = input_data
        for skill in self.skills:
            result = skill.execute(result)
        return result

# 组合示例：数据分析 → 报告生成 → 邮件发送
chain = SkillChain([
    DataAnalysisSkill(),
    ReportGenerationSkill(),
    EmailSendingSkill()
])
final_result = chain.execute({"data": df})
```

**常见 Skill 模式**：

1. **数据处理 Skill**
   - 输入：原始数据
   - 输出：处理后的数据
   - 示例：清洗/转换/聚合/去重

2. **内容生成 Skill**
   - 输入：参数 + 模板
   - 输出：生成的内容
   - 示例：文章/报告/代码/邮件

3. **交互 Skill**
   - 输入：用户输入
   - 输出：响应
   - 示例：问答/对话/引导/澄清

4. **集成 Skill**
   - 输入：API 参数
   - 输出：API 响应
   - 示例：调用外部 API/数据库/文件系统

**Skill 设计原则**：
- ✅ **单一职责**：一个 Skill 只做一件事
- ✅ **可配置**：通过参数控制行为
- ✅ **可测试**：输入输出明确，易于测试
- ✅ **文档完善**：清晰的说明和示例
- ✅ **错误处理**：优雅处理异常情况

**Skill vs Tool vs Agent 对比**：

| 特性 | Tool | Skill | Agent |
|------|------|-------|-------|
| 复杂度 | 低（单一函数） | 中（逻辑封装） | 高（完整流程） |
| 包含内容 | 函数 | 提示词+工具+逻辑 | 规划+执行+反思 |
| 适用场景 | 简单操作 | 可复用能力 | 复杂任务 |
| 示例 | 搜索/计算器 | 数据分析/报告生成 | 自主任务完成 |

---

### 8. 性能优化技巧

**检索优化**：
- 使用 GPU 加速 Embedding
- 批量处理文档
- 异步检索
- 缓存热门查询

**生成优化**：
- 流式输出（SSE）
- 批处理请求
- 使用更快的模型（GPT-3.5 vs GPT-4）
- 本地部署小模型

**系统优化**：
- Redis 缓存
- 消息队列（异步处理）
- 负载均衡
- 监控与日志

---

## 🚀 下一步

完成本阶段后，你应该：
- ✅ 掌握零代码 AI 应用搭建（Dify/Coze）
- ✅ 熟练使用 LangChain 开发 RAG 系统
- ✅ 掌握 LangGraph 复杂 Agent 开发
- ✅ 具备 LLM 微调能力
- ✅ 有多个完整的 AI 应用项目
- ✅ 能独立开发企业级 AI 系统

**这是整个学习路径的核心阶段，恭喜你走到这一步！** 🎉

**准备好进入阶段6：AI工程化了吗？** ⚙️
