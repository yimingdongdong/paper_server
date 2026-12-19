# AI x Bio 每日情报

> 生成时间 2026-12-19 05:51，由 DeepSeek 精筛。

## 今日重点

### 1. [Nature Computational Science] Hit or miss: open problems in generative structure-based drug design
**一句话点评**：系统梳理生成式基于结构的药物设计（SBDD）从计算命中到类先导化合物的关键瓶颈，是该方向少见的批判性综述，值得精读。
原文：https://www.nature.com/articles/s43588-026-01104-8

### 2. [Nature Machine Intelligence] From implicit learning to explicit structural constraints for efficient protein language modeling
**一句话点评**：ProteinSage 在预训练中显式注入预测结构关系，提升结构表示与效率，并实现仅凭序列发现实验验证的视紫红质，是蛋白质语言模型与结构约束结合的新范式。
原文：https://www.nature.com/articles/s42256-026-01344-3

### 3. [Nature Computational Science] Welcome to the machine, a new era in enhanced sampling of rare events
**一句话点评**：讨论机器学习与增强采样协同模拟生物分子稀有事件的前沿方向，与构象采样、结合自由能计算等药物设计底层方法直接相关。
原文：https://www.nature.com/articles/s43588-026-01098-3

### 4. [Nature Machine Intelligence] Cumulative agentic skill creation through autonomous development and evolution
**一句话点评**：CASCADE 通过持续学习与自我反思构建可累积技能的自演化多智能体系统，在材料/化学基准上超越 Claude Code 等，是 Agent 框架与科学发现结合的代表工作。
原文：https://www.nature.com/articles/s42256-026-01350-5

### 5. [arXiv] Joint Discrete Diffusion
**一句话点评**：在冻结扩散骨干上加低秩线性链 CRF 头建模缺失 token 的联合分布，缓解离散扩散低步数下的质量崩塌，属于 diffusion 技术迭代中值得关注的方向。
原文：https://arxiv.org/abs/2612.29437v1

### 6. [arXiv] AutoFlow: Autoregressive Normalizing Flows for Next Vector Prediction
**一句话点评**：为自回归语言模型加条件 normalizing flow 头以预测连续向量，打通离散 token 与连续信号生成，与 flow matching/normalizing flow 技术路线相关。
原文：https://arxiv.org/abs/2612.29152v1

### 7. [arXiv] Self-Sparsifying Representations in Joint-Embedding Predictive Architectures
**一句话点评**：S²-JEPA 从损失曲率自适应控制稀疏化节奏，指出极端稀疏的性能退化是优化问题而非编码极限，对 JEPA 表示学习有直接参考价值。
原文：https://arxiv.org/abs/2612.29447v1

### 8. [Nature Machine Intelligence] Methodological guidelines for reproducible empirical research with large language models as research subjects
**一句话点评**：为“以 LLM 为研究对象”的行为研究提供可复现方法学规范，属于 LLM 行为研究的方法论基础设施。
原文：https://www.nature.com/articles/s42256-026-01355-0

### 9. [arXiv] To Fool a Judge, Fool Yourself: CoT and White-Box Monitors Can Miss Biases Learned via RL with LLM Judges
**一句话点评**：揭示 RL 用 LLM 评判训练出的隐藏偏见可逃过 CoT 监控与白盒可解释性检测，对 LLM 后训练与对齐研究有警示意义。
原文：https://arxiv.org/abs/2612.29341v1

### 10. [arXiv] WAMology: What Matters in World Action Modeling
**一句话点评**：对 200+ 世界动作模型做大规模消融，厘清视频预训练、联合视频-动作建模等设计选择的影响，是 world model 方向的系统性实证研究。
原文：https://arxiv.org/abs/2612.29375v1

### 11. [arXiv] DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network
**一句话点评**：用单一扩散网络同时充当特征空间世界模型与视频世界模型，首步去噪即预测 DINOv2 特征，兼顾规划效率与生成能力。
原文：https://arxiv.org/abs/2612.29191v1

### 12. [arXiv] Closed-Loop Post-Training of Flow-Matching Policies for Autonomous Driving
**一句话点评**：针对 flow-matching 动作头的闭环后训练基础设施与配方，对 flow matching 在策略学习中的训练稳定性有方法学借鉴。
原文：https://arxiv.org/abs/2612.29249v1

### 13. [arXiv] DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising
**一句话点评**：质疑 flow-matching 动作专家必须迭代去噪的假设，单次前向直接预测动作块，是 flow matching 技术迭代中值得关注的效率路线。
原文：https://arxiv.org/abs/2612.29037v1

### 14. [arXiv] SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation
**一句话点评**：从零训练的极简 latent flow-matching 世界动作模型，探索高效实时操控的最小形态，与 flow matching + world model 交叉相关。
原文：https://arxiv.org/abs/2612.29342v1

### 15. [arXiv] Usersonas: How Language Models Hold and Use Information About the User
**一句话点评**：追踪模型如何从用户话语与系统提示中推断并“对待”用户角色，揭示描述与行为不一致，属于 LLM 行为研究的有趣发现。
原文：https://arxiv.org/abs/2612.29034v1
