# AI x Bio 每日情报

> 生成时间 2026-12-29 07:52，由 DeepSeek 精筛。

## 今日重点

### 1. [arXiv] ShiftMind: Dual-System Reinforcement Learning for NMR Structure Elucidation
**一句话点评**：双系统强化学习框架，将冻结的专用结构预测模型与推理 LLM 结合，用于从 NMR 谱推断分子结构，属于分子结构解析与 LLM Agent 交叉方向，与分子/结构建模高度相关。
原文：https://arxiv.org/abs/2612.44685v1

### 2. [arXiv] Eliminating Classifier-Free Guidance in Diffusion Transformers with One Linear Layer
**一句话点评**：用单个线性层在冻结骨干上消除 CFG 的双倍计算开销，是 diffusion 生成模型推理效率的技术迭代，与 flow matching/diffusion 方向直接相关。
原文：https://arxiv.org/abs/2612.44509v1

### 3. [arXiv] Why Do Diffusion Language Models Reuse Occupied Positions? Controlled Interventions on Crystal Generation
**一句话点评**：在晶体生成任务上诊断 masked diffusion 语言模型的重复占位问题，涉及扩散生成模型在结构化分子/晶体生成中的行为分析，与分子生成和 diffusion 技术迭代相关。
原文：https://arxiv.org/abs/2612.44461v1

### 4. [arXiv] Codar-DNA-Bench: systematic evaluation of DNA language models on homologous and repetitive regions of the human genome
**一句话点评**：系统评测 DNA 语言模型在同源与重复基因组区域的定位能力，属于生物序列语言模型评测，与蛋白质/核酸语言模型方向相关。
原文：https://arxiv.org/abs/2612.44391v1

### 5. [arXiv] Inverse Forcing for World Action Modeling
**一句话点评**：提出 Inverse Forcing 训练原则，让 world action model 用自身预测的未来观测与动作去噪当前观测，强化物理动态表征，属于 world model 方向。
原文：https://arxiv.org/abs/2612.44619v1

### 6. [arXiv] CodeWM-RL: Training a Small Language Model to Write Executable World Models from Verifier Feedback
**一句话点评**：训练小模型从验证器反馈写出可执行 world model 程序，针对 RL 中状态转移与奖励预测的失衡问题，属于 world model 与 LLM 训练技巧交叉。
原文：https://arxiv.org/abs/2612.44518v1

### 7. [arXiv] Mochi 2: Scaling Next-Frame Prediction for Generalist Robot Intelligence
**一句话点评**：45B 稀疏 MoE 的 next-frame prediction 世界模型，覆盖多机器人本体并支持零样本控制，是 world model 规模化的重要进展。
原文：https://arxiv.org/abs/2612.44398v1

### 8. [arXiv] When Do World Models Get "What If" Right? Auditing Self-Imagined Interventions via Checkpoint-Forked Rung-2 CATE
**一句话点评**：提出对 world model 反事实干预能力的审计方法，弥补现有基准只评事实轨迹的缺陷，属于 world model 评测方向。
原文：https://arxiv.org/abs/2612.44547v1

### 9. [arXiv] Harnessing General Foundation Models as World Models
**一句话点评**：用 harness 调度冻结基础模型做物理预测，通过程序选择与工具扩展降低调用成本，属于 world model 与 Agent 框架结合。
原文：https://arxiv.org/abs/2612.44233v1

### 10. [arXiv] d3LLM-v2: Ultra-Fast Agentic Diffusion LLM via Reward Gating and Online Distillation
**一句话点评**：面向 agentic 场景的 diffusion LLM 在线训练方法，处理多轮交互下的精度-并行度权衡，属于 diffusion 模型与 Agent 交叉。
原文：https://arxiv.org/abs/2612.44293v1

### 11. [arXiv] Gradient-Guided Fine-Tuning
**一句话点评**：用参考答案梯度识别敏感方向并做激活对齐的 SFT 改进方法，属于 LLM 后训练技巧。
原文：https://arxiv.org/abs/2612.44613v1

### 12. [arXiv] A Few Advantage Signs Can Make or Break On-Policy Distillation
**一句话点评**：揭示 on-policy distillation 中教师优势符号的少数翻转即可决定成败，属于 LLM 训练/蒸馏技巧的重要诊断。
原文：https://arxiv.org/abs/2612.44503v1

### 13. [arXiv] ReDAPT: Recurrent Depth Adaptation for Large Reasoning Models
**一句话点评**：两阶段将非循环 Transformer 转为循环深度模型以增强推理，属于 reasoning model 与后训练技巧。
原文：https://arxiv.org/abs/2612.44397v1

### 14. [arXiv] SEAMS: Harness Self-Evolution with Adaptive Modification Scope
**一句话点评**：让 agent harness 与其修改范围协同自演化，属于 Agent 框架优化方向。
原文：https://arxiv.org/abs/2612.44407v1

### 15. [arXiv] AFORTS: Reflective Tree Search with Pareto Guidance for Agentic Workflow Optimization
**一句话点评**：用反思式树搜索与 Pareto 引导优化 agentic workflow，属于 Agent 框架与多步执行优化。
原文：https://arxiv.org/abs/2612.44590v1
