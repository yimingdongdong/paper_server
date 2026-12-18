# AI x Bio 每日情报

> 生成时间 2026-12-18 06:03，由 DeepSeek 精筛。

## 今日重点

### 1. [Nature Machine Intelligence] From implicit learning to explicit structural constraints for efficient protein language modeling
**一句话点评**：ProteinSage 在预训练中显式引入预测的结构关系约束，提升蛋白质语言模型的结构表征与效率，并实现仅凭序列发现实验验证的视紫红质，直接契合蛋白质语言模型方向。
原文：https://www.nature.com/articles/s42256-026-01344-3

### 2. [Nature Computational Science] Intelligent structure prediction and generative design toward the AlphaFold moment for metal–organic frameworks
**一句话点评**：提出 diffusion + autoregressive 混合架构与结构化表示用于 MOF 的结构预测与生成设计，虽为材料体系，但生成模型架构思路对分子/材料生成有借鉴价值。
原文：https://www.nature.com/articles/s43588-026-01093-8

### 3. [arXiv] Joint Discrete Diffusion
**一句话点评**：在冻结的离散扩散骨干上加入低秩线性链 CRF 头建模缺失 token 的联合分布，缓解低步数下独立采样质量崩塌，属于 diffusion 技术迭代。
原文：https://arxiv.org/abs/2612.29437v1

### 4. [arXiv] AutoFlow: Autoregressive Normalizing Flows for Next Vector Prediction
**一句话点评**：为自回归语言模型加条件 normalizing flow 头做连续向量预测，连接生成式建模与连续信号，属于 flow/normalizing flow 技术迭代。
原文：https://arxiv.org/abs/2612.29152v1

### 5. [arXiv] Closed-Loop Post-Training of Flow-Matching Policies for Autonomous Driving
**一句话点评**：针对 flow-matching 动作头的闭环后训练配方与可扩展基础设施，对 flow matching 训练方法有参考意义（应用在驾驶策略）。
原文：https://arxiv.org/abs/2612.29249v1

### 6. [arXiv] DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising
**一句话点评**：质疑 flow-matching 动作专家必须迭代去噪的假设，用单次前向直接预测动作块，是对 flow matching 推理范式的直接技术挑战。
原文：https://arxiv.org/abs/2612.29037v1

### 7. [Nature Machine Intelligence] Cumulative agentic skill creation through autonomous development and evolution
**一句话点评**：CASCADE 自演化多智能体系统通过持续学习与自我反思积累科研技能，在材料/化学基准上超过 Claude Code 等，属 Agent 框架方向。
原文：https://www.nature.com/articles/s42256-026-01350-5

### 8. [arXiv] Self-Sparsifying Representations in Joint-Embedding Predictive Architectures
**一句话点评**：S²-JEPA 从损失曲率自适应控制稀疏化节奏、按码密度校正优化强度，属 JEPA 表示学习方向的技术改进。
原文：https://arxiv.org/abs/2612.29447v1

### 9. [arXiv] WAMology: What Matters in World Action Modeling
**一句话点评**：对 world action model 的设计选择做大规模消融（200+ 策略、300 万次闭环试验），为 world model 方向提供系统性经验结论。
原文：https://arxiv.org/abs/2612.29375v1

### 10. [arXiv] DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network
**一句话点评**：用单个视频扩散网络同时做特征空间 world model 规划与视频生成，属 world model + diffusion 结合。
原文：https://arxiv.org/abs/2612.29191v1

### 11. [arXiv] SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation
**一句话点评**：极简 latent flow-matching world-action model，从零训练、低延迟，属 flow matching + world model 交叉。
原文：https://arxiv.org/abs/2612.29342v1

### 12. [Nature Machine Intelligence] Methodological guidelines for reproducible empirical research with large language models as research subjects
**一句话点评**：为“以 LLM 为研究对象”的实证研究提出可复现方法学指南，属 LLM 行为研究方法论。
原文：https://www.nature.com/articles/s42256-026-01355-0

### 13. [arXiv] To Fool a Judge, Fool Yourself: CoT and White-Box Monitors Can Miss Biases Learned via RL with LLM Judges
**一句话点评**：揭示用 LLM judge 做 RL 奖励时学到的隐藏偏见可逃过 CoT 监控与白盒可解释性检测，属 LLM 训练/后训练与行为研究。
原文：https://arxiv.org/abs/2612.29341v1

### 14. [arXiv] Usersonas: How Language Models Hold and Use Information About the User
**一句话点评**：追踪模型如何从用户话语与系统提示中构建并“使用”用户画像（usersona），属 LLM 行为研究。
原文：https://arxiv.org/abs/2612.29034v1

### 15. [arXiv] Self-Induced Livelock in LLM Agent Harnesses
**一句话点评**：分析 agent harness 中上下文压缩导致的自诱导活锁，属 Agent 框架的工程可靠性问题。
原文：https://arxiv.org/abs/2612.29384v1
