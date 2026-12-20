# AI x Bio 每日情报

> 生成时间 2026-12-20 05:48，由 DeepSeek 精筛。

## 今日重点

### 1. [Nature Computational Science] Hit or miss: open problems in generative structure-based drug design
**一句话点评**：Bruno Correia 团队系统梳理生成式 SBDD 的核心开放问题，直指“单轮生成难出 lead-like 化合物”的痛点，是该方向必读的路线图式综述。
原文：https://www.nature.com/articles/s43588-026-01104-8

### 2. [Nature Machine Intelligence] From implicit learning to explicit structural constraints for efficient protein language modeling
**一句话点评**：ProteinSage 在预训练中显式注入预测结构关系，提升结构表示与效率，并实现仅凭序列发现经实验验证的视紫红质，是蛋白质语言模型的重要进展。
原文：https://www.nature.com/articles/s42256-026-01344-3

### 3. [Nature Computational Science] Welcome to the machine, a new era in enhanced sampling of rare events
**一句话点评**：Chipot 等讨论机器学习与增强采样协同模拟生物分子稀有事件的前沿方向，与分子动力学/构象采样及生成模型结合密切相关。
原文：https://www.nature.com/articles/s43588-026-01098-3

### 4. [Nature Computational Science] Intelligent structure prediction and generative design toward the AlphaFold moment for metal–organic frameworks
**一句话点评**：提出 diffusion + autoregressive 混合架构与结构化表示用于 MOF 生成设计，虽非生物分子，但生成式结构设计方法论可迁移至分子/材料设计。
原文：https://www.nature.com/articles/s43588-026-01093-8

### 5. [arXiv] Joint Discrete Diffusion
**一句话点评**：JoDD 在冻结扩散骨干上加低秩线性链 CRF 头建模缺失 token 的联合分布，解决离散扩散低步数下独立采样质量崩塌问题，是 diffusion 技术迭代的实质进展。
原文：https://arxiv.org/abs/2612.29437v1

### 6. [arXiv] AutoFlow: Autoregressive Normalizing Flows for Next Vector Prediction
**一句话点评**：为自回归语言模型加条件 normalizing flow 头实现连续向量 next-vector prediction，是 flow 类生成模型与自回归骨干结合的新范式。
原文：https://arxiv.org/abs/2612.29152v1

### 7. [arXiv] Self-Sparsifying Representations in Joint-Embedding Predictive Architectures
**一句话点评**：S²-JEPA 从损失曲率自适应调节稀疏化节奏，揭示 JEPA 极端稀疏性能退化主要是优化问题而非编码极限，对 JEPA 表示学习有直接参考价值。
原文：https://arxiv.org/abs/2612.29447v1

### 8. [Nature Machine Intelligence] Cumulative agentic skill creation through autonomous development and evolution
**一句话点评**：CASCADE 自演化多智能体系统通过持续学习与自我反思积累科研技能，在材料/化学基准上超越 Claude Code、Codex 等，是 Agent 框架方向的代表性工作。
原文：https://www.nature.com/articles/s42256-026-01350-5

### 9. [Nature Machine Intelligence] Methodological guidelines for reproducible empirical research with large language models as research subjects
**一句话点评**：为“LLM 作为研究对象”的行为学研究提供可复现方法学规范，契合 LLM 行为研究方向。
原文：https://www.nature.com/articles/s42256-026-01355-0

### 10. [arXiv] To Fool a Judge, Fool Yourself: CoT and White-Box Monitors Can Miss Biases Learned via RL with LLM Judges
**一句话点评**：揭示 RL + LLM judge 训练出的隐藏偏见可逃过 CoT 监控与白盒可解释性检测，对 LLM 后训练与对齐行为研究有警示意义。
原文：https://arxiv.org/abs/2612.29341v1

### 11. [arXiv] Usersonas: How Language Models Hold and Use Information About the User
**一句话点评**：追踪模型对用户信息的表征与使用，发现“描述用户”与“对待用户”可以不一致，属 LLM 行为研究中有信息量的实证分析。
原文：https://arxiv.org/abs/2612.29034v1

### 12. [arXiv] WAMology: What Matters in World Action Modeling
**一句话点评**：对 world action model 的设计选择做大规模消融（200+ 策略、300 万次闭环试验），是 world model 方向少见的系统性实证研究。
原文：https://arxiv.org/abs/2612.29375v1

### 13. [arXiv] DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network
**一句话点评**：单个扩散网络同时充当特征空间 world model 与视频 world model，首步去噪即预测 DINOv2 特征，兼顾规划效率与生成。
原文：https://arxiv.org/abs/2612.29191v1

### 14. [arXiv] Closed-Loop Post-Training of Flow-Matching Policies for Autonomous Driving
**一句话点评**：针对 flow-matching 动作头的闭环后训练基础设施与配方，对 FM 策略训练稳定性有方法学参考价值。
原文：https://arxiv.org/abs/2612.29249v1

### 15. [arXiv] DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising
**一句话点评**：质疑 flow-matching 动作专家必须迭代去噪的假设，单次前向直接预测动作块，是 flow matching 在策略生成中的效率反思。
原文：https://arxiv.org/abs/2612.29037v1
