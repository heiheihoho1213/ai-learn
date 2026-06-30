# 阶段6：AI工程化（6周）

> 从实验室到生产环境，打造可靠的 AI 系统

## 📖 前置学习资料

### 必读文档
- [MLOps 原则与实践](https://ml-ops.org/)
- [TensorFlow Serving 文档](https://www.tensorflow.org/tfx/guide/serving)
- [ONNX Runtime 文档](https://onnxruntime.ai/docs/)
- [Docker 官方教程](https://docs.docker.com/get-started/)
- [Kubernetes 基础](https://kubernetes.io/zh-cn/docs/tutorials/kubernetes-basics/)

### 推荐视频
- [Docker 从入门到实践](https://www.bilibili.com/video/BV1s54y1n7Ev/)
- [Kubernetes 入门教程](https://www.bilibili.com/video/BV1Tg411P7EB/)
- [MLOps 实战](https://www.bilibili.com/video/BV1g64y1B7m7/)

---

## 📅 学习时间线
- **总时长**：6周（42天）
- **每日投入**：2小时
- **周末投入**：4小时

## ✅ 量化目标
- [ ] 掌握模型部署的 3 种方式（API/Docker/K8s）
- [ ] 完成模型优化（量化/剪枝/蒸馏）使推理速度提升 3 倍
- [ ] 搭建完整的 MLOps 流程（训练/评估/部署/监控）
- [ ] 部署 1 个高可用 AI 服务（支持 1000+ QPS）
- [ ] 实现模型版本管理与 A/B 测试

---

## 📚 子任务列表

### Week 1: 模型部署基础（7天）

#### Day 1-2: 本地部署
- [ ] **Flask API 部署**：
  - 创建简单的预测 API
  - 请求/响应格式设计
  - 错误处理
- [ ] **FastAPI 部署**：
  - 异步处理
  - 自动生成文档（Swagger）
  - 数据验证（Pydantic）
- [ ] **Gradio/Streamlit**：
  - 快速搭建 Demo
  - 交互式界面
- **实践**：部署一个图像分类模型（ResNet）

#### Day 3-4: Docker 容器化
- [ ] **Docker 基础**：
  - Dockerfile 编写
  - 镜像构建与推送
  - 容器运行与管理
- [ ] **模型容器化**：
  - 多阶段构建（减小镜像大小）
  - 依赖管理
  - 环境变量配置
- [ ] **Docker Compose**：
  - 多服务编排
  - 网络配置
- **实践**：将 AI 应用打包成 Docker 镜像

#### Day 5-7: 模型服务框架
- [ ] **TensorFlow Serving**：
  - 模型导出（SavedModel）
  - RESTful/gRPC API
  - 批处理优化
- [ ] **TorchServe**：
  - MAR 文件打包
  - 自定义 Handler
  - 指标监控
- [ ] **Triton Inference Server**：
  - 多框架支持（TF/PyTorch/ONNX）
  - 动态批处理
  - 模型集成（Ensemble）
- **项目1**：用 Triton 部署多模型服务

---

### Week 2: 模型优化（7天）

#### Day 8-10: 模型量化
- [ ] **量化基础**：
  - FP32 → FP16 → INT8
  - 量化感知训练（QAT）vs 训练后量化（PTQ）
- [ ] **TensorFlow Lite**：
  - 模型转换
  - 量化配置
  - 移动端部署
- [ ] **ONNX 量化**：
  - 动态量化
  - 静态量化
- [ ] **实践**：
  - 对 BERT 模型进行 INT8 量化
  - 速度提升 2-3 倍，精度损失 <1%

#### Day 11-13: 模型压缩
- [ ] **剪枝（Pruning）**：
  - 结构化剪枝 vs 非结构化剪枝
  - 幅度剪枝
  - 迭代剪枝
- [ ] **知识蒸馏（Distillation）**：
  - Teacher-Student 架构
  - 蒸馏损失函数
  - DistilBERT 原理
- [ ] **实践**：
  - 将 BERT-base 蒸馏为 6 层模型
  - 参数减少 40%，速度提升 2 倍

#### Day 14: 推理加速
- [ ] **ONNX Runtime**：
  - 模型转换（PyTorch/TF → ONNX）
  - 图优化
  - 性能对比
- [ ] **TensorRT**：
  - NVIDIA GPU 加速
  - FP16/INT8 推理
  - 动态 Shape
- [ ] **OpenVINO**：
  - Intel CPU 优化
  - 模型转换
- **项目2**：推理性能对比报告

---

### Week 3: 云原生部署（7天）

#### Day 15-17: Kubernetes 基础
- [ ] **K8s 核心概念**：
  - Pod/Deployment/Service
  - ConfigMap/Secret
  - Ingress/LoadBalancer
- [ ] **部署第一个应用**：
  - 编写 YAML 配置
  - kubectl 命令
  - 服务暴露
- [ ] **自动扩缩容**：
  - HPA（水平扩缩容）
  - VPA（垂直扩缩容）
  - 基于 QPS/CPU/内存扩缩

#### Day 18-20: AI 服务部署
- [ ] **Helm Charts**：
  - 模板化配置
  - 版本管理
  - 依赖管理
- [ ] **KServe**：
  - 模型服务部署
  - 自动扩缩容
  - 金丝雀发布
- [ ] **Seldon Core**：
  - 多框架支持
  - A/B 测试
  - 流量分割
- **项目3**：在 K8s 上部署高可用 AI 服务

#### Day 21: GPU 资源管理
- [ ] **NVIDIA GPU Operator**
- [ ] **GPU 共享与隔离**
- [ ] **成本优化策略**
- **实践**：多模型共享 GPU

---

### Week 4: MLOps 流程（7天）

#### Day 22-24: 实验管理
- [ ] **MLflow**：
  - 实验跟踪（Tracking）
  - 模型注册（Registry）
  - 模型部署（Deployment）
- [ ] **Weights & Biases**：
  - 实验对比
  - 超参数优化
  - 报告生成
- [ ] **TensorBoard**：
  - 训练可视化
  - 嵌入可视化
  - 模型图
- **实践**：管理 100 个实验

#### Day 25-27: CI/CD for ML
- [ ] **Git 工作流**：
  - 代码版本管理
  - 分支策略
  - Code Review
- [ ] **GitHub Actions / GitLab CI**：
  - 自动化测试
  - 自动化训练
  - 自动化部署
- [ ] **数据版本管理**：
  - DVC（Data Version Control）
  - 数据集版本化
  - 数据血缘追踪
- **项目4**：搭建 ML CI/CD 流水线

#### Day 28: 模型监控
- [ ] **性能监控**：
  - 延迟/吞吐量/错误率
  - Prometheus + Grafana
- [ ] **数据漂移检测**：
  - 输入分布监控
  - 预测分布监控
  - 告警机制
- [ ] **模型降级策略**：
  - 缓存策略
  - 规则兜底
  - 模型回滚

---

### Week 5: 系统优化（7天）

#### Day 29-31: 性能优化
- [ ] **批处理（Batching）**：
  - 动态批处理
  - 批量大小优化
  - 超时控制
- [ ] **缓存策略**：
  - Redis 缓存
  - 缓存失效策略
  - 缓存预热
- [ ] **异步处理**：
  - 消息队列（RabbitMQ/Kafka）
  - 任务队列（Celery）
  - 回调机制
- **实践**：将响应时间从 1s 降到 100ms

#### Day 32-34: 高可用架构
- [ ] **负载均衡**：
  - Nginx/HAProxy
  - 负载均衡算法
  - 健康检查
- [ ] **限流与熔断**：
  - 令牌桶/漏桶算法
  - 熔断器模式
  - 降级策略
- [ ] **故障恢复**：
  - 自动重试
  - 超时控制
  - 优雅降级
- **项目5**：搭建高可用 AI 系统（99.9% SLA）

#### Day 35: 成本优化
- [ ] **资源优化**：
  - CPU vs GPU 选择
  - Spot Instance 使用
  - 弹性伸缩策略
- [ ] **模型优化**：
  - 小模型优先
  - 模型缓存
  - 批量推理
- [ ] **冷启动优化**：
  - 模型预加载
  - Serverless 优化

---

### Week 6: 综合项目（7天）

#### Day 36-42: 验收作业
- [ ] 搭建完整的 AI 服务系统
- [ ] 实现 MLOps 全流程
- [ ] 性能测试与优化
- [ ] 撰写完整技术文档

---

## 📁 文件结构

> [查看完整项目文件结构汇总 →](../file_structure.md) | [查看核心代码示例 →](../code_examples.md)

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
│       └── report.md                   # 技术报告
└── resources/
    ├── k8s_templates/
    ├── docker_templates/
    └── scripts/
```

---

## 🎯 验收标准

### 1. 模型部署能力（25分）

**任务A：Docker 容器化（10分）**
- [ ] 将 AI 模型打包成 Docker 镜像
- [ ] 镜像大小 <500MB
- [ ] 启动时间 <10s
- [ ] 支持多平台（amd64/arm64）

**任务B：Kubernetes 部署（15分）**
- [ ] 编写完整的 K8s 配置（Deployment/Service/Ingress/HPA）
- [ ] 实现自动扩缩容（CPU >70% 时扩容）
- [ ] 配置健康检查（Liveness/Readiness）
- [ ] 实现滚动更新（零停机部署）
- [ ] 支持 100+ QPS

---

### 2. 模型优化能力（25分）

**量化优化（10分）**：
- [ ] 对 BERT 模型进行 INT8 量化
- [ ] 推理速度提升 >2 倍
- [ ] 准确率损失 <1%
- [ ] 模型大小减少 >50%

**推理加速（15分）**：
- [ ] 使用 ONNX Runtime 或 TensorRT
- [ ] 对比原始模型与优化后模型
- [ ] 提供详细的性能测试报告
- [ ] 单次推理延迟 <100ms（批处理 <50ms）

---

### 3. MLOps 流程（25分）

**实验管理（10分）**：
- [ ] 使用 MLflow 或 W&B 管理实验
- [ ] 记录至少 20 个实验
- [ ] 实现模型注册与版本管理
- [ ] 可视化对比不同版本

**CI/CD（15分）**：
- [ ] 搭建完整的 CI/CD 流水线
- [ ] 自动化测试（单元测试/集成测试）
- [ ] 自动化训练（代码提交触发训练）
- [ ] 自动化部署（模型通过测试后自动部署）
- [ ] 实现数据版本管理（DVC）

---

### 4. 验收作业：高可用 AI 推荐系统（25分）

**背景**：
- 某电商平台的商品推荐系统
- 日活 100 万用户
- 需要实时推荐（<100ms）

**系统要求**：

1. **模型服务（10分）**
   - [ ] 部署推荐模型（协同过滤/深度学习）
   - [ ] 支持 1000+ QPS
   - [ ] P99 延迟 <100ms
   - [ ] 准确率 >80%

2. **高可用架构（8分）**
   - [ ] 负载均衡（至少 3 个副本）
   - [ ] 自动扩缩容（根据 QPS）
   - [ ] 健康检查与自动恢复
   - [ ] 限流与熔断
   - [ ] 系统可用性 >99.9%

3. **MLOps 流程（7分）**
   - [ ] 实验跟踪（MLflow/W&B）
   - [ ] 模型版本管理
   - [ ] A/B 测试（20% 流量新模型）
   - [ ] 监控告警（Prometheus + Grafana）
   - [ ] 数据漂移检测

**性能指标**：
- **吞吐量**：>1000 QPS
- **延迟**：P50 <50ms, P99 <100ms
- **可用性**：>99.9%（月停机 <43 分钟）
- **准确率**：>80%（推荐点击率）

**提交物**：
```
final_exam/
├── problem_statement.md
├── ai_service/
│   ├── model/                      # 模型文件
│   ├── api/                        # API 代码
│   ├── Dockerfile
│   └── k8s/                        # K8s 配置
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── hpa.yaml
│       └── ingress.yaml
├── mlops/
│   ├── training_pipeline/          # 训练流水线
│   ├── ci_cd/                      # CI/CD 配置
│   └── monitoring/                 # 监控配置
│       ├── prometheus.yml
│       └── grafana_dashboard.json
├── performance_test/
│   ├── load_test.py                # 负载测试
│   ├── stress_test.py              # 压力测试
│   └── results.md                  # 测试结果
└── report.md                       # 完整技术报告（5000字）
```

**评分标准**：
- 90-100分：所有指标达标，文档完整，架构优雅
- 80-89分：核心功能完整，性能达标
- 70-79分：基本功能实现，部分性能不达标
- <70分：核心功能缺失

---

## 📖 推荐学习资源

### 书籍
- 《机器学习系统设计》- Chip Huyen
- 《深度学习工程实践》- Andrew Ng
- 《Docker 技术入门与实战》
- 《Kubernetes 权威指南》

### 在线课程
- [MLOps Specialization](https://www.coursera.org/specializations/machine-learning-engineering-for-production-mlops) - DeepLearning.AI
- [Full Stack Deep Learning](https://fullstackdeeplearning.com/)
- [Docker 从入门到实践](https://yeasy.gitbook.io/docker_practice/)
- [Kubernetes 中文指南](https://jimmysong.io/kubernetes-handbook/)

### 官方文档
- [TensorFlow Serving](https://www.tensorflow.org/tfx/guide/serving)
- [TorchServe](https://pytorch.org/serve/)
- [Triton Inference Server](https://github.com/triton-inference-server/server)
- [ONNX Runtime](https://onnxruntime.ai/)
- [KServe](https://kserve.github.io/website/)
- [MLflow](https://mlflow.org/)

### 开源项目
- [BentoML](https://github.com/bentoml/BentoML) - 模型服务框架
- [Ray Serve](https://docs.ray.io/en/latest/serve/) - 分布式模型服务
- [Kubeflow](https://www.kubeflow.org/) - K8s 上的 ML 平台
- [Seldon Core](https://docs.seldon.io/) - K8s 模型部署

---

## 💡 学习建议

### 1. 学习路径

**第一步：本地部署**
- 从 Flask/FastAPI 开始
- 理解 API 设计原则
- 掌握基本的错误处理

**第二步：容器化**
- 学习 Docker 基础
- 理解镜像分层
- 掌握多阶段构建

**第三步：模型优化**
- 量化（最容易上手）
- 推理加速（ONNX Runtime）
- 蒸馏（进阶）

**第四步：云原生部署**
- K8s 基础概念
- Helm 包管理
- KServe 模型服务

**第五步：MLOps**
- 实验管理（MLflow）
- CI/CD 流水线
- 监控与告警

### 2. Docker 最佳实践

**优化镜像大小**：
```dockerfile
# 多阶段构建
FROM python:3.9-slim as builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user -r requirements.txt

FROM python:3.9-slim
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY . .
ENV PATH=/root/.local/bin:$PATH
CMD ["python", "app.py"]
```

**常见优化**：
- 使用 alpine 基础镜像（但要注意兼容性）
- 合并 RUN 命令减少层数
- 使用 .dockerignore 排除不必要文件
- 缓存依赖安装层

### 3. Kubernetes 部署策略

**滚动更新**：
```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1        # 最多超出期望副本数 1 个
    maxUnavailable: 0  # 更新期间不允许不可用
```

**蓝绿部署**：
- 部署新版本（绿）
- 测试通过后切换流量
- 保留旧版本（蓝）以便回滚

**金丝雀发布**：
- 10% 流量 → 新版本
- 监控指标
- 逐步增加到 100%

### 4. 模型优化技巧

**量化选择**：
- **动态量化**：最简单，无需校准数据，适合 CPU
- **静态量化**：需要校准数据，精度更高
- **量化感知训练**：训练时模拟量化，精度最高

**量化代码示例**：
```python
import onnx
from onnxruntime.quantization import quantize_dynamic

# 动态量化
quantize_dynamic(
    model_input="model.onnx",
    model_output="model_int8.onnx",
    weight_type=QuantType.QInt8
)
```

**推理加速对比**：
| 方法 | 速度提升 | 精度损失 | 适用场景 |
|------|---------|---------|---------|
| FP16 | 1.5-2x | 极小 | GPU |
| INT8 | 2-4x | <1% | CPU/GPU |
| 蒸馏 | 2-3x | 1-2% | 所有 |
| 剪枝 | 1.5-2x | 1-3% | 所有 |

### 5. 性能测试工具

**负载测试**：
```python
# Locust 示例
from locust import HttpUser, task

class ModelUser(HttpUser):
    @task
    def predict(self):
        self.client.post("/predict", json={"text": "test"})

# 运行：locust -f load_test.py --host=http://localhost:8000
```

**压力测试**：
```bash
# wrk 压测
wrk -t 12 -c 400 -d 30s --latency http://localhost:8000/predict

# ab 压测
ab -n 10000 -c 100 http://localhost:8000/predict
```

### 6. 监控指标

**服务指标**：
- **QPS**（每秒请求数）
- **延迟**（P50/P95/P99）
- **错误率**
- **可用性**

**模型指标**：
- **准确率/F1/AUC**
- **推理时间**
- **资源使用（CPU/内存/GPU）**
- **数据漂移**

**告警规则**：
```yaml
# Prometheus 告警规则
groups:
  - name: model_service
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status="500"}[5m]) > 0.05
        annotations:
          summary: "Error rate > 5%"
      
      - alert: HighLatency
        expr: histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m])) > 0.1
        annotations:
          summary: "P99 latency > 100ms"
```

### 7. 成本优化建议

**计算资源**：
- 使用 Spot Instance（节省 60-90%）
- CPU 推理优先（成本低）
- GPU 只用于必要场景
- 合理配置副本数

**存储优化**：
- 模型压缩（量化/剪枝）
- 冷数据归档
- CDN 加速（静态资源）

**架构优化**：
- 缓存热门预测
- 批处理请求
- 异步处理非实时任务

---

## 🚀 下一步

完成本阶段后，你应该：
- ✅ 掌握模型部署的多种方式
- ✅ 能优化模型性能（速度提升 3 倍+）
- ✅ 熟悉 Docker 和 Kubernetes
- ✅ 掌握完整的 MLOps 流程
- ✅ 能搭建高可用 AI 服务
- ✅ 有生产环境部署经验

**准备好进入阶段7：多模态与前沿了吗？** 🚀
