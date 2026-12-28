# AI x Bio 每日情报

> 生成时间 2026-12-28 07:37，由 DeepSeek 精筛。

## 今日重点

### 1. [arXiv] Correcting Stochastic Sampling in Coupled Flow Matching
**一句话点评**：指出耦合 flow matching 中速度-分数转换在随机采样下失效的精确条件，并给出免训练修正 PAIRADD，直接关系到 flow matching 采样理论迭代。
原文：https://arxiv.org/abs/2612.40989v1

### 2. [arXiv] SDE Matching with Mixture Posteriors
**一句话点评**：将 SDE Matching 从单高斯后验扩展到高斯混合后验，保持 simulation-free 训练，对多解/分支动力学建模有直接价值。
原文：https://arxiv.org/abs/2612.41039v1

### 3. [arXiv] A Favorable Regime Between ODE and SDE for Few-Step Diffusion Sampling
**一句话点评**：从驱动项协方差与漂移性质刻画少步扩散采样中 ODE/SDE 的质量-覆盖权衡，属于 diffusion 采样器设计的理论推进。
原文：https://arxiv.org/abs/2612.41046v1

### 4. [arXiv] CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps
**一句话点评**：免训练采样器通过外推概率流 ODE 修正 token 依赖低估问题，16 步生成千 token，对连续扩散生成模型推理效率有参考意义。
原文：https://arxiv.org/abs/2612.41338v1

### 5. [arXiv] DFT-level continuum solvation from small molecules to proteins with an equivariant neural network
**一句话点评**：等变神经网络学习溶剂腔静电势，实现从 104 原子多肽到上万原子蛋白的 DFT 级连续溶剂化，是分子/蛋白物理建模与等变网络的结合。
原文：https://arxiv.org/abs/2612.40956v1

### 6. [arXiv] DAIMON: label-free transfer learning for interatomic potentials and electronic couplings across chemical spaces
**一句话点评**：面向原子间势与电子耦合的无标签迁移学习，强调跨化学空间外推，与分子表示学习和化学空间泛化相关。
原文：https://arxiv.org/abs/2612.41086v1

### 7. [arXiv] Beyond Full Rank: Jacobian Volume Inversion in Gaussianized JEPAs
**一句话点评**：揭示高斯化 JEPA 的 Jacobian 体积密度分数可能反向排序，属于 JEPA 表示学习与密度估计的分析性工作。
原文：https://arxiv.org/abs/2612.41268v1

### 8. [arXiv] Spatial World Model: Spatially Structured Latent Dynamics and Planning
**一句话点评**：通过正交性与方向有序性构造空间结构化潜动力学，提升 world model 的可解释性与规划可用性。
原文：https://arxiv.org/abs/2612.41156v1

### 9. [arXiv] Strongly Language-Centric Causal World Models
**一句话点评**：提出以语言为中心的世界模型框架，强调语言粒度与语言-视频生成器耦合，属于 world model 建模范式探索。
原文：https://arxiv.org/abs/2612.41447v1

### 10. [arXiv] WorldShop: Training-Free Scene Editing for Interactive World Models
**一句话点评**：面向自回归世界模型的免训练 rollout 内场景编辑，支持对已生成内容的持久修改，属 world model 交互编辑方向。
原文：https://arxiv.org/abs/2612.41455v1

### 11. [arXiv] RSIBench: Can AI Agents Improve Their Own Harnesses?
**一句话点评**：系统评测 agent 自我改进 harness 的能力与泛化性，是 Agent 框架与递归自改进方向的重要 benchmark。
原文：https://arxiv.org/abs/2612.41450v1

### 12. [arXiv] RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents
**一句话点评**：提出递归自改进框架，统一演化、扩展与内化 agent harness 的 Prompt/Plan/Tool/Memory/Compact 模块。
原文：https://arxiv.org/abs/2612.41368v1

### 13. [arXiv] Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure
**一句话点评**：以 claim 树维护长期研究线的多智能体系统，探索跨会话持续研究能力，属多智能体框架方向。
原文：https://arxiv.org/abs/2612.41435v1

### 14. [arXiv] Nesterov Policy Optimization
**一句话点评**：针对 off-policy RL 中策略陈旧与训练-推理不匹配导致的稳定性问题提出优化方法，属 LLM 后训练/RL 技巧。
原文：https://arxiv.org/abs/2612.41057v1

### 15. [arXiv] CREMA: Stable RL in LLMs without importance ratios or router replay
**一句话点评**：在不使用 importance ratio 与 router replay 的情况下稳定 LLM RL，给出收敛目标分布分析，属 LLM 训练稳定性技巧。
原文：https://arxiv.org/abs/2612.40955v1
