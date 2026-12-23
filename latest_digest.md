# AI x Bio 每日情报

> 生成时间 2026-12-23 06:47，由 DeepSeek 精筛。

## 今日重点

### 1. [Nature Machine Intelligence] Unlocking diverse molecular binding modes using latent feature sampling
**一句话点评**：DynaHelix 利用生物分子结构预测模型的潜特征引导多样化结合模式采样，在抗体-抗原、蛋白-蛋白、蛋白-DNA 复合物上同时提升结构精度并将采样预算降低一个数量级，直接命中抗体/结合模式方向。
原文：https://www.nature.com/articles/s42256-026-01352-3

### 2. [Nature Computational Science] Hit or miss: open problems in generative structure-based drug design
**一句话点评**：Correia 组对生成式 SBDD 的开放问题做系统梳理，指出单轮计算筛选难以产出 lead-like 分子的关键瓶颈，是药物设计方向值得精读的 perspective。
原文：https://www.nature.com/articles/s43588-026-01104-8

### 3. [arXiv] Non-parametric diffusion models for proteins
**一句话点评**：OracleDiff 用已知结构检索并平均片段构造近似去噪器，无需训练即可生成可设计的新蛋白，是 diffusion 在蛋白生成上"去神经网络化"的有趣技术路线。
原文：https://arxiv.org/abs/2612.37480v1

### 4. [Nature Machine Intelligence] Differentiable free-energy surface as a variational approach to directly observing rare events using generative deep learning models
**一句话点评**：变分生成框架从分子能量直接映射可微自由能面，无需模拟数据即可生成稀有事件构象，揭示反应路径与蛋白折叠态，属生成模型 + 分子物理的交叉方法。
原文：https://www.nature.com/articles/s42256-026-01361-2

### 5. [Nature Computational Science] Using multi-agent reinforcement learning to infer virtual cell models representing cell dynamics and interactions with CellTRIP
**一句话点评**：CellTRIP 用多智能体强化学习推断虚拟细胞模型，模拟细胞时空动态与相互作用，是虚拟细胞/细胞状态建模方向的直接工作。
原文：https://www.nature.com/articles/s43588-026-01102-w

### 6. [Nature Computational Science] Setting cell snapshots in motion
**一句话点评**：对 CellTRIP 的 News & Views 解读，强调把静态单细胞测量转为可重跑虚拟基因敲除轨迹的思路，可作为虚拟细胞方向的快速入口。
原文：https://www.nature.com/articles/s43588-026-01110-w

### 7. [arXiv] Scaling Graph Neural Bandits to Million-Molecule Virtual Screening
**一句话点评**：ScaleGNN-PE 通过参数空间与候选池双重压缩，把图神经 bandit 的分阶段淘汰扩展到百万级分子虚拟筛选，直接对应虚拟筛选 + GNN 方向。
原文：https://arxiv.org/abs/2612.37496v1

### 8. [arXiv] AlphaSurf: On-the-Fly Surface Computations for Protein Representation Learning
**一句话点评**：用 α-complex 边界的单纯复形代理分子表面，在保持几何语义的同时消除三角化表面预处理的瓶颈，属蛋白表示学习 + 几何深度学习。
原文：https://arxiv.org/abs/2612.37254v1

### 9. [Nature Computational Science] Welcome to the machine, a new era in enhanced sampling of rare events
**一句话点评**：讨论机器学习与增强采样协同的 perspective，覆盖生物分子稀有事件模拟的前沿方向，与自由能/构象采样方法迭代相关。
原文：https://www.nature.com/articles/s43588-026-01098-3

### 10. [arXiv] Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training
**一句话点评**：1B 参数块扩散语言模型，块内均匀状态扩散 + 循环中间层 + 自条件化，以极低算力完成数学/代码/科学推理后训练，是 diffusion 语言模型的技术迭代参考。
原文：https://arxiv.org/abs/2612.37545v1

### 11. [arXiv] Sequential Data Assimilation using Rolling Diffusion Models with Editable History
**一句话点评**：滚动扩散 + 可编辑历史架构用于序列数据同化，提出新的 rolling diffusion 结构，属 diffusion 生成模型的方法学进展。
原文：https://arxiv.org/abs/2612.37501v1

### 12. [arXiv] VoxWM: A Self-Evolving Voxel World Model
**一句话点评**：以无界显式全局体素图作为唯一跨模块状态接口的解耦式 world model，兼顾空间持久性与可编辑性，属 world model 方向。
原文：https://arxiv.org/abs/2612.37697v1

### 13. [arXiv] Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning
**一句话点评**：针对长时程 LLM agent 的 GRPO 轨迹级优势分配失配问题，提出聚焦式信用分配，属 agent 训练/后训练技巧。
原文：https://arxiv.org/abs/2612.37570v1

### 14. [arXiv] HI-OPD: Hindsight-Informed On-Policy Distillation for Long-Horizon LLM Agent
**一句话点评**：用 hindsight 信息改进 on-policy 蒸馏，缓解无条件对齐限制探索与教师分布误差传播，属 LLM agent 后训练方法。
原文：https://arxiv.org/abs/2612.37194v1

### 15. [arXiv] Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions
**一句话点评**：从 10 万篇 ICLR 投稿中追踪 LLM 对研究者方法选择的影响，属 LLM 行为/科研生态研究，视角独特。
原文：https://arxiv.org/abs/2612.37726v1
