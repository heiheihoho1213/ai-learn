# AI 学习路线图 - 核心代码示例

> 汇总各阶段的核心代码实现，便于快速参考和理解

---

## 目录

- [Stage 3: ML 与神经网络](#stage-3-ml-与神经网络)
- [Stage 4: NLP 与 Transformer](#stage-4-nlp-与-transformer)
- [Stage 5: LLM 应用开发](#stage-5-llm-应用开发)
- [Stage 6: AI 工程化](#stage-6-ai-工程化)
- [Stage 7: 多模态与前沿](#stage-7-多模态与前沿)

---

## Stage 3: ML 与神经网络

### 1. 扩散模型 - 前向加噪过程

```python
# 前向扩散过程（添加噪声）
def q_sample(x_0, t, noise):
    """
    x_0: 原始图像
    t: 时间步
    noise: 高斯噪声
    """
    sqrt_alphas_cumprod_t = extract(sqrt_alphas_cumprod, t, x_0.shape)
    sqrt_one_minus_alphas_cumprod_t = extract(sqrt_one_minus_alphas_cumprod, t, x_0.shape)
    return sqrt_alphas_cumprod_t * x_0 + sqrt_one_minus_alphas_cumprod_t * noise
```

[查看完整实现 →](stage3/README.md)

---

### 2. LoRA 层结构

```python
# LoRA 层结构
class LoRALayer(nn.Module):
    def __init__(self, in_dim, out_dim, rank=4):
        super().__init__()
        self.lora_A = nn.Parameter(torch.randn(in_dim, rank))   # 下投影
        self.lora_B = nn.Parameter(torch.zeros(rank, out_dim))  # 上投影
        self.scaling = 0.5  # 缩放因子
    
    def forward(self, x):
        # 原始权重 + LoRA 增量
        return x + (x @ self.lora_A @ self.lora_B) * self.scaling
```

[查看完整实现 →](stage3/README.md)

---

## Stage 4: NLP 与 Transformer

### 1. Self-Attention 实现

```python
import numpy as np

def self_attention(Q, K, V):
    """
    Q, K, V: (seq_len, d_k) 的矩阵
    返回: (seq_len, d_k) 的注意力输出
    """
    d_k = Q.shape[-1]
    
    # 计算注意力分数
    scores = Q @ K.T / np.sqrt(d_k)  # (seq_len, seq_len)
    
    # Softmax 归一化
    attention_weights = np.exp(scores) / np.exp(scores).sum(axis=-1, keepdims=True)
    
    # 加权求和
    output = attention_weights @ V  # (seq_len, d_k)
    
    return output, attention_weights
```

[查看完整实现 →](stage4/README.md)

---

### 2. Transformer Encoder Layer

```python
import torch
import torch.nn as nn

class TransformerEncoderLayer(nn.Module):
    def __init__(self, d_model, n_heads, d_ff, dropout=0.1):
        super().__init__()
        
        # Multi-Head Attention
        self.self_attn = nn.MultiheadAttention(d_model, n_heads, dropout=dropout)
        
        # Feed-Forward Network
        self.ffn = nn.Sequential(
            nn.Linear(d_model, d_ff),
            nn.ReLU(),
            nn.Dropout(dropout),
            nn.Linear(d_ff, d_model)
        )
        
        # Layer Normalization
        self.norm1 = nn.LayerNorm(d_model)
        self.norm2 = nn.LayerNorm(d_model)
        
        # Dropout
        self.dropout1 = nn.Dropout(dropout)
        self.dropout2 = nn.Dropout(dropout)
    
    def forward(self, x, mask=None):
        # Self-Attention + 残差连接
        attn_output, _ = self.self_attn(x, x, x, attn_mask=mask)
        x = x + self.dropout1(attn_output)
        x = self.norm1(x)
        
        # Feed-Forward + 残差连接
        ffn_output = self.ffn(x)
        x = x + self.dropout2(ffn_output)
        x = self.norm2(x)
        
        return x
```

[查看完整实现 →](stage4/README.md)

---

## Stage 5: LLM 应用开发

### 1. 简单 RAG 系统

```python
from langchain.document_loaders import PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain.embeddings import OpenAIEmbeddings
from langchain.vectorstores import Chroma
from langchain.chat_models import ChatOpenAI
from langchain.chains import RetrievalQA

# 1. 加载文档
loader = PyPDFLoader("company_handbook.pdf")
documents = loader.load()

# 2. 文本分割
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,      # 每块 1000 字符
    chunk_overlap=200     # 重叠 200 字符
)
chunks = text_splitter.split_documents(documents)

# 3. 向量化并存储
embeddings = OpenAIEmbeddings()
vectorstore = Chroma.from_documents(chunks, embeddings)

# 4. 创建 RAG 链
llm = ChatOpenAI(model="gpt-4", temperature=0)
qa_chain = RetrievalQA.from_chain_type(
    llm=llm,
    chain_type="stuff",
    retriever=vectorstore.as_retriever(search_kwargs={"k": 3})
)

# 5. 提问
query = "公司的年假政策是什么？"
answer = qa_chain.run(query)
print(answer)
```

[查看完整实现 →](stage5/README.md)

---

### 2. MCP Server 基础实现

```python
from mcp.server import Server, stdio_server
from mcp.types import Resource, Tool, TextContent

# 创建 MCP 服务器
app = Server("my-mcp-server")

# 1. 暴露 Resources（数据源）
@app.list_resources()
async def list_resources() -> list[Resource]:
    return [
        Resource(
            uri="file:///documents/readme.md",
            name="README",
            description="项目文档",
            mimeType="text/markdown"
        )
    ]

@app.read_resource()
async def read_resource(uri: str) -> str:
    # 读取文件内容
    with open(uri.replace("file://", ""), "r") as f:
        return f.read()

# 2. 暴露 Tools（函数调用）
@app.list_tools()
async def list_tools() -> list[Tool]:
    return [
        Tool(
            name="search_files",
            description="搜索文件",
            inputSchema={
                "type": "object",
                "properties": {
                    "query": {"type": "string", "description": "搜索关键词"}
                },
                "required": ["query"]
            }
        )
    ]

@app.call_tool()
async def call_tool(name: str, arguments: dict) -> list[TextContent]:
    if name == "search_files":
        query = arguments["query"]
        # 执行搜索逻辑
        results = search_in_directory(query)
        return [TextContent(type="text", text=f"找到 {len(results)} 个文件")]

# 3. 启动服务器
if __name__ == "__main__":
    stdio_server(app)
```

[查看完整实现 →](stage5/README.md)

---

### 3. LangGraph Agent

```python
from langgraph.graph import StateGraph, END
from langchain_core.messages import HumanMessage
from langchain_openai import ChatOpenAI
from typing import TypedDict, Annotated

# 1. 定义状态
class AgentState(TypedDict):
    messages: Annotated[list, "对话历史"]
    next_action: str

# 2. 创建图
workflow = StateGraph(AgentState)

# 3. 定义节点
def agent_node(state: AgentState):
    """Agent 决策节点"""
    llm = ChatOpenAI(model="gpt-4")
    response = llm.invoke(state["messages"])
    
    # 判断是否需要调用工具
    if "search" in response.content.lower():
        return {"messages": state["messages"] + [response], "next_action": "search"}
    else:
        return {"messages": state["messages"] + [response], "next_action": "end"}

def search_node(state: AgentState):
    """搜索工具节点"""
    # 执行搜索
    results = "搜索结果：..."
    return {"messages": state["messages"] + [HumanMessage(content=results)], "next_action": "agent"}

# 4. 添加节点
workflow.add_node("agent", agent_node)
workflow.add_node("search", search_node)

# 5. 定义边（流程）
workflow.set_entry_point("agent")

def route_decision(state: AgentState):
    if state["next_action"] == "search":
        return "search"
    elif state["next_action"] == "agent":
        return "agent"
    else:
        return END

workflow.add_conditional_edges("agent", route_decision)
workflow.add_conditional_edges("search", route_decision)

# 6. 编译并运行
app = workflow.compile()

# 运行 Agent
result = app.invoke({
    "messages": [HumanMessage(content="帮我搜索最新的 AI 论文")],
    "next_action": "agent"
})
```

[查看完整实现 →](stage5/README.md)

---

### 4. Skill 基类实现

```python
from abc import ABC, abstractmethod
from typing import Any, Dict

class BaseSkill(ABC):
    """Skill 基类"""
    
    def __init__(self, name: str, description: str):
        self.name = name
        self.description = description
        self.tools = []  # 该 Skill 依赖的工具
    
    @abstractmethod
    async def execute(self, context: Dict[str, Any]) -> Dict[str, Any]:
        """
        执行 Skill 的核心逻辑
        
        Args:
            context: 输入上下文（包含任务参数、历史记录等）
        
        Returns:
            执行结果字典
        """
        pass
    
    def validate_input(self, context: Dict[str, Any]) -> bool:
        """验证输入是否合法"""
        return True
    
    def get_required_tools(self) -> list[str]:
        """返回该 Skill 需要的工具列表"""
        return self.tools


# 示例：数据分析 Skill
class DataAnalysisSkill(BaseSkill):
    def __init__(self):
        super().__init__(
            name="data_analysis",
            description="对结构化数据进行统计分析"
        )
        self.tools = ["pandas", "matplotlib"]
    
    async def execute(self, context: Dict[str, Any]) -> Dict[str, Any]:
        import pandas as pd
        
        # 获取输入数据
        data_path = context.get("data_path")
        df = pd.read_csv(data_path)
        
        # 执行分析
        summary = df.describe().to_dict()
        missing_values = df.isnull().sum().to_dict()
        
        return {
            "summary": summary,
            "missing_values": missing_values,
            "row_count": len(df)
        }
```

[查看完整实现 →](stage5/README.md)

---

## Stage 6: AI 工程化

### 1. FastAPI 模型部署

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import torch
from transformers import AutoTokenizer, AutoModelForSequenceClassification

# 初始化 FastAPI
app = FastAPI(title="情感分析 API")

# 加载模型（启动时加载一次）
model_name = "bert-base-chinese"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForSequenceClassification.from_pretrained(model_name)
model.eval()  # 推理模式

# 定义请求/响应模型
class TextInput(BaseModel):
    text: str

class PredictionOutput(BaseModel):
    label: str
    confidence: float

@app.post("/predict", response_model=PredictionOutput)
async def predict(input_data: TextInput):
    """
    情感分析接口
    """
    try:
        # 1. Tokenize
        inputs = tokenizer(
            input_data.text,
            return_tensors="pt",
            truncation=True,
            max_length=512
        )
        
        # 2. 推理
        with torch.no_grad():
            outputs = model(**inputs)
            logits = outputs.logits
            probs = torch.softmax(logits, dim=-1)
        
        # 3. 解析结果
        predicted_class = torch.argmax(probs, dim=-1).item()
        confidence = probs[0][predicted_class].item()
        
        label_map = {0: "负面", 1: "正面"}
        
        return PredictionOutput(
            label=label_map[predicted_class],
            confidence=round(confidence, 4)
        )
    
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.get("/health")
async def health_check():
    """健康检查"""
    return {"status": "healthy"}
```

[查看完整实现 →](stage6/README.md)

---

### 2. Kubernetes Deployment 配置

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ai-model-service
  labels:
    app: ai-model
spec:
  replicas: 3  # 3 个副本
  selector:
    matchLabels:
      app: ai-model
  template:
    metadata:
      labels:
        app: ai-model
    spec:
      containers:
      - name: model-server
        image: myregistry/ai-model:v1.0
        ports:
        - containerPort: 8000
        env:
        - name: MODEL_PATH
          value: "/models/bert-base-chinese"
        resources:
          requests:
            memory: "2Gi"
            cpu: "1"
          limits:
            memory: "4Gi"
            cpu: "2"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 5
---
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: ai-model-service
spec:
  selector:
    app: ai-model
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8000
  type: LoadBalancer
---
# hpa.yaml（自动扩缩容）
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: ai-model-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: ai-model-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

[查看完整实现 →](stage6/README.md)

---

### 3. MLflow 模型追踪

```python
import mlflow
import mlflow.pytorch
import torch
import torch.nn as nn
from torch.utils.data import DataLoader

# 1. 设置实验
mlflow.set_experiment("sentiment_analysis")

# 2. 开始训练 Run
with mlflow.start_run(run_name="bert_finetuning_v1"):
    
    # 记录超参数
    mlflow.log_params({
        "model": "bert-base-chinese",
        "learning_rate": 2e-5,
        "batch_size": 32,
        "epochs": 3,
        "max_length": 128
    })
    
    # 训练模型
    model = BertForSequenceClassification.from_pretrained("bert-base-chinese")
    optimizer = torch.optim.AdamW(model.parameters(), lr=2e-5)
    
    for epoch in range(3):
        for batch in train_loader:
            # 前向传播
            outputs = model(**batch)
            loss = outputs.loss
            
            # 反向传播
            loss.backward()
            optimizer.step()
            optimizer.zero_grad()
            
            # 记录指标
            mlflow.log_metric("train_loss", loss.item(), step=global_step)
        
        # 验证集评估
        accuracy = evaluate(model, val_loader)
        mlflow.log_metric("val_accuracy", accuracy, step=epoch)
    
    # 保存模型
    mlflow.pytorch.log_model(model, "model")
    
    # 记录最终指标
    final_accuracy = evaluate(model, test_loader)
    mlflow.log_metric("test_accuracy", final_accuracy)
    
    # 保存训练曲线图
    plot_training_curve()
    mlflow.log_artifact("training_curve.png")
```

[查看完整实现 →](stage6/README.md)

---

## Stage 7: 多模态与前沿

### 1. Stable Diffusion 图像生成

```python
from diffusers import StableDiffusionPipeline
import torch

# 加载模型
pipe = StableDiffusionPipeline.from_pretrained(
    "runwayml/stable-diffusion-v1-5",
    torch_dtype=torch.float16
).to("cuda")

# 生成图像
image = pipe(
    prompt="a photo of an astronaut riding a horse on mars",
    negative_prompt="blurry, low quality, distorted",
    num_inference_steps=50,
    guidance_scale=7.5,
    height=512,
    width=512
).images[0]

image.save("astronaut.png")
```

[查看完整实现 →](stage7/README.md)

---

### 2. ControlNet 精确控制

```python
from diffusers import StableDiffusionControlNetPipeline, ControlNetModel
import torch
import cv2
from PIL import Image

# 1. 加载 ControlNet（边缘检测）
controlnet = ControlNetModel.from_pretrained("lllyasviel/sd-controlnet-canny")
pipe = StableDiffusionControlNetPipeline.from_pretrained(
    "runwayml/stable-diffusion-v1-5",
    controlnet=controlnet,
    torch_dtype=torch.float16
).to("cuda")

# 2. 生成边缘图（Canny）
input_image = Image.open("house.jpg")
image_np = np.array(input_image)
edges = cv2.Canny(image_np, 100, 200)
control_image = Image.fromarray(edges)

# 3. 控制生成
output = pipe(
    prompt="a modern house, architectural photography, 8K, highly detailed",
    image=control_image,
    num_inference_steps=20,
    guidance_scale=7.5
).images[0]

output.save("generated_house.png")
```

[查看完整实现 →](stage7/README.md)

---

### 3. CLIP 图像检索

```python
import torch
from transformers import CLIPProcessor, CLIPModel
from PIL import Image
import numpy as np
import faiss

# 1. 加载 CLIP 模型
model = CLIPModel.from_pretrained("openai/clip-vit-large-patch14")
processor = CLIPProcessor.from_pretrained("openai/clip-vit-large-patch14")

# 2. 提取图像特征
def extract_image_features(image_paths):
    """批量提取图像特征"""
    features = []
    for path in image_paths:
        image = Image.open(path)
        inputs = processor(images=image, return_tensors="pt")
        
        with torch.no_grad():
            image_features = model.get_image_features(**inputs)
            # L2 归一化
            image_features = image_features / image_features.norm(dim=-1, keepdim=True)
        
        features.append(image_features.cpu().numpy())
    
    return np.vstack(features)

# 3. 构建 FAISS 索引
image_paths = ["img1.jpg", "img2.jpg", ...]  # 10000 张图
features = extract_image_features(image_paths)

dimension = features.shape[1]  # 768 维
index = faiss.IndexFlatIP(dimension)  # 内积检索（余弦相似度）
index.add(features)

# 4. 以图搜图
def search_similar_images(query_image_path, top_k=10):
    """查询相似图像"""
    query_features = extract_image_features([query_image_path])
    
    # 检索 Top-K
    distances, indices = index.search(query_features, top_k)
    
    results = []
    for i, (dist, idx) in enumerate(zip(distances[0], indices[0])):
        results.append({
            "rank": i + 1,
            "image_path": image_paths[idx],
            "similarity": float(dist)
        })
    
    return results

# 使用示例
results = search_similar_images("query.jpg", top_k=10)
for r in results:
    print(f"#{r['rank']}: {r['image_path']} (相似度: {r['similarity']:.4f})")
```

[查看完整实现 →](stage7/README.md)

---

### 4. LLaVA 多模态问答

```python
from llava.model.builder import load_pretrained_model
from llava.mm_utils import get_model_name_from_path, process_images, tokenizer_image_token
from PIL import Image

# 1. 加载 LLaVA 模型
model_path = "liuhaotian/llava-v1.5-7b"
tokenizer, model, image_processor, context_len = load_pretrained_model(
    model_path=model_path,
    model_base=None,
    model_name=get_model_name_from_path(model_path)
)

# 2. 图像问答
def ask_about_image(image_path, question):
    """
    对图像提问
    """
    # 加载图像
    image = Image.open(image_path).convert("RGB")
    image_tensor = process_images([image], image_processor, model.config)
    image_tensor = image_tensor.to(model.device, dtype=torch.float16)
    
    # 构造提示词
    prompt = f"USER: <image>\n{question}\nASSISTANT:"
    input_ids = tokenizer_image_token(prompt, tokenizer, return_tensors='pt')
    input_ids = input_ids.to(model.device)
    
    # 生成回答
    with torch.inference_mode():
        output_ids = model.generate(
            input_ids,
            images=image_tensor,
            max_new_tokens=512,
            use_cache=True
        )
    
    answer = tokenizer.decode(output_ids[0], skip_special_tokens=True)
    return answer.split("ASSISTANT:")[-1].strip()

# 使用示例
image_path = "product.jpg"
questions = [
    "What is this product?",
    "What color is it?",
    "Describe the product in detail."
]

for q in questions:
    answer = ask_about_image(image_path, q)
    print(f"Q: {q}")
    print(f"A: {answer}\n")
```

[查看完整实现 →](stage7/README.md)

---

## 📌 使用说明

### 代码运行环境

所有代码示例基于以下环境：
- Python 3.9+
- PyTorch 2.0+
- TensorFlow 2.13+ (部分示例)
- CUDA 11.8+ (GPU 加速)

### 依赖安装

```bash
# 基础依赖
pip install torch transformers diffusers langchain openai

# RAG 相关
pip install chromadb faiss-cpu sentence-transformers

# 多模态
pip install Pillow opencv-python

# 工程化
pip install fastapi uvicorn mlflow kubernetes
```

### 完整代码位置

每段代码示例都链接回对应 Stage 的 README，查看完整上下文和项目结构。

---

## 📊 代码统计

| 阶段 | 代码示例数 | 主要语言 | 难度 |
|------|-----------|---------|------|
| Stage 3 | 2 | Python | ⭐⭐⭐ |
| Stage 4 | 2 | Python | ⭐⭐⭐⭐ |
| Stage 5 | 4 | Python | ⭐⭐⭐⭐⭐ |
| Stage 6 | 3 | Python + YAML | ⭐⭐⭐⭐ |
| Stage 7 | 4 | Python | ⭐⭐⭐⭐ |

**总计 15 个核心代码示例**，覆盖从基础实现到生产部署的完整流程。

---

*最后更新：2026/06/30*
