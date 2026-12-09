---
layout: post
lang: zh-CN
title: "Robot-Use Agent (RUA) 文献调研"
date: 2026-12-09
author: Keith
categories: research
tags: [RUA, Agentic Robotics, Robot Harness, LLM, 文献调研]
toc: true
toc_depth: 3
excerpt: "按 harness 设计、模型后训练与自进化三类职责整理 11 项高价值 RUA 相关文献。"
---

Robot-Use Agent (RUA) 是一种新兴的机器人控制范式：不专门训练复杂的视觉-语言-动作 (VLA) 策略，而是将通用大模型（LLM/VLM）作为决策核心，通过特定的运行时框架（harness）接入感知与运动工具，直接在闭环中控制机器人完成任务。RUA 的核心是将电脑使用（Computer-Use）的智能体能力延伸至物理世界。

本文选取 11 项具有高方法论价值或性能标杆意义的文献进行深入梳理，按 RUA 的技术路线分成三类。实验数字沿用对应论文版本及其评测口径。

## 一、Harness 与接口设计

### 1. JustRUA: A Controlled Study of GPT-6 Robot-Use Agents（2026，arXiv preprint）

**解决的问题：** 前沿模型通过 Harness 驱动机器人时，不同研究往往同时修改设计，导致难以界定哪些架构决策真正带来了性能增益。

**主框架：** 将 RUA 系统拆解为 Harness、动作接口、经验重用、场景几何四个维度。通过逐项消融实验，评估各组件对 RoboDojo 性能的边际贡献。

**亮点：** 证实了「极简 Harness」的有效性：仅保留完整轨迹、早期停止和场景几何，GPT-6 Astra 成功率从 29.7% 升至 50.3%。

**局限：** 聚焦于特定基准，不同机器人平台下的迁移性有待验证。

[论文 v1][justrua] · [项目主页][justrua-project] · [代码][justrua-code]

### 2. RUIBench: What Makes a Good Robot-Use Interface?（2026，arXiv preprint）

**解决的问题：** 智能体感知与物理执行间的「翻译层」常被忽视。作者提出 RUI 设计是决定智能体可靠性的核心因素。

**主框架：** 开发 RUIKit 框架，覆盖 6 种动作抽象与 2 种交互形式，共 13 种接口。在包含世界知识、上下文学习、动态交互的 5 个 suites 上进行消融。

**亮点：** 揭示了「接口即性能」：仅更换接口，前沿模型成功率从 45% 升至 81%。发现了「验证缺口」，即智能体常在失败时仍宣称成功。

**局限：** 接口选择与智能体行为模式紧密耦合。

[论文 v1][ruibench] · [项目主页][ruibench-project]

### 3. Robo-Harness K1: Harnessing Robot-Use Agents via Perception Augmentation（2026，arXiv preprint）

**解决的问题：** VLM 难以将 2D 观测直接转化为 3D 物理操作所需的关系。

**主框架：** 将 3D 感知能力封装为工具：K1 提供区域接地、深度估计、视觉锚点和预投影抓取候选。

**亮点：** 在 LIBERO-PRO 上使 GPT-6 Astra 从 63.3% 提升至 93.3%。证实了感知增强对代理可靠性的重要性。

**局限：** 工具使用引入了感知模块的固有误差。

[论文 v2][k1]

## 二、开放模型与后训练（SFT/RL）

### 4. Training Reasoning Models in Simulation to Natively Use Real Robots (PEAR)（2026，arXiv preprint）

**解决的问题：** 强性能 RUA 目前多依赖闭源模型，而开源模型难以直接在物理机器人上达到同等智能。

**主框架：** 构建 PEAR，在仿真中通过 RURL（Robot-Use RL）训练 27B 推理模型，无需示教。

**亮点：** 泛化性极强：无需特定任务训练即可处理新指令。LIBERO 成功率从 1.6% 升至 74.4%，真机双臂成功率 60%。

**局限：** 仿真 RL 对奖励函数和环境物理一致性要求较高。

[论文 v2][pear]

### 5. CaPtain: Post-Training Open Robot-Use Agents with a Physics Critic（2026，arXiv preprint）

**解决的问题：** 小型开源 VLM 作为 RUA 时，无法完成自主决策。

**主框架：** 在 SFT 阶段引入读取 simulator privileged state 的「物理评论家」做逐步信用分配，在 RL 阶段 refines 智能体。

**亮点：** 4B 模型达到 73.8% (LIBERO) 和 78.5% (LIBERO-PRO)，超过许多 frontier-model agents。

**局限：** 依赖 privileged simulator state，对训练数据分布依赖较强。

[论文 v2][captain]

### 6. Fast-RUA: Post-Training a Real-Time Robot-Use Agent（2026，arXiv preprint）

**解决的问题：** RUA 实时性差：生成控制代码太慢，且长步长脚本无法应对中断。

**主框架：** 引入「动作-停止解耦」架构：Slow Planner 规划微动作原语，Fast Binary Quick Spotter 监控 RGB 进行异步停止()中断。

**亮点：** 交互耗时 < 1 秒，LIBERO 达到 88.76% 成功率，推理 wall-time 缩短 3 倍以上。

**局限：** 依赖 RL 调优，高性能 Spotter 的鲁棒性仍受环境复杂度影响。

[论文 v2][fastrua]

### 7. Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning（2026，arXiv preprint）

**解决的问题：** 如何高效地对 LLM 进行机器人使用能力的后训练。

**主框架：** 使用树状课程学习加速探索，通过可验证的任务进度解决稀疏奖励问题。

**亮点：** Neso-4B 在 LIBERO-Spatial 达到 71.6% 成功率。具备极强的扰动鲁棒性。

**局限：** 训练场景局限于特定仿真平台。

[论文 v1][neso]

### 8. RoMA: VLM as Universal Robot Policy via Environment Scaling（2026，arXiv preprint）

**解决的问题：** 大模型需要海量多样化的环境进行物理交互训练。

**主框架：** 自动合成 5,000 个带验证的模拟环境进行训练，不依赖外部机器人数据。

**亮点：** 实现了 Universal Robot Policy，LIBERO-Pro 达到 56.07% (Spatial 70.8%)，零样本迁移至真机。

**局限：** 计算资源需求高。

[论文 v1][roma]

## 三、自我改进与开发时智能体

### 9. Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training（2026，arXiv preprint）

**解决的问题：** 模型权重不动，通过递归优化 Harness 提升执行效率。

**主框架：** 预训练策略与工具库 → 巩固技能包 → 后训练阶段为每个任务通过执行反馈调整策略。

**亮点：** RoboDojo 上 Opus 5.5 从 9.1% 升至 49.4%。部署阶段模型 cost 降低 45.5%。

**局限：** 需要额外的「练习期」算力。

[论文 v1][robota] · [项目主页][robota-project]

### 10. Kinex: One Self-Improving Agent for Every Robot（2026，arXiv preprint）

**解决的问题：** 跨形态机器人如何共享一个智能体，且实现部署阶段的零 LLM 调用。

**主框架：** Code-as-Policy（蒸馏为独立程序）和 Code-as-Skill（蒸馏为可复用工具库）。

**亮点：** 在多种embodiment间共享 harness，保证成功率的同时降低部署延迟。

**局限：** 工具库泛化能力受初期训练场景覆盖度限制。

[论文 v1][kinex]

### 11. Cléo: From Robot-Use To Robot-Dev Agents（2026，arXiv preprint）

**解决的问题：** 将推理算力前移，让机器人成为开发主体。

**主框架：** 智能体自主建立仿真环境、生成数据、训练策略、循环迭代。

**亮点：** 实现了完整的机器人开发闭环，无需人类 demo，且最终策略具备高频响应能力。

**局限：** 开发周期较长，需要稳健的自动化验证机制。

[论文 v1][cleo]

---

[justrua]: https://arxiv.org/abs/2611.16009v1
[justrua-project]: https://zefanw.github.io/JustRUA
[justrua-code]: https://github.com/ZefanW/JustRUA
[ruibench]: https://arxiv.org/abs/2611.31115v1
[ruibench-project]: https://showlab.github.io/RUIBench
[k1]: https://arxiv.org/abs/2609.29389v2
[pear]: https://arxiv.org/abs/2611.18562v2
[captain]: https://arxiv.org/abs/2610.40799v2
[fastrua]: https://arxiv.org/abs/2612.06021v2
[neso]: https://arxiv.org/abs/2612.02557v1
[roma]: https://arxiv.org/abs/2611.41797v1
[robota]: https://arxiv.org/abs/2612.13193v1
[robota-project]: https://robota-ai.github.io/robota-rsi/
[kinex]: https://arxiv.org/abs/2612.12448v1
[cleo]: https://arxiv.org/abs/2612.07934v1
