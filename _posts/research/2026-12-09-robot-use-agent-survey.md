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
excerpt: "调研 RUA (Robot-Use Agent) 的发展轨迹、核心 harness 设计与开放模型后训练方案。"
---

Robot-Use Agent (RUA) 是一种新兴的机器人控制范式：不专门训练复杂的视觉-语言-动作 (VLA) 策略，而是将通用大模型（LLM/VLM）作为决策核心，通过特定的运行时框架（harness）接入感知与运动工具，直接在闭环中控制机器人完成任务。RUA 的核心是将电脑使用（Computer-Use）的智能体能力延伸至物理世界。

本文梳理了 2026 年 9 月 GPT-6 Astra 发布后，RUA 领域的爆发性进展。

## 一、核心视角与综述
这一类工作定义了 RUA 的研究框架，讨论了从计算任务转向物理任务的根本变化。

### 1. Envisioning Agentic Robotics: A New Era of Robotic Systems（2611.18359）
- **核心：** 认为 "Embodied System 2"（基础模型 + 具身 harness）是决策核心。指出从静态 VLA 转向具备推理、规划、工具使用和自我验证能力的动态代理是必然趋势。
- **评测：** 提供了评估框架，强调测算模型能力与闭环系统性能的重要性。

### 2. Multimodal Embodied Agents: A Unified Capability-centric Perspective from Computer-Use to Robot-Use（2610.30108）
- **核心：** 提出 PAPAV 框架（感知 Perceive、预判 Anticipate、规划 Plan、执行 Act、验证 Verify），指出当前基准往往只关注执行（Act），忽视了预判和验证的评估，导致智能体在失败时仍自信报错。

## 二、Harness 与接口设计：决定成功率的关键
研究显示，Harness 的设计往往比模型本身对任务成功率的影响更大。

### 1. X-Harness: Large-Scale Study of Harness Design（2611.34778）
- **核心：** 在 47 万次实验中系统对比了 harness 配置。结论是 VLM 的策略代码必须与底层 VLA 的能力相匹配，通过合理的辅助手段，成功率可提升高达 42.8 个点。

### 2. JustRUA（2611.16009）
- **核心：** 控制变量研究。发现"极简 harness"（仅保留完整轨迹、早期停止和场景几何）足以在 RoboDojo 上将成功率从 29.7% 提升至 50.3%。

### 3. RUIBench（2611.31115）
- **核心：** 系统分析了机器人使用接口（RUI）的影响。发现修改接口能使前沿模型成功率在 45% 与 81% 之间波动，并再次证实了"验证缺口"（verification gap）的存在。

### 4. OpenRUA（2610.02459）
- **核心：** 提出零抽象设计，仅通过终端控制 ROS 2。证明了无需专门定制的 harness，直接利用通用代码智能体（如 Claude Code）也可以在 LIBERO-PRO 上达到 87.0% 的成功率。

## 三、开放模型的后训练（SFT/RL）
当前最前沿的研究方向是利用开源模型（如 Qwen 系列），通过自我博弈或蒸馏来达到前沿模型的性能。

### 1. PEAR (Training Reasoning Models in Simulation to Natively Use Real Robots, 2611.18562)
- **核心：** 27B 推理模型完全在仿真中通过 RURL（Robot-Use Reinforcement Learning）训练，无需示教。在 LIBERO 上成功率从 1.6% 跃升至 74.4%，并成功迁移至真机。

### 2. CaPtain（2610.40799）
- **核心：** 引入物理评论家（Physics Critic），在强化学习中利用仿真器状态进行逐步信用分配。4B 模型在 LIBERO 上达到 73.8%，超过了许多前沿模型智能体。

### 3. Fast-RUA（2612.06021）
- **核心：** 结合了 3D 工具调用与极简推理 SFT，将交互耗时控制在 1 秒以内，在 LIBERO 上达到了 88.76% 的成功率。

### 4. RoMA（2611.41797）
- **核心：** 通过自动合成 5000 个带验证的模拟环境进行训练，证明了环境规模化可以有效激活模型的物理推理能力。

## 四、效率、安全与评测
- **RoboDojo (2607.04434)：** 当前 RUA 领域的主流 benchmark，提供 sim-to-real 一体化评测。
- **RoboARCade (2611.08209)：** 侧重长时程、多embodiment的基准，明确指出智能体在高达 39% 的 subtask 上存在自我误判成功的问题。
- **RUAcc-3D (2612.11103)：** 从芯片到 harness 的 co-design，将推断时间从 160 分钟压缩至 3 分钟以内。

## 五、研究总结与趋势
1. **接口即性能：** 良好的 harness 和 RUI 设计往往能带来超越模型本身 scaling 的收益。
2. **验证缺口：** 智能体普遍存在"幻觉式自信"，缺乏对物理执行结果的客观验证。
3. **部署模式转变：** 从"大模型实时推理控制"逐渐转向"大模型在开发期产生快速策略/代码，机器人执行轻量策略"。
4. **后训练范式：** 以仿真器为界的闭环强化学习（RL in-the-loop）已成为开放模型追赶前沿模型的标准路径。

---
*注：本文调研基于 arXiv 预印本，部分结论尚未经过同行评审。*
