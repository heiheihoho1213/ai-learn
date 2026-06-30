# 阶段3：机器学习与神经网络（6周）

## 📅 学习时间线
- **总时长**：6周（42天）
- **每日投入**：2小时
- **周末投入**：4小时

## ✅ 量化目标
- [ ] 从零实现 8 个经典 ML 算法（不用 Scikit-learn）
- [ ] 从零实现完整的神经网络框架（前向/反向传播）
- [ ] 掌握 TensorFlow 2.x 与 CNN/RNN 架构
- [ ] 完成 2 个 Kaggle 竞赛（Bronze 奖牌）
- [ ] CIFAR-10 图像分类达到 85%+ 准确率
- [ ] IMDB 文本分类达到 88%+ 准确率

---

## 📚 子任务列表

### Week 1-2: 传统机器学习（14天）

#### Day 1-3: 监督学习基础
- [ ] **K近邻（KNN）**：距离度量/K值选择
- [ ] **朴素贝叶斯**：贝叶斯定理/拉普拉斯平滑
- [ ] **线性回归**：最小二乘法/梯度下降/正则化（L1/L2）
- [ ] **逻辑回归**：Sigmoid/交叉熵/多分类（Softmax）
- **实践**：从零实现 KNN 和逻辑回归，在 Iris 和 MNIST 上测试

#### Day 4-7: 决策树与集成学习
- [ ] **决策树**：信息增益/基尼系数/剪枝
- [ ] **随机森林**：Bagging/特征随机性
- [ ] **GBDT**：梯度提升原理
- [ ] **XGBoost**：二阶导数/正则化/并行化
- **项目**：泰坦尼克号生存预测（Kaggle，Top 20%）

#### Day 8-10: SVM 与无监督学习
- [ ] **SVM**：最大间隔/核技巧/软间隔
- [ ] **K-Means**：聚类/初始化策略
- [ ] **PCA**：降维/特征提取
- **实践**：用 SVM 做手写数字识别（准确率 >95%）

#### Day 11-14: 特征工程与模型评估 ⭐
- [ ] **特征工程**：
  - 数值特征：标准化/归一化/分箱/对数变换
  - 类别特征：One-Hot/Label Encoding/Target Encoding
  - 时间特征：年月日/周几/节假日
  - 特征交叉：多项式/组合特征
  - 特征选择：过滤法/包装法/嵌入法
- [ ] **模型评估**：
  - 混淆矩阵/准确率/精确率/召回率/F1
  - ROC 曲线与 AUC
  - 交叉验证：K-Fold/Stratified K-Fold
- [ ] **超参数调优**：网格搜索/随机搜索/贝叶斯优化
- **项目**：房价预测 Kaggle 竞赛（特征工程实战）

---

### Week 3: 神经网络基础（7天）

#### Day 15-16: 神经网络原理
- [ ] 感知机模型
- [ ] 激活函数：Sigmoid/Tanh/ReLU/LeakyReLU
- [ ] 前向传播（Forward Propagation）
- [ ] 损失函数：MSE/交叉熵
- [ ] 反向传播算法推导 ⭐⭐⭐
- **实践**：手写推导 2 层神经网络的反向传播公式

#### Day 17-19: 从零实现神经网络
- [ ] 用 Numpy 实现全连接层
- [ ] 实现常见激活函数及其导数
- [ ] 实现损失函数及其梯度
- [ ] 实现梯度下降优化器（SGD/Momentum/Adam）
- [ ] 搭建完整的训练流程
- **项目**：用纯 Numpy 实现神经网络，在 MNIST 上达到 95%+ 准确率

#### Day 20-21: TensorFlow 深入
- [ ] 张量操作进阶（广播/索引/切片）
- [ ] 自动微分（tf.GradientTape）
- [ ] 自定义层/损失函数/评估指标
- [ ] 模型子类化（Subclassing）
- [ ] 训练循环自定义
- [ ] Batch Normalization 原理与实现
- [ ] Dropout 正则化
- **实践**：自定义训练循环实现 MNIST 分类

---

### Week 4: 卷积神经网络（CNN）（7天）

#### Day 22-24: CNN 基础与经典架构
- [ ] **卷积操作原理**：卷积核/步长/填充/通道
- [ ] **池化层**：Max Pooling/Average Pooling
- [ ] **感受野**计算
- [ ] **经典架构**：
  - LeNet-5：MNIST 的开山之作
  - AlexNet：ImageNet 冠军
  - VGGNet：小卷积核堆叠
  - ResNet：残差连接 ⭐
- **实践**：实现 ResNet-18 架构

#### Day 25-28: CNN 进阶与应用
- [ ] **现代技术**：
  - 深度可分离卷积
  - 注意力机制（SENet/CBAM）
  - MobileNet/EfficientNet
- [ ] **迁移学习** ⭐：
  - 预训练模型（ImageNet 权重）
  - 特征提取 vs 微调
  - 冻结/解冻层策略
- [ ] **数据增强**：翻转/裁剪/颜色抖动/Mixup
- [ ] **学习率调度**：衰减/余弦退火/Warm-up
- **项目**：CIFAR-10 图像分类（准确率 >85%）

---

### Week 5: 循环神经网络（RNN）（7天）

#### Day 29-31: RNN 基础与 LSTM
- [ ] **RNN 原理**：时间步展开/BPTT
- [ ] **梯度消失与梯度爆炸** ⭐
- [ ] **LSTM**（长短期记忆网络）：
  - 遗忘门/输入门/输出门
  - 细胞状态（Cell State）
  - 为什么 LSTM 能缓解梯度消失
- [ ] **GRU**：更新门/重置门
- [ ] **双向 RNN**
- **实践**：用 Numpy 实现简单 RNN 和 LSTM

#### Day 32-35: 序列建模应用
- [ ] **词嵌入**：Word2Vec/GloVe
- [ ] **文本预处理**：分词/构建词表/填充
- [ ] **文本分类**：LSTM/双向 LSTM/堆叠 LSTM
- [ ] **序列到序列**（Seq2Seq）：
  - Encoder-Decoder 架构
  - 应用：机器翻译
- [ ] **注意力机制**入门：
  - Seq2Seq 的瓶颈问题
  - Bahdanau Attention
  - 注意力权重可视化
- **项目**：IMDB 情感分析（准确率 >88%）

---

### Week 6: 优化技术与验收（7天）

#### Day 36-38: 深度学习优化技巧
- [ ] **初始化策略**：Xavier/He 初始化
- [ ] **优化器对比**：SGD/Momentum/Adam/AdamW
- [ ] **正则化技术**：
  - L1/L2 正则化
  - Dropout/DropConnect
  - Early Stopping
  - 标签平滑（Label Smoothing）
- [ ] **调试技巧**：
  - 过拟合单个 batch（验证模型能力）
  - 学习曲线分析
  - 梯度流可视化
- **实践**：对比不同优化策略的效果

#### Day 39-42: 验收作业
- [ ] 完成客户流失预测（传统 ML）
- [ ] 完成 CIFAR-10 图像分类（CNN）
- [ ] 完成 IMDB 情感分析（RNN）
- [ ] 撰写完整的技术报告

---

## 📁 文件结构

> [查看完整项目文件结构汇总 →](../file_structure.md) | [查看核心代码示例 →](../code_examples.md)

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
│   │   ├── augmentation.py
│   │   ├── resnet_model.py
│   │   ├── train.py
│   │   ├── evaluate.py
│   │   ├── logs/                      # TensorBoard 日志
│   │   └── results.md
│   └── transfer_learning/
│       ├── feature_extraction.ipynb
│       ├── fine_tuning.ipynb
│       └── cats_vs_dogs/              # 猫狗分类
├── week5_rnn/                          # Week 5: RNN
│   ├── rnn_basics/
│   │   ├── rnn_from_scratch.py
│   │   ├── lstm_implementation.py
│   │   ├── gru_demo.py
│   │   └── bidirectional_rnn.py
│   ├── text_classification/
│   │   ├── word_embeddings.ipynb      # Word2Vec/GloVe
│   │   ├── imdb_sentiment/            # IMDB 项目
│   │   │   ├── preprocess.py
│   │   │   ├── lstm_model.py
│   │   │   ├── train.py
│   │   │   └── results.md
│   │   └── attention_demo.py
│   └── seq2seq/
│       ├── encoder_decoder.py
│       └── translation_simple.ipynb
├── week6_optimization/                 # Week 6: 优化与验收
│   ├── initialization_experiments.ipynb
│   ├── optimizer_comparison.ipynb
│   ├── regularization_techniques.ipynb
│   └── debugging_guide.md
├── final_exam/                         # 验收作业
│   ├── task1_customer_churn/          # 传统 ML：客户流失预测
│   │   ├── eda.ipynb
│   │   ├── feature_engineering.ipynb
│   │   ├── models/
│   │   │   ├── logistic_regression.py
│   │   │   ├── random_forest.py
│   │   │   ├── xgboost_model.py
│   │   │   └── comparison.ipynb
│   │   ├── tuning.ipynb
│   │   └── report.md
│   ├── task2_cifar10/                 # CNN：图像分类
│   │   ├── model.py
│   │   ├── train.py
│   │   ├── evaluate.py
│   │   └── results.md
│   ├── task3_imdb/                    # RNN：情感分析
│   │   ├── preprocess.py
│   │   ├── model.py
│   │   ├── train.py
│   │   └── results.md
│   └── final_report.md                # 综合报告
└── resources/
    ├── papers/                         # 经典论文
    ├── algorithm_cheatsheet.md         # 算法速查表
    ├── tensorflow_guide.md             # TensorFlow 指南
    └── datasets/
```

---

## 🎯 验收标准

### 1. 传统机器学习能力（30分）

**客户流失预测项目**：
- [ ] 完成 EDA 分析（至少 15 张图表）
- [ ] 特征工程（至少使用 10 种技巧）
- [ ] 训练 5 个模型：逻辑回归/决策树/随机森林/XGBoost/神经网络
- [ ] 超参数调优（性能提升 >3%）
- [ ] 模型 AUC >0.80

**评分**：
- 90-100分：AUC >0.85，特征工程出色，有业务洞察
- 80-89分：AUC >0.80，完成所有基本要求
- 70-79分：AUC >0.75
- <70分：不达标

---

### 2. 深度学习基础能力（40分）

**任务A：从零实现神经网络（15分）**
- [ ] 用纯 Numpy 实现完整的神经网络框架
- [ ] 在 MNIST 上达到 95%+ 准确率
- [ ] 代码清晰，有详细注释
- [ ] 能绘制训练曲线

**任务B：CIFAR-10 图像分类（15分）**
- [ ] 使用 ResNet 架构
- [ ] 应用数据增强和学习率调度
- [ ] 测试集准确率 >85%（优秀：>90%）
- [ ] 使用 TensorBoard 记录训练过程

**任务C：IMDB 情感分析（10分）**
- [ ] 使用双向 LSTM + Attention
- [ ] 使用预训练词嵌入（GloVe）
- [ ] 测试集准确率 >88%
- [ ] 可视化注意力权重

---

### 3. 综合报告（30分）

撰写完整的学习报告（3000-5000字），包含：
- [ ] **算法对比**：传统 ML vs 深度学习的优劣分析
- [ ] **项目总结**：三个项目的技术要点
- [ ] **踩坑记录**：遇到的问题及解决方案
- [ ] **性能优化**：如何调优模型
- [ ] **学习心得**：对机器学习/深度学习的理解

---

## 📖 推荐学习资源

### 书籍
- 《统计学习方法》（第2版）- 李航 ⭐
- 《机器学习》- 周志华（西瓜书）
- 《深度学习》- Ian Goodfellow（花书）
- 《动手学深度学习》- 李沐 ⭐

### 在线课程
- [吴恩达机器学习](https://www.coursera.org/learn/machine-learning)
- [吴恩达深度学习专项课程](https://www.coursera.org/specializations/deep-learning)
- [CS231n: 卷积神经网络](http://cs231n.stanford.edu/)
- [fast.ai](https://course.fast.ai/)

### 论文（必读）
- AlexNet: "ImageNet Classification with Deep CNNs" (2012)
- ResNet: "Deep Residual Learning" (2015) ⭐
- LSTM: "Long Short-Term Memory" (1997)
- Attention: "Neural Machine Translation by Jointly Learning to Align and Translate" (2014)

### 工具
- **Scikit-learn** - 传统机器学习
- **TensorFlow 2.x** / **Keras** - 深度学习主力
- **XGBoost** / **LightGBM** - 梯度提升
- **TensorBoard** - 训练可视化
- **Optuna** - 超参数调优

---

## 💡 学习建议

### 1. 学习路径
- **第1-2周**：传统 ML 打基础，理解特征工程的重要性
- **第3周**：神经网络原理，手动实现加深理解
- **第4周**：CNN 架构，重点是 ResNet 的残差连接
- **第5周**：RNN/LSTM，理解序列建模
- **第6周**：优化技巧，完成验收作业

### 2. 实践建议
- **先手动实现，再用框架**：理解原理后再用库
- **可视化是关键**：训练曲线/混淆矩阵/注意力权重
- **从简单到复杂**：先跑通简单模型，再优化
- **GPU 加速**：深度学习项目建议用云 GPU（AutoDL/Colab）

### 3. 传统 ML vs 深度学习

**传统 ML 的优势**：
- 数据量小时表现更好（<10万样本）
- 可解释性强
- 训练快，不需要 GPU
- 特征工程是关键

**深度学习的优势**：
- 大数据量时表现更好
- 自动特征学习
- 图像/语音/文本任务表现卓越
- 端到端训练

**如何选择**：
- 结构化数据（表格） → XGBoost/LightGBM
- 图像 → CNN
- 文本/序列 → RNN/LSTM（或 Transformer）
- 样本 <1万 → 传统 ML
- 样本 >10万 + GPU → 深度学习

### 4. 调参心法
1. **先跑通 Baseline**（最简单的模型）
2. **过拟合一次**（证明模型有学习能力）
3. **加正则化**（Dropout/数据增强/Early Stopping）
4. **调学习率**（最重要的超参数）
5. **调网络结构**（层数/宽度）

### 5. 常见错误
- ❌ 传统 ML 不做特征工程
- ❌ 深度学习不做数据归一化
- ❌ 忘记在验证时关闭 Dropout
- ❌ 学习率太大导致 loss 变 NaN
- ❌ 数据增强应用在验证集
- ❌ 过早停止训练

---

## 🚀 下一步

完成本阶段后，你应该：
- ✅ 掌握传统机器学习算法与深度学习基础
- ✅ 理解特征工程的重要性
- ✅ 掌握 TensorFlow/Keras 开发
- ✅ 掌握 CNN 和 RNN 架构
- ✅ 能独立完成 CV 和 NLP 基础任务
- ✅ 有 Kaggle 竞赛经验
- ✅ 有 3 个高质量项目

**准备好进入阶段4：NLP与Transformer了吗？** 🤖
