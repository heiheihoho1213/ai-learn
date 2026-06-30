# AI 学习路线图 - 预期完整文件结构

> 汇总所有阶段的项目文件结构，方便统览和导航

---

## Stage 0：提示词工程（2周）

```
stage0/
├── README.md                    # 学习计划
└── exercises/
    ├── README.md                # 5 个实战练习
    ├── exercise1_travel/        # 旅游规划助手
    ├── exercise2_resume/        # 简历优化
    ├── exercise3_code/          # 代码生成
    ├── exercise4_data/          # 数据分析
    └── exercise5_report/        # 报告生成
```

[查看详细说明 →](stage0/README.md)

---

## Stage 1：Python 基础（3周）

```
stage1/
├── README.md                    # 本文件
├── leetcode/                    # LeetCode 练习
│   ├── day1_10.py              # Day 1-2 的 10 题
│   ├── day3_10.py              # Day 3-4 的 10 题
│   ├── day5_20.py              # Day 5-7 的 20 题
│   └── solutions.md            # 题解笔记
├── numpy_practice/              # Numpy 练习
│   ├── matrix_operations.py
│   └── broadcasting_demo.py
├── pandas_practice/             # Pandas 练习
│   ├── titanic_analysis.ipynb
│   └── time_series_demo.py
├── projects/                    # 三个实战项目
│   ├── project1_ecommerce/     # 电商分析
│   │   ├── data/               # 数据文件
│   │   ├── analysis.ipynb      # Jupyter Notebook
│   │   └── report.md           # 分析报告
│   ├── project2_stock/         # 股票可视化
│   │   ├── fetch_data.py
│   │   └── dashboard.py
│   └── project3_text/          # 文本预处理
│       ├── preprocess.py
│       └── wordcloud.png
└── final_exam/                  # 验收作业
    ├── ticket_analysis.ipynb
    ├── data/                    # 5万条工单数据
    └── report.pdf               # 分析报告
```

[查看详细说明 →](stage1/README.md)

---

## Stage 2：数学基础（3周）

```
stage2/
├── README.md                    # 学习计划
├── linear_algebra/              # 线性代数
│   ├── numpy_matrix.ipynb      # 矩阵运算
│   ├── eigenvalues.py          # 特征值分解
│   └── svd_demo.ipynb          # SVD 奇异值分解
├── calculus/                    # 微积分
│   ├── derivatives.ipynb       # 导数与梯度
│   ├── chain_rule.py           # 链式法则
│   └── optimization.ipynb      # 优化算法
├── probability_statistics/      # 概率统计
│   ├── distributions.ipynb     # 概率分布
│   ├── mle_demo.py             # 最大似然估计
│   └── hypothesis_test.ipynb   # 假设检验
└── final_project/              # 验收作业：推荐系统数学建模
    ├── problem_statement.md
    ├── collaborative_filtering.py
    ├── matrix_factorization.py
    ├── evaluation.ipynb
    └── report.md
```

[查看详细说明 →](stage2/README.md)

---

## Stage 3：ML 与神经网络（6周）

```
stage3/
├── README.md                           # 本文件
├── week1_2_traditional_ml/             # Week 1-2: 传统机器学习
│   ├── supervised_learning/
│   │   ├── knn_from_scratch.py        # KNN 手动实现
│   │   ├── naive_bayes.py
│   │   ├── linear_regression.py
│   │   ├── logistic_regression.py
│   │   └── svm_demo.py
│   ├── ensemble_learning/
│   │   ├── decision_tree.py
│   │   ├── random_forest.py
│   │   ├── gbdt.py
│   │   └── xgboost_demo.ipynb
│   ├── unsupervised_learning/
│   │   ├── kmeans.py
│   │   └── pca.py
│   ├── feature_engineering/            # 特征工程实战
│   │   ├── numeric_features.py
│   │   ├── categorical_features.py
│   │   ├── text_features.py
│   │   ├── feature_selection.py
│   │   └── tf_feature_columns.ipynb   # TF 特征列
│   ├── evaluation/
│   │   ├── metrics.ipynb              # 评估指标
│   │   ├── cross_validation.py
│   │   └── hyperparameter_tuning.ipynb
│   └── kaggle_projects/
│       ├── titanic/                   # 泰坦尼克号
│       └── house_prices/              # 房价预测
├── week3_neural_networks/              # Week 3: 神经网络
│   ├── backprop_derivation.pdf        # 反向传播推导（手写）
│   ├── neural_network_numpy/          # Numpy 实现
│   │   ├── layers.py
│   │   ├── activations.py
│   │   ├── losses.py
│   │   ├── optimizers.py
│   │   ├── network.py
│   │   └── train_mnist.py
│   └── tensorflow_advanced/
│       ├── custom_layer.py
│       ├── custom_training_loop.ipynb
│       ├── batch_normalization.ipynb
│       └── dropout_demo.py
├── week4_cnn/                          # Week 4: CNN
│   ├── conv_basics/
│   │   ├── conv_from_scratch.py       # 手动实现卷积
│   │   ├── pooling_demo.py
│   │   └── receptive_field.ipynb
│   ├── architectures/
│   │   ├── lenet5.py
│   │   ├── alexnet.py
│   │   ├── vggnet.py
│   │   ├── resnet.py                  # ResNet-18/34/50
│   │   ├── mobilenet.py
│   │   └── efficientnet.py
│   ├── cifar10_project/                # CIFAR-10 项目
│   │   ├── data_loader.py
│   │   ├── train.py
│   │   ├── evaluate.py
│   │   ├── transfer_learning.py       # 迁移学习
│   │   └── results.md
│   └── transfer_learning_examples/
│       ├── cats_dogs_classifier.py
│       └── fine_tuning_demo.ipynb
├── week5_rnn_lstm/                     # Week 5: RNN/LSTM
│   ├── rnn_basics/
│   │   ├── vanilla_rnn.py
│   │   └── gradient_problem.ipynb     # 梯度消失演示
│   ├── lstm_gru/
│   │   ├── lstm_from_scratch.py       # LSTM 手动实现
│   │   ├── gru_demo.py
│   │   └── sentiment_analysis/        # 情感分析项目
│   ├── seq2seq/
│   │   ├── encoder_decoder.py
│   │   ├── attention_intro.py         # 注意力机制入门
│   │   └── translation_demo.ipynb
│   └── time_series/
│       └── stock_prediction.py
├── week6_optimization_exam/            # Week 6: 优化与验收
│   ├── optimization/
│   │   ├── learning_rate_scheduling.py
│   │   ├── batch_normalization.py
│   │   ├── dropout.py
│   │   └── data_augmentation.ipynb
│   ├── regularization/
│   │   ├── l1_l2_regularization.py
│   │   └── early_stopping_demo.py
│   └── final_exam/
│       ├── problem_statement.md
│       ├── task1_classification/      # 图像分类
│       ├── task2_detection/           # 目标检测
│       └── report.md
└── resources/
    ├── papers/                         # 经典论文
    └── datasets/                       # 数据集
```

[查看详细说明 →](stage3/README.md)

---

## Stage 4：NLP 与 Transformer（6周）

```
stage4/
├── README.md                           # 本文件
├── week1_attention/                    # Week 1: 注意力机制
│   ├── seq2seq_attention.ipynb        # Seq2Seq + Attention
│   ├── self_attention_numpy.py        # Self-Attention 手动实现
│   ├── multi_head_attention.py        # Multi-Head Attention
│   └── attention_visualization.ipynb   # 注意力可视化
├── week2_transformer/                  # Week 2: Transformer
│   ├── positional_encoding.ipynb      # 位置编码
│   ├── transformer_encoder.py         # Encoder 实现
│   ├── transformer_decoder.py         # Decoder 实现
│   ├── transformer_full.py            # 完整 Transformer
│   └── translation_project/           # 翻译项目
│       ├── data_loader.py
│       ├── train.py
│       ├── inference.py
│       └── results.md
├── week3_bert/                         # Week 3: BERT
│   ├── bert_architecture.ipynb        # BERT 架构详解
│   ├── mlm_pretraining.py             # MLM 预训练示例
│   ├── tokenizer_demo.ipynb           # WordPiece Tokenizer
│   └── text_classification/           # 文本分类项目
│       ├── data_preprocess.py
│       ├── bert_classifier.py
│       ├── train.py
│       ├── evaluate.py
│       └── results.md
├── week4_gpt/                          # Week 4: GPT
│   ├── gpt_architecture.ipynb         # GPT 架构
│   ├── text_generation.py             # 文本生成
│   ├── decoding_strategies.ipynb      # 解码策略对比
│   ├── perplexity_eval.py             # 困惑度评估
│   └── poetry_generation/             # 诗歌生成项目
│       ├── finetune_gpt2.py
│       ├── generate.py
│       └── samples/
├── week5_advanced/                     # Week 5: 预训练模型进阶
│   ├── model_comparison.ipynb         # 模型对比
│   ├── chinese_nlp/                   # 中文 NLP
│   │   ├── chinese_tokenization.ipynb
│   │   ├── bert_wwm_demo.py
│   │   └── text_classification/       # 中文文本分类
│   │       ├── data/
│   │       ├── train.py
│   │       └── results.md
│   └── ner_project/                   # 命名实体识别
│       ├── data_preprocess.py
│       ├── bert_ner.py
│       └── results.md
├── week6_variants/                     # Week 6: 变体与验收
│   ├── efficient_transformers.ipynb   # 高效 Transformer
│   ├── vision_transformer.ipynb       # ViT
│   └── multimodal_demo.ipynb          # 多模态 Transformer
├── final_exam/                         # 验收作业
│   ├── problem_statement.md
│   ├── task1_sentiment/               # 多语言情感分析
│   ├── task2_qa/                      # 问答系统
│   ├── task3_summarization/           # 文本摘要
│   └── report.md
└── resources/
    ├── papers/                         # 参考论文
    ├── pretrained_models/              # 预训练模型
    └── datasets/                       # 数据集
```

[查看详细说明 →](stage4/README.md)

---

## Stage 5：LLM 应用开发（8周）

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

[查看详细说明 →](stage5/README.md)

---

## Stage 6：AI 工程化（6周）

```
stage6/
├── README.md                           # 本文件
├── week1_deployment/                   # Week 1: 模型部署
│   ├── flask_api/
│   │   ├── app.py
│   │   ├── model.py
│   │   └── requirements.txt
│   ├── fastapi_demo/
│   │   ├── main.py
│   │   ├── schemas.py
│   │   └── Dockerfile
│   ├── docker_examples/
│   │   ├── Dockerfile.multi-stage
│   │   ├── docker-compose.yml
│   │   └── .dockerignore
│   └── serving_frameworks/
│       ├── tf_serving/
│       ├── torchserve/
│       └── triton/
│           └── project1_multi_model/
├── week2_optimization/                 # Week 2: 模型优化
│   ├── quantization/
│   │   ├── tf_lite_quantization.py
│   │   ├── onnx_quantization.py
│   │   └── bert_int8_demo.py
│   ├── compression/
│   │   ├── pruning_demo.py
│   │   ├── distillation.py
│   │   └── distilbert_training/
│   ├── inference_acceleration/
│   │   ├── onnx_runtime_demo.py
│   │   ├── tensorrt_demo.py
│   │   └── openvino_demo.py
│   └── project2_performance_comparison/
│       ├── benchmark.py
│       └── report.md
├── week3_kubernetes/                   # Week 3: K8s 部署
│   ├── k8s_basics/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── ingress.yaml
│   │   └── hpa.yaml
│   ├── helm_charts/
│   │   ├── ai-service/
│   │   └── values.yaml
│   ├── kserve/
│   │   └── inferenceservice.yaml
│   └── project3_ha_deployment/
│       ├── manifests/
│       └── README.md
├── week4_mlops/                        # Week 4: MLOps
│   ├── mlflow_demo/
│   │   ├── train_with_mlflow.py
│   │   ├── register_model.py
│   │   └── deploy_model.py
│   ├── wandb_demo/
│   │   └── experiment_tracking.py
│   ├── ci_cd/
│   │   ├── .github/workflows/
│   │   │   ├── train.yml
│   │   │   └── deploy.yml
│   │   └── dvc_setup/
│   └── monitoring/
│       ├── prometheus.yml
│       ├── grafana_dashboard.json
│       └── drift_detection.py
├── week5_optimization/                 # Week 5: 系统优化
│   ├── batching/
│   │   ├── dynamic_batching.py
│   │   └── batch_server.py
│   ├── caching/
│   │   ├── redis_cache.py
│   │   └── cache_strategies.py
│   ├── async_processing/
│   │   ├── celery_tasks.py
│   │   └── kafka_consumer.py
│   ├── high_availability/
│   │   ├── nginx.conf
│   │   ├── circuit_breaker.py
│   │   └── retry_logic.py
│   └── project5_ha_system/
│       ├── architecture.md
│       └── deployment/
├── week6_final_project/                # Week 6: 综合项目
│   └── final_exam/
│       ├── problem_statement.md
│       ├── ai_service/                 # AI 服务
│       │   ├── models/
│       │   ├── api/
│       │   └── deployment/
│       ├── mlops/                      # MLOps 流程
│       │   ├── training_pipeline/
│       │   ├── deployment_pipeline/
│       │   └── monitoring/
│       ├── performance_test/           # 性能测试
│       │   ├── load_test.py
│       │   └── stress_test.py
│       └── report.md
└── resources/
    ├── deployment_templates/
    └── monitoring_configs/
```

[查看详细说明 →](stage6/README.md)

---

## Stage 7：多模态与前沿（4周）

```
stage7/
├── README.md                           # 本文件
├── week1_image_generation/
│   ├── day1_diffusion_theory.ipynb    # 扩散模型原理推导
│   ├── day3_prompt_library.md         # 提示词库（分类整理）
│   └── day5_comic_generator/          # AI 漫画生成器
│       ├── generate_character.py      # 生成人物参考图
│       ├── controlnet_pose.py         # 姿态控制
│       └── comic_output/              # 生成的 4 格漫画
├── week2_model_finetuning/
│   ├── lora_training/
│   │   ├── dataset/                   # 训练数据（15 张图）
│   │   ├── config.yaml                # Kohya 训练配置
│   │   └── output/model.safetensors   # 训练好的 LoRA 权重
│   └── ecommerce_image_gen/           # 电商商品图生成系统
│       ├── remove_bg.py               # 背景去除
│       ├── scene_generation.py        # 场景替换
│       └── outputs/                   # 生成的 30 张商品图
├── week3_multimodal/
│   ├── clip_image_search/
│   │   ├── build_index.py             # 构建 FAISS 索引
│   │   ├── query.py                   # 以图搜图
│   │   └── image_embeddings.npy       # 10000 张图的特征向量
│   └── multimodal_rag/
│       ├── pdf_parser.py              # 解析 PDF（文字+图片）
│       ├── image_caption.py           # LLaVA 生成图片描述
│       ├── hybrid_retriever.py        # 图文混合检索
│       └── qa_system.py               # 问答主流程
├── week4_video_3d/
│   ├── animatediff_demo.ipynb         # 视频生成实验
│   ├── 3d_reconstruction/             # 3D 重建项目
│   │   ├── input_image.jpg
│   │   └── output_model.obj
│   └── paper_reproduction/
│       ├── paper.pdf                  # 复现的论文
│       ├── code/                      # 复现代码
│       └── blog_post.md               # 技术博客
└── final_projects/
    ├── project_a_ai_art_app/          # 个性化 AI 绘画应用
    ├── project_b_multimodal_service/  # 多模态智能客服
    └── project_c_video_generator/     # 视频内容生成工具
```

[查看详细说明 →](stage7/README.md)

---

## 📊 统计信息

| 阶段 | 文件夹数 | 主要项目数 | 代码文件类型 |
|------|---------|-----------|-------------|
| Stage 0 | 5 | 5 | Prompt |
| Stage 1 | 8 | 4 | .py, .ipynb |
| Stage 2 | 4 | 1 | .py, .ipynb |
| Stage 3 | 20+ | 10+ | .py, .ipynb, .pdf |
| Stage 4 | 15+ | 8+ | .py, .ipynb |
| Stage 5 | 25+ | 10+ | .py, .yaml, .sh |
| Stage 6 | 20+ | 6 | .py, .yaml, Dockerfile |
| Stage 7 | 10+ | 3 | .py, .ipynb, .yaml |

**总计约 100+ 个子目录，30+ 个综合项目**

---

*最后更新：2026/06/30*
