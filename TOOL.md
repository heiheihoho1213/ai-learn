# AI 学习常用工具

> 整理学习路线中常用的开发工具、平台和资源

---

## 🔧 开发环境

### Python 环境管理
- [Anaconda](https://www.anaconda.com/) - 数据科学全家桶，包含 Jupyter
- [Miniconda](https://docs.conda.io/en/latest/miniconda.html) - 轻量版 Conda
- [pyenv](https://github.com/pyenv/pyenv) - Python 版本管理

### IDE / 编辑器
- [VS Code](https://code.visualstudio.com/) + [Python Extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python) - 轻量级，插件丰富
- [PyCharm](https://www.jetbrains.com/pycharm/) - 专业 Python IDE
- [Jupyter Lab](https://jupyter.org/) - 数据分析必备
- [Cursor](https://cursor.sh/) - AI 辅助编程 IDE

---

## 🎨 零代码 AI 平台（Stage 5）

### 国内平台
- [Dify](https://dify.ai/zh) - 开源 LLM 应用开发平台
- [Coze](https://www.coze.cn/) - 字节跳动 AI Bot 搭建平台
- [FastGPT](https://fastgpt.in/) - 知识库问答系统

### 国际平台
- [Flowise](https://flowiseai.com/) - 可视化 LLM 应用搭建
- [LangFlow](https://www.langflow.org/) - LangChain 可视化编排

---

## 🧠 模型训练与部署

### 云 GPU 平台
- [AutoDL](https://www.autodl.com/) - 国内最便宜（2元/小时 RTX 4090）
- [Google Colab](https://colab.research.google.com/) - 免费 T4 GPU
- [Kaggle Notebooks](https://www.kaggle.com/code) - 免费 P100 GPU，每周 30h
- [Paperspace Gradient](https://www.paperspace.com/) - 按需付费
- [RunPod](https://www.runpod.io/) - 低价 GPU 租赁

### 模型微调工具
- [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory) - 一键微调 LLM（LoRA/QLoRA）
- [Axolotl](https://github.com/OpenAccess-AI-Collective/axolotl) - LLM 微调工具
- [Unsloth](https://github.com/unslothai/unsloth) - 2倍速微调，节省显存

### 模型部署
- [vLLM](https://github.com/vllm-project/vllm) - 高性能 LLM 推理引擎
- [Ollama](https://ollama.com/) - 本地运行 LLM（类 Docker）
- [LM Studio](https://lmstudio.ai/) - 本地 LLM 图形界面
- [Text Generation WebUI](https://github.com/oobabooga/text-generation-webui) - Gradio 界面

---

## 🖼️ 图像生成工具（Stage 7）

### 图形界面
- [AUTOMATIC1111 WebUI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) - 最流行的 SD 界面
- [ComfyUI](https://github.com/comfyanonymous/ComfyUI) - 节点式工作流
- [Fooocus](https://github.com/lllyasviel/Fooocus) - 简化版 SD，开箱即用

### 训练工具
- [Kohya's GUI](https://github.com/bmaltais/kohya_ss) - LoRA 训练图形界面
- [sd-scripts](https://github.com/kohya-ss/sd-scripts) - LoRA 训练脚本

### 在线服务
- [Midjourney](https://www.midjourney.com/) - 付费，质量最高
- [Stable Diffusion Online](https://stablediffusionweb.com/) - 免费在线版
- [Leonardo.ai](https://leonardo.ai/) - 免费额度，游戏风格强

---

## 📊 实验管理与 MLOps（Stage 6）

### 实验追踪
- [MLflow](https://mlflow.org/) - 开源实验管理
- [Weights & Biases](https://wandb.ai/) - 免费版够用
- [TensorBoard](https://www.tensorflow.org/tensorboard) - TensorFlow 自带

### 数据版本管理
- [DVC](https://dvc.org/) - 数据版本控制（类 Git）
- [Pachyderm](https://www.pachyderm.com/) - 数据管道管理

### 容器化
- [Docker](https://www.docker.com/) - 必备
- [Kubernetes](https://kubernetes.io/) - 容器编排

---

## 💾 向量数据库（Stage 5 RAG）

### 开源
- [Chroma](https://www.trychroma.com/) - 最简单，适合原型
- [FAISS](https://github.com/facebookresearch/faiss) - Meta 出品，性能强
- [Milvus](https://milvus.io/) - 企业级，功能全
- [Qdrant](https://qdrant.tech/) - Rust 实现，速度快

### 云服务
- [Pinecone](https://www.pinecone.io/) - 托管服务，免费 1GB
- [Weaviate Cloud](https://weaviate.io/developers/weaviate/installation/weaviate-cloud-services) - 托管方案

---

## 🔍 学习资源平台

### 数据集
- [Kaggle Datasets](https://www.kaggle.com/datasets) - 10万+ 数据集
- [Hugging Face Datasets](https://huggingface.co/datasets) - NLP/CV 数据集
- [UCI Machine Learning Repository](https://archive.ics.uci.edu/) - 经典 ML 数据集

### 模型库
- [Hugging Face Models](https://huggingface.co/models) - 开源模型中心
- [ModelScope](https://modelscope.cn/) - 阿里魔搭社区（国内镜像快）
- [Civitai](https://civitai.com/) - Stable Diffusion 模型/LoRA 分享

### 论文与代码
- [Papers with Code](https://paperswithcode.com/) - 论文+代码实现
- [arXiv](https://arxiv.org/) - 预印本论文库
- [Hugging Face Papers](https://huggingface.co/papers) - 每日精选论文

### 在线课程
- [Fast.ai](https://www.fast.ai/) - 实战导向的深度学习课程（免费）
- [李宏毅机器学习](https://speech.ee.ntu.edu.tw/~hylee/ml/2023-spring.php) - 中文，讲得好
- [吴恩达 Deeplearning.ai](https://www.deeplearning.ai/) - 系统性强
- [Coursera ML Specialization](https://www.coursera.org/specializations/machine-learning-introduction) - 经典入门

---

## 🎯 竞赛与实践

### 数据科学竞赛
- [Kaggle Competitions](https://www.kaggle.com/competitions) - 全球最大
- [天池](https://tianchi.aliyun.com/competition/) - 阿里云竞赛平台
- [和鲸](https://www.kesci.com/) - 国内数据科学社区

### 算法练习
- [LeetCode](https://leetcode.com/) - 算法题（Stage 1）
- [HackerRank](https://www.hackerrank.com/) - 算法+AI题库
- [Exercism](https://exercism.org/) - 代码练习+导师点评

---

## 📱 AI 辅助工具

### 编程助手
- [GitHub Copilot](https://github.com/features/copilot) - 代码补全（付费）
- [Cursor](https://cursor.sh/) - AI 编辑器
- [Codeium](https://codeium.com/) - 免费 Copilot 替代

### Prompt 工具
- [PromptPerfect](https://promptperfect.jina.ai/) - 提示词优化
- [FlowGPT](https://flowgpt.com/) - 提示词社区
- [PromptHero](https://prompthero.com/) - AI 绘画提示词库

### 文档/笔记
- [Notion AI](https://www.notion.so/product/ai) - 笔记+AI 助手
- [Obsidian](https://obsidian.md/) + [Text Generator Plugin](https://github.com/nhaouari/obsidian-textgenerator-plugin) - 本地知识库

---

## 🔗 社区与参考资源

### 开发规范与技巧
- [Andrej Karpathy Skills](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md) - 通用 AI 开发规范（黄金标准）
- [SkillHub](https://skillhub.cn/skills?category=ai-intelligence&sortBy=score) - AI Skill 分享社区

### 技术社区
- [Hugging Face Forums](https://discuss.huggingface.co/) - NLP 社区
- [r/MachineLearning](https://www.reddit.com/r/MachineLearning/) - Reddit ML 板块
- [AI 研习社](https://ai.yanxishe.com/) - 中文技术社区
- [即刻 AIGC 圈子](https://okjike.com/) - 中文 AI 讨论

### Newsletter 订阅
- [The Batch](https://www.deeplearning.ai/the-batch/) - Andrew Ng 每周 AI 新闻
- [ImportAI](https://jack-clark.net/) - Jack Clark 的 AI 周报
- [AI Breakfast](https://aibreakfast.beehiiv.com/) - 每日 AI 动态

---

## 💡 使用建议

### 新手必备（Stage 0-2）
- VS Code + Python Extension
- Jupyter Lab
- Google Colab（免费 GPU）
- LeetCode（编程练习）

### 进阶开发（Stage 3-5）
- AutoDL（便宜的云 GPU）
- MLflow（实验管理）
- LLaMA-Factory（微调工具）
- Chroma/FAISS（向量数据库）

### 工程部署（Stage 6-7）
- Docker + Kubernetes
- vLLM（LLM 推理）
- Ollama（本地部署）
- Weights & Biases（生产监控）

---

*最后更新：2026/06/30*
