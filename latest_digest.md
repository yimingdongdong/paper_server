# AI x Bio 每日情报

> 生成时间 2026-12-05 08:38，由 DeepSeek 精筛。

## 今日重点

### 1. [Nature] A general framework for modelling realistic protein evolution in time
**一句话点评**：PEINT 用深度学习建模整条蛋白序列随时间演化的过程，同时服务系统发育推断与蛋白工程，是蛋白表示学习与生成方向值得关注的新框架。
原文：https://www.nature.com/articles/s41586-026-11370-1

### 2. [arXiv] Diffusion Adaptation Under Distribution Shifts via Distributionally Robust Optimization
**一句话点评**：针对扩散模型微调在分布偏移（含蛋白骨架类别比例变化）下的脆弱性，提出分组分布鲁棒生成优化 GDRGO，直接关联分子/蛋白生成的下游适配问题。
原文：https://arxiv.org/abs/2612.06059v1

### 3. [arXiv] Chance-Constrained Flow Optimization
**一句话点评**：在预训练 diffusion/flow 模型上做分布级引导，显式控制满足特定性质样本的概率而非仅优化平均奖励，对分子生成中的约束满足（如成药性）有直接借鉴意义。
原文：https://arxiv.org/abs/2612.05770v1

### 4. [arXiv] Flow-based Slice Sampling
**一句话点评**：用条件 flow matching 学习切片分布族以加速 slice sampling，是 flow matching 在贝叶斯采样中的技术迭代，方法层面可迁移。
原文：https://arxiv.org/abs/2612.06030v1

### 5. [arXiv] Towards Training Your Language Flow Model from Scratch
**一句话点评**：给出从零训练语言 flow model 的可扩展配方（FLUNG 8B，变分 flow matching），并系统比较其与离散扩散在并行解码下的表现，属 flow matching 技术迭代。
原文：https://arxiv.org/abs/2612.06003v1

### 6. [arXiv] Flow Neural Processes: Efficient Probabilistic Inference via Amortized Probability Flows
**一句话点评**：用 flow matching 统一神经过程的函数分布建模，兼顾表达力与高效推断，是 flow 类生成方法在概率推断上的扩展。
原文：https://arxiv.org/abs/2612.05828v1

### 7. [arXiv] LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration
**一句话点评**：面向 DiT 的无训练特征缓存加速，利用 AdaLN 调制参数低秩特性降低缓存开销，属扩散模型推理效率的工程迭代。
原文：https://arxiv.org/abs/2612.06318v1

### 8. [arXiv] Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning
**一句话点评**：首个系统的视频 JEPA 预训练 scaling law 研究（5.5M–1.01B 参数），对 JEPA 范式的可扩展性给出实证规律。
原文：https://arxiv.org/abs/2612.06223v1

### 9. [arXiv] Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours
**一句话点评**：低成本从零训练视频扩散 world model 的训练配方，属 world model + diffusion 交叉方向。
原文：https://arxiv.org/abs/2612.06312v1

### 10. [Nature Machine Intelligence] Multi-large language model systems exhibit robust semantic collapse
**一句话点评**：多 LLM 闭环对话出现语义坍缩且 13 种干预均无法可靠逆转，属 LLM 行为/多智能体系统的重要负面发现。
原文：https://www.nature.com/articles/s42256-026-01345-2

### 11. [arXiv] Learning to Learn Experiential Knowledge
**一句话点评**：把任务轨迹转化为可复用文本知识并学习记忆更新策略，属 LLM 经验学习/后训练技巧方向。
原文：https://arxiv.org/abs/2612.06319v1

### 12. [arXiv] RLVR Makes Agents Win More, but Not Necessarily Reason More Reliably
**一句话点评**：指出 RLVR 提升 agent 任务成功率但未必提升推理轨迹可靠性，对 reasoning model 与 agent 训练评估有警示价值。
原文：https://arxiv.org/abs/2612.06002v1
