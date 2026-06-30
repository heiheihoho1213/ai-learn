# 阶段1：Python基础（3周）

## 📅 学习时间线
- **总时长**：3周（21天）
- **每日投入**：1.5小时
- **周末投入**：4小时

## 📖 前置学习内容

- bilibili 课程

## ✅ 量化目标
- [ ] 完成 100 道 LeetCode Easy 题目（Python实现）
- [ ] 独立完成 3 个数据分析项目（每个 >500 行代码）
- [ ] 处理过至少 10 万条真实数据

---

## 📚 子任务列表

### Week 1: Python 基础语法（7天）

#### Day 1-2: 数据类型与控制流
- [ ] 学习 list/dict/set/tuple 的操作
- [ ] 掌握 if/for/while/列表推导式
- [ ] 理解可变对象 vs 不可变对象
- **练习**：LeetCode Easy 10题（数组/字符串相关）

#### Day 3-4: 函数与面向对象
- [ ] 函数参数传递（位置/关键字/*args/**kwargs）
- [ ] 装饰器与闭包
- [ ] 类/继承/多态/魔术方法（__init__/__str__/__repr__）
- **练习**：LeetCode Easy 10题（哈希表/栈相关）

#### Day 5-7: 文件操作与模块
- [ ] 读写 CSV/JSON/TXT 文件
- [ ] with 语句与上下文管理器
- [ ] 模块导入与包管理（pip/虚拟环境）
- **练习**：LeetCode Easy 20题 + 写一个文件处理工具

---

### Week 2: Numpy 与 Pandas（7天）

#### Day 8-9: Numpy 基础
- [ ] ndarray 创建与索引切片
- [ ] 向量化运算（避免for循环）
- [ ] 广播机制（Broadcasting）
- [ ] 线性代数运算：矩阵乘法/转置/求逆
- **练习**：用 Numpy 实现 5 个矩阵操作函数

#### Day 10-12: Pandas 数据处理
- [ ] DataFrame/Series 创建与操作
- [ ] 数据清洗：处理缺失值/重复值/异常值
- [ ] 数据变换：merge/groupby/pivot/apply
- [ ] 时间序列处理（datetime/resample）
- **练习**：处理一个 5 万条的真实数据集（如泰坦尼克号数据）

#### Day 13-14: Pandas 高级技巧
- [ ] 大数据集优化（chunking/category类型/inplace）
- [ ] 多层索引（MultiIndex）
- [ ] 窗口函数（rolling/expanding）
- **项目启动**：电商用户行为分析（10万条数据）

---

### Week 3: 数据可视化与项目实战（7天）

#### Day 15-16: Matplotlib 与 Seaborn
- [ ] Matplotlib：折线图/柱状图/散点图/热力图
- [ ] Seaborn：分布图/箱线图/相关性矩阵
- [ ] 图表美化：配色/标注/图例/子图布局
- **练习**：为泰坦尼克号数据集生成 10 张探索性图表

#### Day 17-18: 项目1 - 电商用户行为分析
- [ ] 数据清洗与预处理
- [ ] 用户画像分析（RFM模型）
- [ ] 转化漏斗可视化
- **交付物**：完整的分析报告（含 10+ 图表）

#### Day 19: 项目2 - 股票数据可视化
- [ ] 爬取股票历史数据（或使用 yfinance 库）
- [ ] 计算技术指标（MA/MACD/RSI）
- [ ] 绘制交互式 K 线图（Plotly）
- **交付物**：可交互的股票分析看板

#### Day 20: 项目3 - 文本数据预处理
- [ ] 读取 1GB 文本数据（分块处理）
- [ ] 中文分词（jieba）
- [ ] 词频统计与词云图
- **交付物**：完整的文本预处理管道

#### Day 21: 验收作业
- [ ] 完成客服工单数据分析系统
- [ ] 撰写完整的分析报告

---

## 📁 文件结构

> [查看完整项目文件结构汇总 →](../file_structure.md)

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

---

## 🎯 验收标准

### 1. LeetCode 100 题
- [ ] 数组类：30题
- [ ] 字符串类：20题
- [ ] 哈希表类：15题
- [ ] 栈/队列类：15题
- [ ] 链表类：10题
- [ ] 其他类：10题

### 2. 三个数据分析项目

**项目1：电商用户行为分析**
- 数据量：10万条
- 代码量：>500行
- 图表数：>10张
- 必须包含：用户画像、RFM模型、转化漏斗

**项目2：股票数据可视化**
- 至少 1 只股票的 5 年数据
- 计算 3 种技术指标
- 交互式图表（Plotly）

**项目3：文本数据预处理**
- 数据量：>1GB
- 实现：分块读取、中文分词、词频统计
- 产出：词云图 + 统计报表

### 3. 验收作业：客服工单数据分析

**数据说明**：
- 5万条工单数据（CSV格式）
- 字段：工单ID、创建时间、类型、优先级、处理时长、满意度、客服ID

**要求**：
1. **数据清洗**（20分）
   - 处理缺失值（填充/删除）
   - 识别并处理异常值
   - 时间字段转换

2. **探索性分析（EDA）**（40分）
   - 各类型工单占比（饼图）
   - 处理时长分布（直方图/箱线图）
   - 满意度趋势（折线图）
   - 客服工作量分布（柱状图）
   - 处理时长 vs 满意度（散点图）

3. **相关性分析**（20分）
   - 哪些因素影响满意度？（相关性热力图）
   - 不同类型工单的处理时长差异（统计检验）

4. **代码质量**（20分）
   - 模块化设计（函数复用率 >70%）
   - 注释清晰
   - 变量命名规范

**评分标准**：
- 90-100分：优秀，所有要求都达到，且有额外洞察
- 80-89分：良好，完成所有基础要求
- 70-79分：及格，部分要求未完成或质量欠佳
- <70分：不及格，需重做

---

## 📖 推荐学习资源

### 书籍
- 《Python编程：从入门到实践》- Eric Matthes
- 《利用Python进行数据分析》（第3版）- Wes McKinney

### 在线课程
- [Python for Everybody](https://www.py4e.com/)
- [Kaggle Python Course](https://www.kaggle.com/learn/python)
- [DataCamp: Python Data Science Toolbox](https://www.datacamp.com/)

### 工具
- **Jupyter Notebook** - 交互式编程
- **VS Code** - 代码编辑器（推荐插件：Python/Pylance）
- **Anaconda** - Python 数据科学环境

### 数据集
- [Kaggle Datasets](https://www.kaggle.com/datasets)
- [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/index.php)
- [天池数据集](https://tianchi.aliyun.com/dataset)

---

## 💡 学习建议

1. **边学边练**：不要只看不写，每个知识点都要敲代码验证
2. **Debug 是最好的学习**：遇到报错不要慌，学会看错误信息
3. **参考官方文档**：Numpy/Pandas 官方文档是最权威的
4. **代码复用**：把常用的功能封装成函数，建立自己的工具库
5. **可视化先行**：数据分析前先画图看分布，能发现很多问题

---

## 🚀 下一步

完成本阶段后，你应该：
- ✅ 熟练使用 Python 处理数据
- ✅ 能独立完成数据清洗、分析、可视化
- ✅ 有 100+ 道算法题的积累
- ✅ 有 3 个可展示的数据分析项目

**准备好进入阶段2：数学基础了吗？** 📐
