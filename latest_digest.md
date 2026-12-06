# AI x Bio 每日情报

> 生成时间 2026-12-06 08:24，由 DeepSeek 精筛。

## 今日重点

### 1. [Nature] A general framework for modelling realistic protein evolution in time
**一句话点评**：PEINT 用深度学习建模整条蛋白序列随时间演化的过程，同时服务于系统发育推断与蛋白工程，是蛋白语言模型/进化建模方向值得关注的新框架。
原文：https://www.nature.com/articles/s41586-026-11370-1

### 2. [arXiv] Towards Training Your Language Flow Model from Scratch
**一句话点评**：给出从零训练语言 flow model 的可扩展配方（FLUNG 8B，variational flow matching），并在受控对比中显示 flow 模型在并行解码下比离散 diffusion 更稳健，属于 flow matching 技术迭代的重要参考。
原文：https://arxiv.org/abs/2612.06003v1

### 3. [arXiv] Diffusion Adaptation Under Distribution Shifts via Distributionally Robust Optimization
**一句话点评**：针对扩散模型微调在分布偏移（含蛋白 backbone 类别比例变化）下的脆弱性，提出分组分布鲁棒生成优化 GDRGO，对分子/蛋白生成的下游适配有直接借鉴意义。
原文：https://arxiv.org/abs/2612.06059v1

### 4. [arXiv] Chance-Constrained Flow Optimization
**一句话点评**：把 flow/diffusion 的 steering 从“平均奖励”推广到“满足条件的概率约束”，是生成模型可控优化的方法学推进。
原文：https://arxiv.org/abs/2612.05770v1

### 5. [arXiv] Flow-based Slice Sampling
**一句话点评**：用 conditional flow matching 学习 slice 分布族，把 flow matching 引入贝叶斯采样，属于生成模型与采样算法的交叉技术迭代。
原文：https://arxiv.org/abs/2612.06030v1

### 6. [arXiv] Flow Neural Processes: Efficient Probabilistic Inference via Amortized Probability Flows
**一句话点评**：用 flow matching 统一神经过程的表达性与推断效率，是 flow-based 概率建模在函数分布学习上的扩展。
原文：https://arxiv.org/abs/2612.05828v1

### 7. [arXiv] LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration
**一句话点评**：利用 AdaLN 调制参数的低秩特性做免训练特征缓存，降低 DiT 推理显存开销，属于 diffusion 加速的工程向迭代。
原文：https://arxiv.org/abs/2612.06318v1

### 8. [arXiv] Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning
**一句话点评**：首个系统的视频 JEPA 预训练 scaling law 研究（5.5M–1.01B 参数、约 17 万小时视频），对 JEPA 路线的可扩展性判断有参考价值。
原文：https://arxiv.org/abs/2612.06223v1

### 9. [arXiv] Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours
**一句话点评**：给出低成本从零训练视频 diffusion world model 的配方（压缩 latent + 因果 diffusion），world model 方向的可复现性进展。
原文：https://arxiv.org/abs/2612.06312v1

### 10. [arXiv] Learning to Learn Experiential Knowledge
**一句话点评**：研究把任务轨迹转化为可复用文本知识、并从后续任务结果学习记忆更新策略，属于 LLM 经验学习/后训练技巧范畴。
原文：https://arxiv.org/abs/2612.06319v1

### 11. [Nature Machine Intelligence] Multi-large language model systems exhibit robust semantic collapse
**一句话点评**：多 LLM 闭环对话出现“词汇扩张但语义收窄”的语义坍缩，且 13 种干预均无法可靠逆转，对多智能体系统的行为研究有警示意义。
原文：https://www.nature.com/articles/s42256-026-01345-2

### 12. [arXiv] Waiting for Gödel: Do Self-Improving Agents Improve at Improving?
**一句话点评**：区分自改进 agent 的“编辑者/目标”两种角色，指出基准加速不能可靠指示递归自改进能力，是 agent 行为研究的方法论反思。
原文：https://arxiv.org/abs/2612.06167v1
