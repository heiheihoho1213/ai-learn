# AI 专业术语词典

> 按字母顺序排列，涵盖本课程全部阶段涉及的核心术语

---

## A

### Agent（智能体）
具备感知环境、自主规划、调用工具并执行动作的 AI 系统。与普通对话模型的区别：Agent 能主动采取行动（搜索网页、运行代码、调用 API），而不仅仅生成文本。

### Attention（注意力机制）
一种让模型在处理序列时，动态关注不同位置信息的机制。通过计算 Query、Key、Value 三个矩阵的权重来实现。是 Transformer 的核心组件。

### Activation Function（激活函数）
引入非线性的数学函数，使神经网络能学习复杂模式。常见：
- **ReLU**：`max(0, x)`，最常用
- **Sigmoid**：输出 0-1，用于二分类输出层
- **Softmax**：多分类输出层，输出概率分布
- **GELU**：Transformer 常用，比 ReLU 更平滑

### AutoEncoder（自编码器）
将输入压缩到低维空间（编码），再还原回原始维度（解码）的网络。用于降维、特征提取、图像去噪。VAE 是其概率版本。

---

## B

### Backpropagation（反向传播）
神经网络训练算法，通过链式法则计算损失对每个参数的梯度，从输出层向输入层传播。简称 Backprop。

### Batch（批次）
一次前向传播使用的样本数量。相关概念：
- **Batch Size**：每批样本数
- **Mini-batch**：介于全量和单样本之间（通常 32-512）
- **Epoch**：遍历完整数据集一次

### BERT（Bidirectional Encoder Representations from Transformers）
Google 2018 年发布的预训练语言模型，使用双向 Transformer Encoder。特点：同时利用上下文信息，适合文本理解任务（分类、NER、问答）。

### BFloat16（Brain Float 16）
一种 16 位浮点数格式，专为深度学习设计，保留与 Float32 相同的指数位，减少精度问题。训练 LLM 的主流数值格式。

### BoW（Bag of Words，词袋模型）
最简单的文本表示方法，将文本视为无序词频集合，忽略语序和语义。现已被词向量和语言模型取代。

---

## C

### Chain-of-Thought（思维链，CoT）
提示词技巧，引导模型逐步推理（"Let's think step by step"），显著提升复杂推理任务的准确率。分为 Zero-shot CoT 和 Few-shot CoT。

### CNN（Convolutional Neural Network，卷积神经网络）
专为图像处理设计的网络，通过卷积核提取局部特征。核心组件：
- **Conv Layer**：卷积层，提取特征
- **Pooling Layer**：下采样，减少维度
- **FC Layer**：全连接层，输出分类

### ControlNet
基于 Stable Diffusion 的扩展，通过额外条件（边缘图、深度图、姿态骨骼）精确控制图像生成。支持 Canny、Depth、Pose 等 9 种控制方式。

### Cross-Entropy Loss（交叉熵损失）
分类任务最常用的损失函数：`L = -Σ y_i * log(p_i)`。衡量预测概率分布与真实标签的差异，值越小越好。

---

## D

### DDPM（Denoising Diffusion Probabilistic Models）
扩散模型的基础论文（2020），定义了前向加噪和逆向去噪的数学框架。是 Stable Diffusion 的理论基础。

### Decision Tree（决策树）
通过一系列 if-else 判断对数据分类/回归的树状模型。优点：可解释性强。缺点：易过拟合，集成学习（随机森林/XGBoost）是常用改进方案。

### Deep Learning（深度学习）
使用多层神经网络自动学习特征的机器学习方法。"深度"指网络层数多（通常 > 3 层）。是当前 AI 的主流范式。

### Diffusion Model（扩散模型）
通过逐步加噪（Forward Process）和学习去噪（Reverse Process）来生成数据的模型。Stable Diffusion 是最知名的图像扩散模型。

### DPO（Direct Preference Optimization）
LLM 对齐训练方法，直接从人类偏好数据（好/坏回答对）优化模型，比 RLHF 更简单稳定。

### Dropout
正则化技术，训练时随机关闭一定比例的神经元，防止过拟合。推理时关闭 Dropout（所有神经元参与）。

---

## E

### Embedding（嵌入/向量化）
将离散对象（词、图片、用户）映射为连续稠密向量的过程。相似的对象在向量空间中距离更近。是语义搜索和推荐系统的基础。

### Epoch（轮次）
训练集被完整遍历一次。通常需要多个 Epoch 才能收敛。过多 Epoch 会导致过拟合。

### RLHF（Reinforcement Learning from Human Feedback，人类反馈强化学习）
通过人类对输出的评分来训练奖励模型，再用强化学习优化 LLM 的方法。ChatGPT 使用此技术与人类价值观对齐。参见 DPO（更简单的替代方案）。

---

## F

### FAISS（Facebook AI Similarity Search）
Meta 开源的高效向量相似度搜索库。支持百亿级向量的近似最近邻检索，是向量数据库的核心算法之一。

### Feature Engineering（特征工程）
从原始数据中手动提取、转换、选择有价值特征的过程。传统 ML 高度依赖此步骤，深度学习可自动学习特征。

### Few-shot Learning（少样本学习）
仅用少量示例（通常 1-10 个）就能完成新任务的能力。在提示词中提供示例即为 Few-shot Prompting。

### Fine-tuning（微调）
在预训练模型基础上，用特定领域数据继续训练，使模型适应特定任务。比从头训练成本低得多。

### FID（Fréchet Inception Distance）
评估生成图像质量的指标，衡量生成图像与真实图像在特征空间的分布距离。值越小，生成质量越高。

---

## G

### GAN（Generative Adversarial Network，生成对抗网络）
由生成器（Generator）和判别器（Discriminator）对抗训练的生成模型。生成器学习生成逼真样本，判别器学习区分真假。已被扩散模型部分取代。

### GPT（Generative Pre-trained Transformer）
OpenAI 开发的自回归语言模型，使用 Transformer Decoder 结构，通过预测下一个词来训练。GPT-4o 是当前最强版本之一。

### Gradient（梯度）
损失函数对参数的偏导数，指向损失增大最快的方向。反向传播计算梯度，梯度下降沿负梯度方向更新参数。

### Gradient Descent（梯度下降）
优化算法，沿梯度反方向更新参数以最小化损失。变体：
- **SGD**：随机梯度下降，每次用单个样本
- **Adam**：自适应学习率，最常用
- **AdamW**：Adam + 权重衰减，LLM 训练主流

---

## H

### Hallucination（幻觉）
LLM 生成看起来合理但实际上错误或虚构的信息。核心挑战之一。RAG 是减少幻觉的常用方法。

### Hyperparameter（超参数）
训练前手动设置的参数（学习率、批大小、网络层数），与训练中自动学习的模型参数（权重）区分。

---

## I

### In-context Learning（上下文学习）
无需梯度更新，仅通过在提示词中提供示例让 LLM 完成新任务的能力。Few-shot Prompting 是其主要形式。

### Inference（推理）
模型训练完成后，对新输入生成预测输出的过程。与 Training（训练）相对。

---

## K

### KNN（K-Nearest Neighbors，K 近邻）
最简单的分类/回归算法，通过找到训练集中最近的 K 个样本来预测新样本的标签。无需训练，计算开销在预测时。

### KV Cache（键值缓存）
Transformer 推理优化技术，将已计算的 Key-Value 矩阵缓存，避免重复计算。显著加速自回归生成速度。

---

## L

### LangChain
Python 框架，封装 LLM 调用、文档加载、向量数据库、Chain 组合等功能，简化 AI 应用开发。

### LangGraph
基于 LangChain 的有状态 Agent 框架，用图（节点 + 边）表示 Agent 的决策流程，支持循环、条件分支和多 Agent 协作。

### Latent Space（潜在空间）
模型内部的高维特征表示空间。扩散模型在潜在空间而非像素空间操作（LDM），大幅降低计算量。

### Learning Rate（学习率）
控制每次参数更新幅度的超参数。过大导致不收敛，过小收敛极慢。通常配合学习率调度（Scheduler）使用。

### LLM（Large Language Model，大语言模型）
规模极大（数十亿到数万亿参数）的语言模型，通过海量文本预训练。代表：GPT-4、Claude、Gemini、Llama。

### LoRA（Low-Rank Adaptation）
LLM 高效微调方法，只训练原始权重矩阵的低秩分解矩阵（A 和 B），参数量仅为全参微调的 0.1%-1%。图像生成中也广泛用于风格定制。

### Loss Function（损失函数）
衡量模型预测与真实标签差异的函数。训练目标是最小化损失。分类用交叉熵，回归用均方误差（MSE）。

### LSTM（Long Short-Term Memory，长短期记忆网络）
RNN 的改进版，通过输入门、遗忘门、输出门解决梯度消失问题，能捕捉长距离依赖。已被 Transformer 大部分取代。

---

## M

### MCP（Model Context Protocol，模型上下文协议）
Anthropic 2024 年发布的开放协议，标准化 AI 应用连接外部工具/数据源的方式。类比 USB 接口：MCP Server 暴露 Resources/Tools/Prompts，任何支持 MCP 的客户端均可调用。

### MLOps（Machine Learning Operations）
将 ML 模型从实验阶段推向生产并持续维护的工程实践，包括模型版本管理、CI/CD、监控、漂移检测。类比软件工程的 DevOps。

### Multi-Head Attention（多头注意力）
Transformer 的核心组件，将注意力机制并行运行 h 次（多个"头"），每个头关注不同的语义关系，结果拼接后输出。

---

## N

### Naive Bayes（朴素贝叶斯）
基于贝叶斯定理、假设特征相互独立的分类算法。"朴素"指独立性假设（实际中常不成立，但效果仍不错）。常用于文本分类、垃圾邮件过滤。

### NER（Named Entity Recognition，命名实体识别）
从文本中识别人名、地名、组织名等实体的 NLP 任务。如："马云（人名）创立了阿里巴巴（组织名）"。

### Neural Network（神经网络）
模仿生物神经元连接方式的计算模型，由输入层、隐藏层、输出层组成，通过反向传播学习。

---

## O

### ONNX（Open Neural Network Exchange）
开放的神经网络模型格式，支持不同框架（PyTorch/TensorFlow）之间的模型转换，便于部署。

### Overfitting（过拟合）
模型在训练集上表现好，但在测试集上表现差。原因：模型复杂度过高或训练数据不足。解决：正则化、Dropout、数据增强、Early Stopping。

### Optimizer（优化器）
执行梯度下降更新参数的算法。Adam/AdamW 是当前最常用的优化器。

---

## P

### Perplexity（困惑度）
语言模型的评估指标，衡量模型对测试文本的"惊讶程度"，值越低越好（表示模型预测越准确）。

### Pooling（池化）
CNN 中的下采样操作，减少特征图尺寸。
- **Max Pooling**：取区域最大值，保留最显著特征
- **Average Pooling**：取区域平均值

### Prompt（提示词）
发送给语言模型的输入文本，包含任务描述、示例、上下文等。Prompt Engineering 是设计有效提示词的技术。

### Prompt Engineering（提示词工程）
设计、优化提示词以使 LLM 产生更好输出的技术。核心技巧：零样本/少样本、思维链（CoT）、ReAct。

### Pruning（剪枝）
模型压缩技术，移除神经网络中不重要的参数（接近 0 的权重）以减少模型大小和计算量。

---

## Q

### QLoRA（Quantized Low-Rank Adaptation）
LoRA 的量化版本，将基础模型量化为 4bit，仅微调 LoRA 低秩矩阵。可在单张消费级 GPU（24GB 显存）上微调 70B 模型。

### Quantization（量化）
将模型参数从高精度（Float32）转换为低精度（Int8/Int4）以减少内存和加速推理的技术。INT8 量化通常损失 < 1% 精度。

---

## R

### RAG（Retrieval-Augmented Generation，检索增强生成）
将向量检索与 LLM 生成结合的技术：检索相关文档片段 → 与问题一起输入 LLM → 生成有据可查的答案。有效减少幻觉，解决知识截止问题。

### ReAct（Reasoning + Acting）
Agent 的思考框架：Thought（分析）→ Action（调用工具）→ Observation（观察结果）循环，直到任务完成。

### ResNet（Residual Network，残差网络）
引入残差连接（Skip Connection）的 CNN，解决深层网络的梯度消失问题。ResNet-50/101 是图像分类的经典基线。

### RNN（Recurrent Neural Network，循环神经网络）
处理序列数据的网络，有"记忆"状态可传递上下文。存在梯度消失问题，已被 LSTM 和 Transformer 取代。

### ROUGE（Recall-Oriented Understudy for Gisting Evaluation）
文本摘要的评估指标，衡量生成摘要与参考摘要的 n-gram 重叠程度。ROUGE-1/2/L 是最常用的变体。

---

## S

### Self-Attention（自注意力）
Attention 机制的一种形式，序列中每个位置都与所有其他位置计算注意力权重，捕捉全局依赖关系。Transformer 的核心。

### Seq2Seq（Sequence to Sequence）
输入序列 → 输出序列的模型架构，由 Encoder 和 Decoder 组成。机器翻译、摘要、对话系统的经典架构。

### Skill（技能单元）
可复用的 AI 能力模块，封装特定功能（搜索、计算、数据处理），供 Agent 调用。比 Tool 更高层次的抽象。

### Softmax
将任意实数向量转换为概率分布的函数：`p_i = exp(x_i) / Σ exp(x_j)`。多分类任务输出层必用。

### Stable Diffusion
Stability AI 发布的开源图像生成模型，基于 LDM（潜在扩散模型）。在潜在空间操作，计算效率远高于像素空间扩散模型。

### SVM（Support Vector Machine，支持向量机）
通过寻找最优超平面分类的算法，最大化类间边界（Margin）。核技巧（Kernel Trick）使其可处理非线性数据。

---

## T

### Temperature（温度）
控制 LLM 输出随机性的参数。Temperature = 0：确定性输出（贪心选择）；Temperature = 1：按原始概率采样；> 1：更随机/创意。

### TensorFlow
Google 开发的深度学习框架，工业部署广泛。Keras 是其高级 API。特点：计算图静态，适合大规模生产部署（TF Serving、TFLite）。

### Token（词元）
LLM 处理文本的基本单位，不等于词，中文通常 1-2 字符为 1 token，英文约 4 字符为 1 token。Tokenizer 负责文本与 token 的转换。

### Tokenizer（分词器）
将文本切分为 Token 的工具。BPE（Byte Pair Encoding）和 WordPiece 是主流算法。不同模型有各自专用的 Tokenizer。

### Top-p / Top-k（采样策略）
LLM 生成时的采样方法：
- **Top-k**：仅从概率最高的 k 个 token 中采样
- **Top-p（Nucleus Sampling）**：从累积概率 > p 的最小 token 集合中采样

### Transfer Learning（迁移学习）
将在大数据集（如 ImageNet）预训练的模型，迁移到小数据集的新任务上。预训练模型已学到通用特征，微调只需少量数据。

### Transformer
2017 年 Google 提出的序列建模架构，完全基于注意力机制。Multi-Head Attention + Feed-Forward + 残差连接 + Layer Norm 是其核心组件。是当前 NLP 和多模态模型的统一架构。

---

## U

### Underfitting（欠拟合）
模型在训练集和测试集上都表现差，无法捕捉数据规律。原因：模型过于简单或训练不足。解决：增加模型复杂度、训练更长时间。

---

## V

### VAE（Variational AutoEncoder，变分自编码器）
在潜在空间学习概率分布（而非确定点）的生成模型。Stable Diffusion 使用 VAE 在像素和潜在空间之间转换。

### Vector Database（向量数据库）
专门存储和检索高维向量的数据库，支持近似最近邻（ANN）搜索。代表：Milvus、Pinecone、Chroma、Qdrant。RAG 系统的核心组件。

### VGG（Visual Geometry Group）
Oxford 提出的深层 CNN（VGG-16/19），通过堆叠 3×3 卷积构建，结构简单但效果好。常用作特征提取器。

---

## W

### Word2Vec
Google 2013 年提出的词向量训练方法，通过预测上下文（CBOW）或用上下文预测词（Skip-gram）学习词的稠密向量表示。

### Weight（权重）
神经网络中可训练的参数，通过反向传播更新。"模型参数量"指所有权重的总数（如 GPT-3 有 1750 亿参数）。

---

## X

### XGBoost（eXtreme Gradient Boosting）
梯度提升决策树的高效实现，结构化数据任务的王者算法，Kaggle 竞赛首选。通过集成多棵弱决策树提升预测精度。

---

## Z

### Zero-shot Learning（零样本学习）
不提供任何示例，直接让模型完成新任务的能力。LLM 的重要能力，依赖大规模预训练积累的通用知识。

---

## 数学符号说明

| 符号 | 含义 |
|------|------|
| `W, θ` | 模型权重/参数 |
| `∇L` | 损失 L 的梯度 |
| `η` (eta) | 学习率 |
| `σ` (sigma) | Sigmoid 函数 / 标准差 |
| `⊗` | 卷积操作 |
| `d_model` | Transformer 隐藏维度 |
| `d_k` | 注意力头的维度 |
| `QKV` | Query、Key、Value 矩阵 |

---

## 常见缩写速查

| 缩写 | 全称 | 中文 |
|------|------|------|
| LLM | Large Language Model | 大语言模型 |
| RAG | Retrieval-Augmented Generation | 检索增强生成 |
| NLP | Natural Language Processing | 自然语言处理 |
| CV | Computer Vision | 计算机视觉 |
| RL | Reinforcement Learning | 强化学习 |
| SFT | Supervised Fine-Tuning | 监督微调 |
| RLHF | Reinforcement Learning from Human Feedback | 人类反馈强化学习 |
| DPO | Direct Preference Optimization | 直接偏好优化 |
| ANN | Approximate Nearest Neighbor | 近似最近邻 |
| FID | Fréchet Inception Distance | 生成质量评估 |
| MRR | Mean Reciprocal Rank | 平均倒数排名 |
| QPS | Queries Per Second | 每秒查询数 |
| OOM | Out of Memory | 显存溢出 |
| FP16 | Float Point 16 | 半精度浮点 |
| INT8 | Integer 8 | 8位整数量化 |
| LoRA | Low-Rank Adaptation | 低秩适配 |
| MCP | Model Context Protocol | 模型上下文协议 |
| CoT | Chain-of-Thought | 思维链 |
| ICL | In-Context Learning | 上下文学习 |

---

*最后更新：2026/06/30*
