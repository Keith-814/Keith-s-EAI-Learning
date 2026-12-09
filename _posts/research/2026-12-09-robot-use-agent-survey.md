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
excerpt: "按 harness 设计、模型后训练与自进化三类职责整理 12 项 RUA 相关文献。"
---

Robot-Use Agent (RUA) 是一种新兴的机器人控制范式：不专门训练复杂的视觉-语言-动作 (VLA) 策略，而是将通用大模型（LLM/VLM）作为决策核心，通过特定的运行时框架（harness）接入感知与运动工具，直接在闭环中控制机器人完成任务。RUA 的核心是将电脑使用（Computer-Use）的智能体能力延伸至物理世界。

本文按 RUA 的核心技术路线分成三类，选取 12 项代表性文献进行详细梳理。实验数字沿用对应论文版本及其评测口径。

## 一、Harness 与接口设计

这一类关注如何将大模型的能力高效转化为物理动作，回答的是如何通过设计接口（RUI）来降低规划负担与提升动作可靠性。

### 1. JustRUA: A Controlled Study of GPT-6 Robot-Use Agents（2026，arXiv preprint）

**解决的问题：** 前沿模型通过 Harness 驱动机器人时，不同研究往往同时修改设计，导致难以界定哪些架构决策真正带来了性能增益。作者旨在通过受控实验拆解 Harness 设计。

**主框架：** 将整个 RUA 系统拆解为 Harness、动作接口、经验重用、场景几何四个维度。作者从官方 L3 Harness 出发，逐项消融。固定动作接口为离散化原语，引入 RGB 转深度估计作为几何增强。

**亮点：** 实验证明极简设计足以通过基准。仅保留完整轨迹、早期停止和场景几何，GPT-6 Astra 在 RoboDojo 上的成功率从 29.7% 升至 50.3%。证实了不需要复杂的策略学习或任务特定调优，仅靠架构微调即可带来显著增益。

**局限：** 研究聚焦于特定基准，不同机器人平台下的迁移性有待验证。

[论文 v1][justrua] · [项目主页][justrua-project] · [代码][justrua-code]

### 2. RUIBench: What Makes a Good Robot-Use Interface?（2026，arXiv preprint）

**解决的问题：** 智能体感知与物理执行间的「翻译层」常被忽视。作者提出 RUI 设计是决定智能体可靠性的核心因素，并尝试量化不同接口对性能的影响。

**主框架：** 开发 RUIKit 框架，覆盖 6 种动作抽象与 2 种交互形式，共 13 种接口。在包含世界知识、上下文学习、动态交互的 5 个 suites 共 30 个任务上进行大规模消融。

**亮点：** 揭示了「接口即性能」：仅更换接口，前沿模型成功率从 45% 升至 81%，微调后的 4B 模型从 13% 升至 47%。发现了「验证缺口」，即智能体常在失败时仍宣称成功。

**局限：** 接口选择与智能体行为模式紧密耦合，很难脱离模型架构讨论接口优劣。

[论文 v1][ruibench] · [项目主页][ruibench-project]

## 二、开放模型与后训练（SFT/RL）

这一类关注如何利用开源模型，通过仿真环境中的强化学习或蒸馏，获得超越前沿模型的自主性。

### 3. Training Reasoning Models in Simulation to Natively Use Real Robots (PEAR)（2026，arXiv preprint）

**解决的问题：** 强性能 RUA 目前多依赖闭源模型，而开源模型难以直接在物理机器人上达到同等智能。

**主框架：** 构建 PEAR（Post-training Engine for Agentic Robotics），在仿真中通过 RURL（Robot-Use RL）训练 27B 推理模型，无需示教。模型通过 COT 思考生成末端位姿。

**亮点：** 在 LIBERO 上成功率从 1.6% 跃升至 74.4%，逼近 GPT-6 Astra。真机双臂成功率 60%。表现出极强的泛化性：无需特定任务训练即可处理新指令。

**局限：** 仿真 RL 对奖励函数和环境物理一致性要求较高，sim-to-real gap 虽被证明存在，但对不同机器人形态的通用性有待进一步扩大。

[论文 v2][pear]

### 4. CaPtain: Post-Training Open Robot-Use Agents with a Physics Critic（2026，arXiv preprint）

**解决的问题：** 小型开源 VLM 作为 RUA 时，无法完成自主决策，通常需要 VLA 技能辅助，难以实现端到端的自主决策。

**主框架：** CaPtain-Harness 仅暴露低级感知与运动原语。在 SFT 阶段通过读取 simulator privileged state 的「物理评论家」做逐步信用分配（Multi-turn RL）。

**亮点：** 4B 模型达到 73.8% (LIBERO) 和 78.5% (LIBERO-PRO)，超过了许多 frontier-model agents。其 RL  gains 在不同干扰环境下稳健（+17.6 至 +21.2 个点）。

**局限：** 依赖 privileged simulator state 作为 critic 的输入，这些信息在真机部署时不存在，虽然 critic 仅在训练阶段使用，但对训练数据的分布有较强依赖。

[论文 v2][captain]

## 三、自我改进与开发时智能体

为了解决推理延迟，将智能体的推理算力前移到「开发阶段」，沉淀出无需在线 LLM 推理的高效执行程序。

### 5. Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents（2026，arXiv preprint）

**解决的问题：** 模型权重不动，通过递归优化 Harness 本身；RoboDojo 上 Opus 5.5 从 9.1% 升至 49.4%。

**主框架：** 预训练学习统一策略与工具库 → 巩固（Consolidation）将工具组合与检查恢复机制打包为技能 → 后训练阶段为每个任务通过执行反馈调整策略。

**亮点：** RoboDojo 上 Opus 5.5 成功率从 9.1% 升至 49.4%。部署阶段不仅模型 cost 降低 45.5%，速度提升 1.49 倍。

**局限：** 需要额外的「练习期」投入，计算预算需要在开发周期内进行分配。

[论文 v1][robota] · [项目主页][robota-project]

---

[justrua]: https://arxiv.org/abs/2611.16009v1
[justrua-project]: https://zefanw.github.io/JustRUA
[justrua-code]: https://github.com/ZefanW/JustRUA
[ruibench]: https://arxiv.org/abs/2611.31115v1
[ruibench-project]: https://showlab.github.io/RUIBench
[pear]: https://arxiv.org/abs/2611.18562v2
[captain]: https://arxiv.org/abs/2610.40799v2
[robota]: https://arxiv.org/abs/2612.13193v1
[robota-project]: https://robota-ai.github.io/robota-rsi/
