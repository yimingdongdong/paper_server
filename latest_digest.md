# AI x Bio 每日情报

> 生成时间 2026-12-26 06:53，由 DeepSeek 精筛。

## 今日重点

### 1. [arXiv] Correcting Stochastic Sampling in Coupled Flow Matching
**一句话点评**：指出耦合 flow matching 中 velocity-to-score 转换在配对成本降低时会破坏边缘分布，并给出免训练修正 PAIRADD，对 flow matching 采样理论有直接价值。
原文：https://arxiv.org/abs/2612.40989v1

### 2. [arXiv] SDE Matching with Mixture Posteriors
**一句话点评**：将 SDE Matching 从单高斯后验扩展到高斯混合后验，保持 simulation-free 训练，适用于多解/分支动力学场景，是 SDE/flow 类生成模型的技术迭代。
原文：https://arxiv.org/abs/2612.41039v1

### 3. [arXiv] A Favorable Regime Between ODE and SDE for Few-Step Diffusion Sampling
**一句话点评**：从驱动项层面刻画少步扩散采样中 ODE 与 SDE 的质量-覆盖权衡，对 diffusion 采样器设计有参考意义。
原文：https://arxiv.org/abs/2612.41046v1

### 4. [arXiv] CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps
**一句话点评**：面向连续扩散语言模型的免训练采样器，通过外推概率流 ODE 变化减少 NFE，属于 diffusion 采样技术迭代。
原文：https://arxiv.org/abs/2612.41338v1

### 5. [arXiv] DFT-level continuum solvation from small molecules to proteins with an equivariant neural network
**一句话点评**：CosMACE 用等变神经网络学习溶剂腔静电势，实现从分子到蛋白质的 DFT 级连续溶剂化，直接关联小分子/多肽/蛋白质的物理化学建模与等变网络。
原文：https://arxiv.org/abs/2612.40956v1

### 6. [arXiv] DAIMON: label-free transfer learning for interatomic potentials and electronic couplings across chemical spaces
**一句话点评**：面向原子间势与电子耦合的免标签迁移学习，跨化学空间外推，属于分子/材料性质预测的 AI 方法。
原文：https://arxiv.org/abs/2612.41086v1

### 7. [arXiv] Beyond Full Rank: Jacobian Volume Inversion in Gaussianized JEPAs
**一句话点评**：揭示高斯化 JEPA 中 Jacobian 体积作为密度分数会反向排序，属于 JEPA 表示学习与 OOD 检测的方法分析。
原文：https://arxiv.org/abs/2612.41268v1

### 8. [arXiv] Spatial World Model: Spatially Structured Latent Dynamics and Planning
**一句话点评**：通过正交性与方向有序性构造空间结构化潜动力学，提升 world model 的可解释性与规划可用性。
原文：https://arxiv.org/abs/2612.41156v1

### 9. [arXiv] Strongly Language-Centric Causal World Models
**一句话点评**：提出以语言为中心的世界模型框架，强调语言粒度与语言-视频生成器耦合，属于 world model 方向的新视角。
原文：https://arxiv.org/abs/2612.41447v1

### 10. [arXiv] WorldShop: Training-Free Scene Editing for Interactive World Models
**一句话点评**：面向自回归世界模型的免训练 rollout 内场景编辑，支持对已生成内容的持久修改，属于 world model 交互编辑技术。
原文：https://arxiv.org/abs/2612.41455v1

### 11. [arXiv] RSIBench: Can AI Agents Improve Their Own Harnesses?
**一句话点评**：系统评测 agent 自我改进 harness 的能力与泛化性，属于 Agent 框架与递归自改进方向。
原文：https://arxiv.org/abs/2612.41450v1

### 12. [arXiv] RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents
**一句话点评**：提出递归自改进框架，统一演化、扩展与内化 agent harness 的 Prompt/Plan/Tool/Memory/Compact 模块。
原文：https://arxiv.org/abs/2612.41368v1

### 13. [arXiv] Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure
**一句话点评**：以 claim 树维护长期研究线的多智能体系统，面向持续科研任务，属于多智能体框架。
原文：https://arxiv.org/abs/2612.41435v1

### 14. [arXiv] Nesterov Policy Optimization
**一句话点评**：针对 off-policy RL 中策略陈旧与训练-推理不匹配导致的稳定性问题提出 Nesterov 式策略优化，属于 LLM 后训练/RL 技巧。
原文：https://arxiv.org/abs/2612.41057v1

### 15. [arXiv] CREMA: Stable RL in LLMs without importance ratios or router replay
**一句话点评**：在不使用 importance ratio 与 router replay 的情况下稳定 LLM RL，给出收敛目标分布分析，属于 LLM 训练技巧。
原文：https://arxiv.org/abs/2612.40955v1
