# 阶段4：NLP与Transformer（6周）

> 本阶段重点：理解 Transformer 架构，掌握 BERT/GPT 预训练模型的使用

## 📖 前置学习资料

在开始本阶段之前，建议先学习以下资料：

### 必读论文
- [Attention Is All You Need (2017)](https://arxiv.org/abs/1706.03762) ⭐ Transformer 开山之作
- [BERT: Pre-training of Deep Bidirectional Transformers (2018)](https://arxiv.org/abs/1810.04805)
- [Improving Language Understanding by Generative Pre-Training (2018)](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf) - GPT-1

### 推荐教程
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) ⭐ 可视化理解 Transformer
- [The Illustrated BERT, GPT-2](https://jalammar.github.io/illustrated-bert/) - BERT/GPT 可视化
- [The Annotated Transformer](http://nlp.seas.harvard.edu/annotated-transformer/) ⭐ 带注释的 Transformer 代码
- [HuggingFace NLP Course](https://huggingface.co/learn/nlp-course) - 官方入门教程

### 视频课程
- [CS224N: Natural Language Processing with Deep Learning](http://web.stanford.edu/class/cs224n/) ⭐ 斯坦福 NLP 课程
- [李宏毅 NLP 课程 - Transformer 部分](https://speech.ee.ntu.edu.tw/~hylee/nlp/2021-spring.html)

### 中文资源
- [深入理解 Transformer](https://zhuanlan.zhihu.com/p/338817680)
- [BERT 详解](https://zhuanlan.zhihu.com/p/46652512)
- [GPT 系列模型原理](https://zhuanlan.zhihu.com/p/350017443)

---

## 📅 学习时间线
- **总时长**：6周（42天）
- **每日投入**：2小时
- **周末投入**：4小时

## ✅ 量化目标
- [ ] 深入理解 Transformer 架构（Self-Attention/Multi-Head Attention）
- [ ] 掌握 BERT/GPT 系列模型的原理与使用
- [ ] 完成 3 个 NLP 任务（文本分类/命名实体识别/文本生成）
- [ ] 在 GLUE 基准任务上微调 BERT（准确率 >85%）
- [ ] 用 GPT-2 实现文本生成（困惑度 <30）
- [ ] 理解预训练-微调范式

---

## 📚 子任务列表

### Week 1: 注意力机制（7天）

#### Day 1-2: Seq2Seq 回顾与注意力引入
- [ ] 回顾 Seq2Seq 架构（Encoder-Decoder）
- [ ] Seq2Seq 的瓶颈问题（固定长度向量）
- [ ] Bahdanau Attention（加性注意力）
- [ ] Luong Attention（乘性注意力）
- [ ] 注意力权重的计算与可视化
- **实践**：在机器翻译任务上实现 Attention

#### Day 3-4: Self-Attention 机制
- [ ] Self-Attention 原理（Q/K/V）
- [ ] 注意力分数计算：Scaled Dot-Product Attention
- [ ] 为什么要除以 √d_k（缩放因子）
- [ ] Position-wise 操作
- [ ] Self-Attention 的并行化优势
- **实践**：从零实现 Self-Attention 层（Numpy）

#### Day 5-7: Multi-Head Attention
- [ ] 多头注意力的动机（不同子空间）
- [ ] Multi-Head Attention 的计算流程
- [ ] 头数（Num Heads）的选择
- [ ] Attention Mask（Padding/Causal）
- [ ] 注意力可视化技巧
- **项目**：实现完整的 Multi-Head Attention 模块（TensorFlow/PyTorch）

---

### Week 2: Transformer 架构（7天）

#### Day 8-10: Transformer Encoder
- [ ] Transformer 整体架构
- [ ] **Encoder 层结构**：
  - Multi-Head Self-Attention
  - Add & Norm（残差连接 + Layer Normalization）
  - Feed-Forward Network（FFN）
  - 为什么用 Layer Norm 而不是 Batch Norm
- [ ] 位置编码（Positional Encoding）⭐
  - 为什么需要位置编码
  - 绝对位置编码（Sinusoidal）
  - 相对位置编码
- [ ] Encoder 的堆叠（N 层）
- **实践**：从零实现 Transformer Encoder

#### Day 11-14: Transformer Decoder 与训练
- [ ] **Decoder 层结构**：
  - Masked Multi-Head Self-Attention
  - Cross-Attention（连接 Encoder 输出）
  - Feed-Forward Network
- [ ] Teacher Forcing 训练策略
- [ ] 推理时的自回归生成
- [ ] Beam Search 解码
- [ ] Transformer 的复杂度分析（O(n²d)）
- **项目**：实现完整的 Transformer 并在翻译任务上训练

---

### Week 3: BERT 预训练语言模型（7天）

#### Day 15-17: BERT 原理
- [ ] **BERT 架构**：
  - 基于 Transformer Encoder
  - 双向编码（Bidirectional）
  - BERT-Base vs BERT-Large
- [ ] **预训练任务** ⭐：
  - Masked Language Model（MLM）
  - Next Sentence Prediction（NSP）
  - 为什么是 15% 的 mask 比例
- [ ] **特殊 Token**：[CLS]/[SEP]/[MASK]/[PAD]
- [ ] **WordPiece Tokenization**
- [ ] BERT 的输入表示：Token + Segment + Position Embedding
- **实践**：理解 BERT 的输入输出格式

#### Day 18-21: BERT 微调
- [ ] **预训练-微调范式** ⭐
- [ ] **下游任务适配**：
  - 文本分类：取 [CLS] 的输出
  - 序列标注：取每个 token 的输出
  - 问答（QA）：预测起始/结束位置
  - 相似度匹配：句子对输入
- [ ] **微调技巧**：
  - 学习率选择（2e-5, 3e-5, 5e-5）
  - Warmup 策略
  - 梯度裁剪
  - 冻结部分层
- [ ] **HuggingFace Transformers 库** ⭐
  - 加载预训练模型
  - Tokenizer 使用
  - Trainer API
- **项目**：用 BERT 完成文本分类任务（IMDb/SST-2）

---

### Week 4: GPT 与文本生成（7天）

#### Day 22-24: GPT 系列
- [ ] **GPT-1/GPT-2/GPT-3 演进**
- [ ] **GPT 架构**：
  - 基于 Transformer Decoder
  - 单向语言模型（从左到右）
  - Causal Mask（自回归）
- [ ] **预训练任务**：Language Modeling
- [ ] **Zero-shot/Few-shot Learning**
- [ ] **GPT vs BERT** 对比：
  - 单向 vs 双向
  - 生成 vs 理解
  - 架构差异
- **实践**：加载 GPT-2 并生成文本

#### Day 25-28: 文本生成技术
- [ ] **解码策略**：
  - Greedy Decoding
  - Beam Search
  - Top-k Sampling
  - Top-p (Nucleus) Sampling ⭐
  - Temperature 控制
- [ ] **生成评估指标**：
  - 困惑度（Perplexity）
  - BLEU/ROUGE（机器翻译/摘要）
  - Distinct-n（多样性）
- [ ] **条件文本生成**：
  - 前缀引导
  - 控制生成（情感/主题）
- [ ] **Fine-tuning GPT**：
  - 语言模型微调
  - 条件生成任务
- **项目**：用 GPT-2 实现诗歌/故事生成

---

### Week 5: 预训练模型进阶（7天）

#### Day 29-31: 其他预训练模型
- [ ] **RoBERTa**：BERT 的改进版
  - 去掉 NSP 任务
  - 动态 Masking
  - 更大的 batch size 和数据
- [ ] **ALBERT**：轻量级 BERT
  - 参数共享
  - 分解 Embedding
- [ ] **ELECTRA**：更高效的预训练
  - 判别式任务（替换 MLM）
  - Generator-Discriminator 架构
- [ ] **T5**：Text-to-Text 框架
  - 统一的输入输出格式
  - 多任务学习
- **实践**：对比不同预训练模型在同一任务上的表现

#### Day 32-35: 中文 NLP 与预训练模型
- [ ] **中文分词**：jieba/pkuseg/HanLP
- [ ] **中文预训练模型**：
  - BERT-wwm（Whole Word Masking）
  - RoBERTa-wwm-ext
  - MacBERT
  - ERNIE（百度）
  - CPM/GLM（清华）
- [ ] **中文语料库**：维基百科/新闻/社交媒体
- [ ] **中文 NLP 任务**：
  - 文本分类（情感分析/新闻分类）
  - 命名实体识别（NER）
  - 关系抽取
  - 问答系统
- **项目**：中文文本分类（THUCNews/ChnSentiCorp）

---

### Week 6: 高级主题与验收（7天）

#### Day 36-38: Transformer 优化与变体
- [ ] **计算优化**：
  - Linformer：线性复杂度
  - Performer：快速注意力
  - Flash Attention
- [ ] **长文本处理**：
  - Longformer：滑动窗口 + 全局注意力
  - BigBird：稀疏注意力
  - Reformer：局部敏感哈希
- [ ] **Vision Transformer (ViT)**：
  - 将图像切成 patch
  - Patch Embedding
  - ViT 在视觉任务上的表现
- [ ] **多模态 Transformer**：
  - CLIP（图文对齐）
  - ViLT（视觉-语言）
- **实践**：理解不同 Transformer 变体的优缺点

#### Day 39-42: 验收作业
- [ ] 完成多任务 NLP 项目
- [ ] 撰写完整的技术报告

---

## 📁 文件结构

> [查看完整项目文件结构汇总 →](../file_structure.md) | [查看核心代码示例 →](../code_examples.md)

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
│   ├── task3_generation/              # 文本生成
│   └── report.md
└── resources/
    ├── papers/                         # 经典论文
    │   ├── Attention_Is_All_You_Need.pdf
    │   ├── BERT.pdf
    │   ├── GPT.pdf
    │   └── T5.pdf
    ├── pretrained_models/              # 预训练模型
    └── datasets/
```

---

## 🎯 验收标准

### 1. Transformer 实现能力（30分）

**从零实现 Transformer**：
- [ ] 实现完整的 Transformer（Encoder + Decoder）
- [ ] 包含 Multi-Head Attention/Positional Encoding/FFN
- [ ] 在机器翻译任务上训练（英德翻译）
- [ ] BLEU 分数 >25

**评分**：
- 90-100分：BLEU >30，代码清晰，有详细注释
- 80-89分：BLEU >25，基本功能完整
- 70-79分：BLEU >20
- <70分：不达标

---

### 2. BERT 应用能力（35分）

**任务A：文本分类（15分）**
- [ ] 使用 HuggingFace Transformers 加载 BERT
- [ ] 在 IMDb 或 SST-2 数据集上微调
- [ ] 准确率 >85%
- [ ] 使用 Trainer API 或自定义训练循环

**任务B：命名实体识别（10分）**
- [ ] 使用 BERT 做序列标注
- [ ] 在 CoNLL-2003 或中文 NER 数据集上训练
- [ ] F1 分数 >85%

**任务C：中文文本分类（10分）**
- [ ] 使用中文预训练模型（BERT-wwm/MacBERT）
- [ ] 在 THUCNews 或 ChnSentiCorp 上训练
- [ ] 准确率 >90%

---

### 3. GPT 生成能力（20分）

**文本生成项目**：
- [ ] 使用 GPT-2 进行文本生成
- [ ] 对比不同解码策略（Greedy/Beam Search/Top-p）
- [ ] 在特定领域数据上微调（诗歌/故事/代码）
- [ ] 生成文本的困惑度 <30
- [ ] 生成样本质量良好（语法正确/主题相关）

---

### 4. 验收作业：多任务 NLP 系统（15分）

**背景**：
- 构建一个统一的 NLP 系统，支持多个任务
- 使用预训练模型作为 Backbone

**任务一：多语言情感分析（5分）**
- [ ] 支持中英文情感分析
- [ ] 使用多语言模型（XLM-RoBERTa/mBERT）
- [ ] 准确率：英文 >85%，中文 >88%

**任务二：问答系统（5分）**
- [ ] 实现抽取式问答（SQuAD 风格）
- [ ] 使用 BERT 预测答案起始/结束位置
- [ ] EM（精确匹配） >70%，F1 >80%

**任务三：文本生成（5分）**
- [ ] 实现摘要生成或对话生成
- [ ] 使用 GPT-2 或 T5
- [ ] ROUGE-L >0.3（摘要）或困惑度 <25（对话）

**提交物**：
```
final_exam/
├── problem_statement.md
├── task1_sentiment/
│   ├── train.py
│   ├── model.py
│   └── results.md
├── task2_qa/
│   ├── data_preprocess.py
│   ├── train.py
│   └── results.md
├── task3_generation/
│   ├── train.py
│   ├── generate.py
│   └── results.md
└── report.md                   # 完整报告（2000字）
```

---

## 📖 推荐学习资源

### 书籍
- 《自然语言处理综论》（第3版）- Dan Jurafsky
- 《动手学深度学习》- 李沐（Transformer 章节）
- 《BERT 技术详解与实战》- 李永彬

### 论文（必读）⭐
- **Attention Is All You Need** (2017) - Transformer 开山之作
- **BERT: Pre-training of Deep Bidirectional Transformers** (2018)
- **Improving Language Understanding by Generative Pre-Training** (2018) - GPT-1
- **Language Models are Few-Shot Learners** (2020) - GPT-3
- **RoBERTa: A Robustly Optimized BERT Pretraining Approach** (2019)
- **T5: Exploring the Limits of Transfer Learning** (2019)

### 在线课程
- [CS224N: NLP with Deep Learning](http://web.stanford.edu/class/cs224n/) ⭐ 斯坦福
- [HuggingFace NLP Course](https://huggingface.co/learn/nlp-course) ⭐ 官方教程
- [李宏毅 NLP 课程](https://speech.ee.ntu.edu.tw/~hylee/nlp/2021-spring.html)

### 工具与框架
- **HuggingFace Transformers** ⭐ - 预训练模型库
- **HuggingFace Datasets** - NLP 数据集
- **Tokenizers** - 快速分词器
- **sentencepiece** - 无监督分词
- **jieba** / **pkuseg** - 中文分词

### 博客与教程
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) ⭐ 可视化教程
- [The Annotated Transformer](http://nlp.seas.harvard.edu/annotated-transformer/) ⭐ 带注释的代码
- [BERT 源码解析](https://github.com/google-research/bert)

---

## 💡 学习建议

### 1. 学习路径
**循序渐进**：
1. Week 1：理解注意力机制的演进（Seq2Seq Attention → Self-Attention → Multi-Head）
2. Week 2：从零实现 Transformer（加深理解）
3. Week 3：学习 BERT（重点是预训练-微调范式）
4. Week 4：学习 GPT（理解生成模型）
5. Week 5：探索其他预训练模型（了解多样性）
6. Week 6：掌握前沿技术（为实际应用做准备）

### 2. 理论与实践结合
- **先读论文，再看代码**：理解动机和设计思想
- **手动实现核心模块**：Self-Attention/Transformer Encoder
- **使用 HuggingFace**：快速应用预训练模型
- **可视化注意力权重**：理解模型在关注什么

### 3. HuggingFace 使用技巧

**加载预训练模型**：
```python
from transformers import BertTokenizer, BertForSequenceClassification

# 加载分词器和模型
tokenizer = BertTokenizer.from_pretrained('bert-base-uncased')
model = BertForSequenceClassification.from_pretrained('bert-base-uncased', num_labels=2)

# 编码文本
inputs = tokenizer("Hello, world!", return_tensors="pt")
outputs = model(**inputs)
```

**微调流程**：
```python
from transformers import Trainer, TrainingArguments

training_args = TrainingArguments(
    output_dir='./results',
    num_train_epochs=3,
    per_device_train_batch_size=16,
    learning_rate=2e-5,
    warmup_steps=500,
    weight_decay=0.01,
    logging_dir='./logs',
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=train_dataset,
    eval_dataset=eval_dataset,
)

trainer.train()
```

### 4. 预训练模型选择

**任务类型**：
- **文本分类/序列标注** → BERT/RoBERTa
- **文本生成** → GPT-2/GPT-3
- **机器翻译/摘要** → T5/mBART
- **问答系统** → BERT/ALBERT
- **多语言任务** → XLM-RoBERTa/mBERT

**模型大小**：
- **资源有限** → BERT-base/DistilBERT/ALBERT
- **追求性能** → BERT-large/RoBERTa-large
- **中文任务** → BERT-wwm/MacBERT/ERNIE

### 5. 微调技巧

**学习率选择**：
- BERT 推荐：2e-5, 3e-5, 5e-5
- 通常从 2e-5 开始尝试
- 使用 Warmup（通常是总步数的 10%）

**防止过拟合**：
- Dropout（BERT 默认 0.1）
- Early Stopping（监控验证集）
- 梯度裁剪（防止梯度爆炸）
- 数据增强（回译/同义词替换）

**冻结策略**：
- 小数据集：冻结底层，只训练顶层
- 大数据集：全量微调
- 渐进式解冻：先训练顶层，再逐步解冻底层

### 6. 常见问题

**Q：BERT 和 GPT 的主要区别？**
- BERT：双向编码，适合理解任务（分类/NER/QA）
- GPT：单向解码，适合生成任务（文本生成/对话）

**Q：为什么 Transformer 需要位置编码？**
- Self-Attention 是无序的（排列不变性）
- 位置编码注入位置信息

**Q：Multi-Head Attention 的优势？**
- 不同的头学习不同的语义关系
- 增强模型表达能力

**Q：如何选择 Beam Search 的 beam size？**
- 太小（1-2）：可能错过最优解
- 太大（>10）：计算量大，且容易生成重复
- 推荐：3-5

### 7. 避免常见错误
- ❌ 不做 Warmup 训练（BERT 微调必须 warmup）
- ❌ 学习率设置过大（BERT 对学习率敏感）
- ❌ 忘记将特殊 token 加入词表（[CLS]/[SEP]）
- ❌ 文本分类只看最后一层（应该取 [CLS] 位置）
- ❌ 生成时不控制温度和采样策略
- ❌ 评估时不使用 model.eval()

---

## 🚀 下一步

完成本阶段后，你应该：
- ✅ 深入理解 Transformer 架构
- ✅ 掌握 BERT/GPT 等预训练模型
- ✅ 能熟练使用 HuggingFace Transformers
- ✅ 能完成文本分类/NER/问答/生成等 NLP 任务
- ✅ 理解预训练-微调范式
- ✅ 有 3 个高质量的 NLP 项目

**准备好进入阶段5：LLM应用开发了吗？** 🚀
