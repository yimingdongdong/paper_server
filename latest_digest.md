# AI x Bio 每日情报

> 生成时间 2026-12-02 22:15，由 DeepSeek 精筛。

## 今日重点

### 1. [Science] Atomic functional site scaffolding in biopolymers with RFdiffusion3
**一句话点评**：RFdiffusion3 将原子级功能位点脚手架扩展到生物聚合物，是蛋白质/多肽设计生成模型的重要迭代，直接关系到功能位点条件生成与多聚体设计。
原文：https://www.science.org/doi/abs/10.1126/science.aeh2982?af=R

### 2. [Nature Machine Intelligence] Generating proteins with computationally predicted functions and multiple states via multimodal diffusion
**一句话点评**：ProDiT 用多模态扩散模型生成功能条件化、多结构态的蛋白质，是蛋白质生成设计从单态向多态/功能条件扩展的代表性工作。
原文：https://www.nature.com/articles/s42256-026-01329-2

### 3. [Nature Machine Intelligence] Generating proteins with complex functions
**一句话点评**：与 ProDiT 配套的 News & Views，概括了“序列+结构+功能上下文”联合生成蛋白质的思路，适合快速把握该方向定位。
原文：https://www.nature.com/articles/s42256-026-01330-9

### 4. [Nature] A general framework for modelling realistic protein evolution in time
**一句话点评**：PEINT 用深度学习建模整条蛋白序列随时间演化，兼顾系统发育推断与蛋白质工程，属于蛋白质表示/演化建模方向的高质量工作。
原文：https://www.nature.com/articles/s41586-026-11370-1

### 5. [arXiv] Learned Handed Frames for Chirality-Aware Equivariant Molecular Diffusion
**一句话点评**：针对等变扩散模型难以保持手性中心相对构型与对映体比例的问题，提出学习右手正交标架条件化去噪器，是分子生成中几何/等变方法的具体技术迭代。
原文：https://arxiv.org/abs/2612.02346v1

### 6. [Nature Machine Intelligence] A measurement noise scaling law for cellular representation learning
**一句话点评**：给出模型性能与训练数据噪声之间的标度关系，对单细胞/细胞状态表示学习的数据质量与模型规模权衡有直接指导意义。
原文：https://www.nature.com/articles/s42256-026-01332-7

### 7. [Nature Machine Intelligence] Multi-large language model systems exhibit robust semantic collapse
**一句话点评**：多 LLM 闭环对话出现“词汇扩张但语义收窄”的语义坍缩，13 种干预均无法可靠逆转，对多智能体/多模型系统行为研究有警示价值。
原文：https://www.nature.com/articles/s42256-026-01345-2

### 8. [arXiv] Late Activation: A Better Reward-Diversity Trade-off for RL-Tuned Flow Models
**一句话点评**：分析 RL 微调 flow 模型时多样性在采样路径何处丢失，并提出按噪声层级切换适配器的方案，属于 flow matching 生成模型对齐的技术迭代。
原文：https://arxiv.org/abs/2612.02142v1

### 9. [arXiv] Reusable Latent Reward Interfaces for Diffusion Alignment
**一句话点评**：提出可复用的潜空间奖励接口（Latent Critic + Latent Bridge），让扩散/flow 模型对齐不再与特定生成器强耦合，对生成模型后训练基础设施有意义。
原文：https://arxiv.org/abs/2612.02052v1

### 10. [arXiv] STORK: STeps Or Reduced-precision Kernels?
**一句话点评**：从扩散采样 ELBO 的可分性出发，分析量化/蒸馏后的去噪器应如何重新分配采样步数与精度预算，属于扩散采样理论层面的技术工作。
原文：https://arxiv.org/abs/2612.02199v1

### 11. [arXiv] World Action Models Are Strong Semi-Supervised Imitation Learners
**一句话点评**：world action model 在半监督模仿学习中用少量视频-动作+大量纯视频即可逼近全动作训练，属于 world model 方向的可关注结果。
原文：https://arxiv.org/abs/2612.02020v1

### 12. [arXiv] Sequence-Level Score Centering Stabilizes Off-Policy LLM Reinforcement Learning
**一句话点评**：针对 rollout 与训练引擎数值差异导致的策略梯度漂移，提出序列级 score centering，属于 LLM RL 后训练技巧类工作。
原文：https://arxiv.org/abs/2612.02448v1

### 13. [arXiv] When Budget Forcing Fails: Forced "Wait" Extensions Add Little Beyond the Token Cap and Run-to-Run Noise
**一句话点评**：用约 41 万条生成结果系统测量 budget forcing 中“Wait”扩展的真实效应，指出大部分收益来自 token 上限且单次运行噪声大，对 reasoning model 评测方法有参考价值。
原文：https://arxiv.org/abs/2612.02436v1

### 14. [arXiv] Characterizing Latent Reasoning Dynamics in LLMs
**一句话点评**：用 KV-cache VAE 压缩前缀状态，直接观察 token 式模型的连续潜空间推理动态，属于 reasoning model 机制分析。
原文：https://arxiv.org/abs/2612.02425v1

### 15. [arXiv] Freehand: The Bitter Lesson Comes to Agent Harnesses
**一句话点评**：主张 agent harness 中预设的提示、工具集、超时等对前沿模型反而成为束缚，提出更通用的 harness 设计，属于 Agent 框架层面的讨论。
原文：https://arxiv.org/abs/2612.02442v1
