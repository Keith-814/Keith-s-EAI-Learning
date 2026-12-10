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
excerpt: "从动作接口、模型后训练与递归自我改进三条路线梳理 Robot-Use Agent，收录 11 篇预印本和 1 项公开项目结果。"
---

Robot-Use Agent（RUA）让通用语言模型或视觉语言模型（VLM）参与机器人闭环决策。模型读取指令、相机图像和机器人状态，输出一个动作目标、一次工具调用或一段可执行程序。控制器或底层策略执行动作，再把图像、状态和执行结果交给模型，供它检查进度并决定下一步。运行时框架（harness）负责组织这轮交互，包括模型可见的观测、可调用的动作接口，以及执行后返回的信息。

本文聚焦三个问题。第一，固定模型时，接口和观测设计怎样改变它的控制能力。第二，机器人交互经验怎样通过后训练进入模型权重。第三，试错经验怎样写入任务程序、工具库或运行规则，供后续运行复用。正文收录 11 篇预印本和 1 项公开项目结果，数字以所引版本和评测设置为准。

## 一、Harness 与接口设计

### 1. JustRUA: A Controlled Study of GPT-6 Robot-Use Agents（2026，arXiv preprint）

研究以 RoboDojo 的官方 harness 为起点，固定 GPT-6 Astra，逐项改变交互循环、动作接口、经验复用和场景几何。最终配置保留完整的单次任务历史，每次运动最多执行 20 个控制步，向模型提供夹爪读数和由 RGB 估算的深度，并允许模型用代码从像素求三维坐标。

在作者选取的 RoboDojo 仿真评测集上，保留历史和限制单次运动步数将任务评分从 **29.7 提到 38.0**。加入几何信息和相关改动后，最终评分为 **50.3**。这里的评分会给部分完成的任务进度计分。评测集来自作者的测试记录，布局权重与官方榜单口径有差异，每个配置在该集合上只跑一次。 [论文 v1，§2.4、§3、§5、§8][justrua] · [项目主页][justrua-project] · [代码][justrua-code]

### 2. RUIBench: What Makes a Good Robot-Use Interface?（2026，arXiv preprint）

RUIBench 用 30 项操作任务测试世界知识、上下文学习、场景探索、动态交互和富接触操作。配套 RUIKit 在共享感知与控制的条件下，将六种动作抽象与两种交互形式组合成 12 种固定接口，另设一种由智能体自行选择的接口。这使作者可以比较同一模型逐步发出动作和生成多动作程序时的表现。

在仿真主实验中，仅改变接口，Claude Code（Claude Opus 5.5）的成功率就从 **45.3% 变到 80.7%**。在失败的评测回合里，Claude Code 和 Codex 分别有 **82.1%** 和 **70.9%** 仍声称任务已完成，反映了动作执行反馈与整项任务验收之间的差距。真机子实验只覆盖一台机械臂上的五项任务，接口在仿真中的相对优势也会随真机反馈条件改变。 [论文 v1，§4、§5、表 3、表 6][ruibench] · [项目主页][ruibench-project]

### 3. Robo-Harness K1: Harnessing Robot-Use Agents via Perception Augmentation（2026，arXiv preprint）

K1 让模型主动查询三维信息。模型可以用文字定位候选物体区域，从深度与相机标定估计空间位置，跟踪图像锚点，或查看投影到图像上的抓取候选。图像与数值结果一起回到模型，由模型根据当前观测决定是否复测、移动或抓取。工具测量的是可见表面，遮挡或跟踪失效时需要重新获取观测。

在同一组 **60 个 LIBERO-PRO 仿真配置**上，GPT-6 Astra 从 RGB 接口的 **38/60（63.3%）** 提升到 K1 的 **56/60（93.3%）**。论文另外报告了 Gemini 搭配 K1 在 180 个配置上的 **139/180（77.2%）**，两组实验覆盖的初始状态数量不同。K1 的收益依赖可靠的区域定位、深度和标定，长程双臂协同仍有失败案例。 [论文 v2，§3、§4.2、附录 C][k1]

### 4. PyRUA-Lean（2026，arXiv preprint）

PyRUA 是 Python for Robot-Use Agents 系列。Lean 版本让模型生成 Python 代码单元，在同一个任务回合内保留变量和函数。运动、感知以及已有 VLA 策略都可以作为原语被代码调用。一次模型调用可以完成一组操作并根据执行结果在本地分支、检查或重试，只把程序请求的图像和状态传回模型。

在 LIBERO-PRO、RoboTwin 2.0、RoboCasa365 的 **700 个仿真任务实例**上，代码执行与逐次工具调用使用相同的 GPT-6 Astra 和底层原语，并采用相同的模型调用预算。整体成功率由 **63.1% 升到 71.7%**，提高 8.6 个百分点。在双方都完成的实例上，模型调用减少 **49%**，输入 token 减少 **65%**。这些节省量随任务结构而变，计算总成本还需纳入失败回合。 [论文 v2，§3、§6][pyrua] · [项目主页][pyrua-project] · [代码][pyrua-code]

**零样本运行。** 在论文单独报告的 RoboDojo RGB 仿真实验中，固定 GPT-6 Astra 在线编写代码，使用运动、夹爪和感知原语，无需针对这些任务做示教或权重更新。该次评测覆盖 42 项任务和一个评测种子，共 2,100 回合，官方口径的五个能力维度平均成功率为 **51.62%**，任务评分为 **58.20**。这是在线控制的结果。论文另外用 GRPO 训练 PyRUA-Lean Coder v0.1-4B，训练使用 45 个 LIBERO-PRO 实例，4B 模型在 655 个未见实例上的成功率由 **18.8% 升到 44.1%**。 [论文 v2，§4–5][pyrua] · [RoboDojo RGB 评测记录][pyrua-rgb]

### 5. Body and Soul: Decoupling Robotic Brain and Policy with RoboHarness-Zero（2026，arXiv preprint）

RoboHarness-Zero 研究零样本任务监督。冻结的 VLA 默认接收完整指令并连续控制机器人，VLM 根据相机图像规划和检查子阶段。当进度停滞或发现目标偏离时，VLM 先改写指令，必要时通过通用运动原语短暂接管，随后把控制权交还 VLA。监督规则在不同 VLA 间复用，接入新策略仍需要接口适配和一次自动校准，用于估计技能成功率与执行时间。

在 **200 个 RoboCasa365 仿真场景**中，GPT-6 Astra 监督将冻结的 Xiaomi-Robotics-1 成功率从 **57.5% 提到 70.5%**。按相同场景配对，原本成功的 115 个场景保留 **104** 个，原本失败的 85 个场景挽回 **37** 个，净增 26 个成功。另四种冻结策略在共享的 50 场景子集上各提高 **8–10 个百分点**。这里的零样本指无需为新任务准备专门示教或脚本，恢复手段的有效性仍受底层策略和接管工具限制。 [论文 v1，§3、§4.2–4.7][robozero] · [项目主页][robozero-project] · [代码][robozero-code]

## 二、开放模型与后训练（SFT/RL）

### 6. PEAR: Training Reasoning Models in Simulation to Natively Use Real Robots（2026，arXiv preprint）

PEAR 是机器人智能体后训练引擎（Post-training Engine for Agentic Robotics）。它用仿真中的多轮机器人使用强化学习（RURL）训练 Qwen3.8-27B，每个回合以任务成败作为奖励，训练全程无需示教。每轮模型读取相机和机器人状态，直接输出下一步末端执行器位姿，由逆运动学与控制器执行。仿真与真机沿用同一种位姿接口。

在 LIBERO 上，论文报告从基座模型的 **1.6%** 提升到四个套件训练后的 **74.4%**。研究随后在 RoboDojo 的两个仿真任务上继续训练，将最终模型部署到未用于训练的双臂 YAM 真机。对这两个任务的 **30 次真机试验**，最终模型成功 **18 次（60%）**，仅经过 LIBERO 训练的版本成功 7 次，基座模型成功 0 次。训练覆盖两套仿真环境，每步动作前的长推理限制了响应速度。 [论文 v2，§3、§4.1、§4.4、§5、附录 G][pear] · [项目博客][pear-blog] · [代码与模型入口][pear-code]

### 7. CaPtain: Post-Training Open Robot-Use Agents with a Physics Critic（2026，arXiv preprint）

CaPtain 先让 Qwen3.5-4B 在目标 harness 内通过监督微调（SFT）学习示范轨迹，再做多轮强化学习。训练时，物理评论家读取仿真器中的物体位姿、抓取状态等特权信息，用每次请求前后预测成功率的变化为动作分配信用。评测时模型依据 RGB-D 在线估计与工具反馈行动，训练用评论家被移除。

在 LIBERO 的留出初始状态上，按环境判定的成功率从 SFT 的 **55.4%** 提升到 RL 后的 **73.8%**。如果另外要求模型在完成后主动调用结束接口，严格成功率为 **67.5%**。论文在 LIBERO-PRO 的三个扰动套件上报告 **78.5%**。该训练方法依赖可从仿真器读取的物理状态，论文中的真机例子主要展示迁移行为。 [论文 v2，§3、§4.1、§4.5][captain] · [项目主页][captain-project]

### 8. Fast-RUA: Post-Training a Real-Time Robot-Use Agent（2026，arXiv preprint）

Fast-RUA 用 3D 感知工具承担物体定位和几何测量，再让模型在持久化 Python 会话里组合感知和控制调用。研究从 Qwen3.8-27B 出发，先用 GPT-6 Astra 在仿真中生成的简短推理与代码轨迹做 SFT，并混合通用视觉问答数据，随后在 LIBERO 上做在线强化学习。

论文的 LIBERO **训练曲线**在 30 次 RL 更新后达到 **88.76%**。在独立的 RoboLab-120 仿真实验中，带相同工具框架的基座、SFT 和 SFT+RL 模型依次达到 **20.0%、42.1%、50.8%**。真机评测使用另一个在 SFT 阶段加入 RoboLab 仿真轨迹的检查点，在 Franka Research 3 上对五项未见真机任务各试十次，成功 **35/50（70%）**，同框架下基座模型为 **9/50（18%）**。论文的亚秒延迟计自提交观测到收到完整工具调用，整项任务还包含机器人运动和多轮交互。 [论文 v2，§3、§4.2–4.4、图 5、表 2][fastrua] · [官方源码][fastrua-code]

### 9. Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning（2026，arXiv preprint）

Neso 让模型根据图像和机器人状态直接输出末端执行器命令。Neso-27B 从 LIBERO-Spatial 的仿真交互中学习，将接近、抓取、抬起和放置等可由仿真器核验的进度用作奖励，并用树形课程按掌握程度逐步解锁完整任务。Neso-4B 先蒸馏轨迹，再用强化学习细化表现。

在训练所用任务套件的原始评测（LIBERO-Spatial Origin）中，Neso-27B 和 Neso-4B 分别达到 **70.6% 和 71.6%**。换到未用于训练的 LIBERO-Goal Origin 时，Neso-27B 为 **30.4%**。训练范围限于一个任务套件，多轮推理仍会限制快速或富接触操作。 [论文 v1，§2、§3、§5、表 1][neso]

## 三、自我改进与开发时智能体

递归自我改进（Recursive Self-Improvement，RSI）在这些工作里指用一轮轮执行结果改进外部程序或工具。智能体先写出程序或工具，运行后检查失败原因，再修改并复测。改进后的产物可以是某项任务的固定程序，也可以是部署时由模型继续调用的通用技能。两种产物对应不同的运行成本和泛化范围。

### 10. PyRUA-RSI（公开代码与评测记录）

PyRUA-RSI 沿用 PyRUA-Lean 的 RoboDojo 运行时和机器人工具。代码智能体在开发阶段对候选 Python 程序做仿真试验，保留表现较好的版本。评测时按任务名加载固定程序，程序仍可读取图像、机器人状态和 SAM3 分割结果，在本地根据观测分支执行，整个评测回合无需调用语言模型。

项目记录在用于开发的 **seed 0** 上报告平均成功率 **82.82%**、评分 **87.16**，覆盖 54 个任务配置、2,100 个回合。同一批固定程序在未用于开发的 **seed 2** 上达到平均成功率 **80.73%**、评分 **85.36**。这里验证的是已准备任务在新布局上的表现。部署前已按任务生成程序，评测时无需再让模型写一遍。 [项目实现][pyrua-rsi] · [评测记录][pyrua-rsi-results]

### 11. Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents（2026，arXiv preprint）

Robota-RSI 用编码智能体修改运行规则与可执行工具，模型权重保持固定。Harness 预训练在源任务上积累共享策略和代码库，巩固阶段把重复出现的工具组合、验证和恢复逻辑封装为原生技能。面向目标任务的 harness 后训练可以在继承这些技能的基础上继续调整运行策略。

在 RoboDojo 的 **34 个任务配置、340 个匹配开发回合**上，Opus 5.5 从无该 harness 的 **9.1%** 到使用预训练 harness 的 **38.5%**，再到巩固后的 **49.4%**。在两个学习版 harness 都成功的 101 个布局上，巩固后平均用时由 **10.12 分钟降至 6.81 分钟**，估算模型成本减少 **45.5%**。将巩固后的 harness 直接换到 PEAR，论文在同一批配置上报告成功率从 **2.1% 提高到 24.4%**。Opus 和 PEAR 对照使用开发时见过的布局，迁移到新初始状态的证据另见论文的 LIBERO-Long 实验。 [论文 v1，§3、§4.1–4.2、表 2、表 4][robota] · [项目主页][robota-project]

### 12. Kinex: One Self-Improving Agent for Every Robot（2026，arXiv preprint）

Kinex 通过模块化 ROS 2 设备接口、持久 Python 执行环境和技能层连接仿真及真机。并行试跑产生的经验有两种用途。**Code-as-Policy** 把某项任务编译成独立程序，部署时无需调用大模型。**Code-as-Skill** 把反复出现的做法提炼为可复用工具和技能，由模型在新任务中根据观测在线调用。

在 RoboCasa 的 50 项目标任务、100 个回合中，GPT-6.2 Astra 的零样本成功率随技能库积累由 **41% 升到 82%**。双臂 YAM 的真机实验在叠碗和立瓶两项任务上各试三个初始布局，仿真中提炼的任务程序无需改代码即完成 **6/6** 个布局。前者检验技能库在新任务上的复用，后者检验已知任务程序从仿真到真机的迁移。 [论文 v1，§4、§5.2、§5.4、图 8、表 2][kinex] · [项目主页][kinex-project] · [代码][kinex-code]

## 四、如何比较这些结果

| 读文献时关心的问题 | 可对照的工作 | 先核对的实验条件 |
| --- | --- | --- |
| 同一个模型，换接口后能做得更好吗 | JustRUA、RUIBench、K1、PyRUA-Lean | 控制器与原语是否相同，比较的是任务评分还是整项成功，成本是否含失败回合 |
| 面对新任务，底层策略能否保留原有能力 | RoboHarness-Zero | 新任务是否有专门准备，使用相同场景配对时保留了多少原成功、挽回了多少原失败 |
| 后训练让模型学会了什么 | PEAR、CaPtain、Fast-RUA、Neso | 哪些任务见于训练，哪些仅更换初始布局，哪些属于新任务、新基准或新机器人 |
| 把试错经验留在程序里，部署还需要多少推理 | PyRUA-RSI、Robota-RSI、Kinex | 是按任务加载程序还是在线调用通用技能，评测布局是否见过，推理成本对应哪个样本集合 |

“零样本”需要写出迁移的对象。PyRUA-Lean 的 RoboDojo 结果涉及不做任务专项训练的在线代码生成，RoboHarness-Zero 关注没有任务专门准备的 VLA 监督，PEAR 的真机数字对应仿真到真机，PyRUA-RSI 的留出种子对应已知任务的新布局。同样是 RoboDojo，部分完成评分、整项成功率、所选任务和评测种子也可能不同。可先比较论文内部的配对或消融结果，再依据实际控制需求阅读跨论文结果。

[justrua]: https://arxiv.org/abs/2611.16009v1
[justrua-project]: https://zefanw.github.io/JustRUA/
[justrua-code]: https://github.com/ZefanW/JustRUA
[ruibench]: https://arxiv.org/abs/2611.31115v1
[ruibench-project]: https://showlab.github.io/RUIBench/
[k1]: https://arxiv.org/abs/2609.29389v2
[pyrua]: https://arxiv.org/abs/2610.01939v2
[pyrua-project]: https://dagroup-pku.github.io/PyRUA-Lean/
[pyrua-code]: https://github.com/DAGroup-PKU/PyRUA-Lean
[pyrua-rgb]: https://github.com/DAGroup-PKU/PyRUA-Lean/blob/main/integrations/xpolicylab/evaluation/robodojo_summary_rgb.md
[robozero]: https://arxiv.org/abs/2611.30550v1
[robozero-project]: https://odessey159.github.io/roboharness-zero/
[robozero-code]: https://github.com/polyadic-research/roboharness0
[pear]: https://arxiv.org/abs/2611.18562v2
[pear-blog]: https://mit-han-lab.github.io/pear-blog/
[pear-code]: https://github.com/mit-han-lab/pear
[captain]: https://arxiv.org/abs/2610.40799v2
[captain-project]: https://waltstephen.github.io/captain/
[fastrua]: https://arxiv.org/abs/2612.06021v2
[fastrua-code]: https://github.com/roboterax/Fast-RUA
[neso]: https://arxiv.org/abs/2612.02557v1
[pyrua-rsi]: https://github.com/DAGroup-PKU/PyRUA-Lean/tree/main/integrations/xpolicylab/PyRUA_RSI
[pyrua-rsi-results]: https://github.com/DAGroup-PKU/PyRUA-Lean/blob/1bc5df91216b33c4860625331168cf65c14e7e21/integrations/xpolicylab/evaluation/robodojo_summary_rsi.md
[robota]: https://arxiv.org/abs/2612.13193v1
[robota-project]: https://robota-ai.github.io/robota-rsi/
[kinex]: https://arxiv.org/abs/2612.12448v1
[kinex-project]: https://kinex-agent.org/
[kinex-code]: https://github.com/stacx-lab/kinex
