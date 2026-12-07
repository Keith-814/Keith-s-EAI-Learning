---
layout: post
lang: zh-CN
title: "VLA Harness 与部署时智能文献调研"
date: 2026-12-07
author: Keith
categories: research
tags: [VLA, VLM, Robot Harness, 机器人操作, 具身导航, 文献调研]
toc: true
toc_depth: 3
excerpt: "整理冻结 VLA 的任务编排、技能交接、失败恢复、执行经验复用与策略训练，共 20 篇相关文献。"
---

把一个已经训练好的视觉语言动作模型（VLA）接入机器人后，仍要决定它该操作哪个物体、从什么状态开始接管、如何确认动作完成，以及失败后怎样恢复。在本文中，harness 指连接规划器、执行器和环境反馈的运行时框架。以桌面分拣为例，规划器可以先确认目标和容器，由几何控制器把机械臂移到合适的抓取位置，再调用冻结 VLA 完成接触操作。抓取结束后，系统检查物体是否已被夹住，再决定搬运或重新摆位。

本文覆盖原清单的 14 组、共 20 篇预印本，以 Harness VLA 为主线，按照仓库《声音驱动机器人文献调研》的写法记录每篇的研究问题、亮点和主框架。实验数字沿用对应论文版本及其评测口径。下表中的分组与文末的横向比较是本文的整理。

| 研究环节 | 要回答的问题 | 代表工作 |
| --- | --- | --- |
| 运行时编排 | 谁决定目标、何时发出动作、谁判断完成 | Harness VLA、RoboHarness-Zero、ANCHOR、ManipISA、SCAR |
| 交接与分布变化 | 哪些起点适合 VLA，观测和实际运动发生变化时怎样适配 | Capability Regions、Skill Envelope、World-as-Prompt、ReGround |
| 经验复用与在线恢复 | 哪些记录有助于下一步，故障后应修改哪一层 | CARE-VLA、VLCP、ASPIRE、GigaEvo-Robotics、ReSkill |
| 能力获得与对齐 | 怎样把经验转化为感知技能、规划器、VLA 或全身控制能力 | Harness²、ATLAS、InSync、H2E、PAT |
| 部署时综述 | 怎样沿执行时序比较这些机制 | Beyond Static Policies |

## 1. 运行时编排与状态验证

### 1.1 Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents（2026，arXiv preprint）

**解决的问题。** 冻结 VLA 擅长熟悉的局部接触操作，但当目标改绑、物体换位或任务需要多个技能串联时，直接执行整条轨迹容易沿用训练时的行为。解析控制原语适合自由空间运动、摆位和释放，在不规则抓取、受限放置和关节物体操作中则有不同的能力边界。

**主框架。** 任务描述、RGB-D 与本体状态 → 规划器读取任务专用记忆和全局记忆 → 通过文件交换一条 JSON 原语调用 → 环境执行并写回新观测和记录 → 规划器检查、继续或重新摆位后重试。任务专用记忆存储参考种子中的成功命令轨迹，全局记忆存储可复用的成功规则与失败模型。固定原语库把冻结 VLA 暴露为可重试的 `VLA ACT`，同时提供 `MOVE TO`、`SET GRIPPER`、`RELEASE` 等解析原语。附录 A 描述文件式 REPL，附录 B 列出各环境可用的原语与后端，附录 E 给出共用提示模板及任务预算和重置约束。严格评测中禁用场景重置。

**亮点与实验。** 规划器先把机器人摆到适合局部接触的状态，再让冻结 VLA 抓取或操纵，随后用解析原语完成可明确表达的运动。失败时可调整位姿再调用 VLA。下表按 v5 PDF 记录，CC 指 Claude Code。

| 评测 | 原文结果 | 评测口径 |
| --- | --- | --- |
| 标准 LIBERO（Table 2） | 直接运行同一 πRLinf 为 95.3%，Harness VLA（CC）为 96.0% | 四个套件各 10 任务 × 10 种子 |
| LIBERO-Pro（Table 3） | πRLinf 为 50.0%，Codex 为 72.1%，CC 为 82.4% | 指令重定向 T 和位置交换 S 共八组，各 100 次。RATS 为 43.8%，其平均值只覆盖六组。摘要的 +38.6 个百分点采用 CC 与该外部基线，完整同协议下 CC 对直接 πRLinf 为 +32.4 个百分点 |
| RoboCasa365（Table 4） | RLDX-1 为 30.0%，Codex 为 57.2%，CC 为 48.8% | 每任务一个参考种子用于准备，五个留出种子用于评测，共 250 次。这里采用表中数值，摘要和正文另写 Codex 57.1%、+27.1 个百分点，正文另写 CC 48.6%。差异原因待核实 |
| LIBERO-Pro Goal 严格零样本（Table 5） | CC 在位置交换和指令重定向上分别为 31.0% 和 79.0%。Cap-X 为 25.6% 和 16.8% | 每任务 10 个种子，移除目标设置对应的任务与全局记忆。Table 3 的对应少样本结果均为 87.0% |
| RoboTwin C2R（Table 6） | 直接 LingBot-VLA 为 50.4%，Codex 为 58.0%，CC 为 58.4% | 50 个任务 × 5 个随机种子。使用干净场景的参考轨迹，随机化场景上无需再做任务准备，LingBot-VLA 经后训练后在两种比较设置中均冻结 |
| LIBERO-Pro Flash（Table 7，附录 G） | Codex 高推理 78.50%，无推理 62.50%，Flash 72.63%（581/800） | 独立于 Table 3 的批次。Flash 在报告用的同批种子中选最佳任务卡，缺卡计失败。56.17 秒是源轨迹的工具耗时，529.23 秒和 344.17 秒是 Codex 规划耗时，两种口径无法推出端到端加速 |
| GPT-6 Astra 补充实验（附录 H，Table 21–22） | LIBERO-Pro 92.63%（741/800），RoboCasa365 59.20%（148/250），后者的未见复合任务为 42.50% | Codex 使用 GPT-6 Astra、低推理设置，沿用各基准主实验协议 |

附录 F 的 Table 19–20 统计操作原语调用。LIBERO、RoboCasa365、RoboTwin C2R 的 `VLA ACT` 占比分别为 15.8%、35.3%、47.4%，这是调用次数口径。Figure 8 展示双 Franka 上的目标改绑、顺序放置、按可见标记分配物体和抓取失败后重试。

**局限。** Flash 适用子目标顺序固定、空间锚点可定位、异常可由预设检查与重试处理的任务。真机案例由人工重置场景及确认成功，Figure 8 的证据是定性演示。任务记忆和规划器选择都会影响收益，评测时应和底层 VLA 的变化分别记录。

[论文 v5 PDF][harness] · [项目主页][harness-project] · [RPent 代码][harness-code]

### 1.2 Body and Soul: Decoupling Robotic Brain and Policy with RoboHarness-Zero（2026，arXiv preprint）

**解决的问题。** 单项动作熟练的 VLA 仍会选错目标或丢失任务进度。作者关心的是管理规则能否跨任务和底层策略复用，以及介入时会破坏多少原本成功的执行。

**主框架。** VLM 规划和监控 → 冻结 VLA 连续控制 → 停滞或目标偏移时改写指令 → 必要时用通用运动原语运行短代码 → 将控制权交还 VLA。每种策略使用接口适配器和自动测得的技能配置。

**亮点与局限。** 在 200 个 RoboCasa365 场景中，GPT-6 Astra 版本将 Xiaomi-Robotics-1 的成功率从 57.5% 提至 70.5%，保留 104/115 次原有成功并挽回 37/85 次失败。同一组规则在共享的 50 场景子集上为另外四种冻结策略分别增加 8–10 个百分点。横向迁移的证据来自这个较小的子集，新策略仍需探测技能成功率与耗时。 [论文 v1][robozero] · [项目][robozero-project] · [代码][robozero-code]

### 1.3 ANCHOR: An Executive Runtime Harness for Zero-Shot Vision-Language Navigation and Mobile Manipulation（2026，arXiv preprint）

**解决的问题。** 多阶段任务若依靠规划器在对话中记住当前状态、判断视觉定位并直接发出动作，错误目标可能持续影响后续执行。移动操作还要求底盘停留在既避障又允许近距离抓取的位置。

**主框架。** VLM 调用类型化语义原语 → 几何模块将图像与地图坐标转换成 3D 目标 → 动作前验证 → 可见性约束下的全身逆运动学或导航 → 动作后审计 → 程序更新任务清单与带不确定性的空间记忆。

**亮点与局限。** §IV Table II 的 R2R-CE 未见场景导航中，保持规划器骨干一致，成功率由 48.0% 提至 63.0%，SPL 由 33.57 提至 43.80。五个针对机器人本体改编的 OmniGibson 移动操作任务中，部分完成度平均 q-score 从 26.6% 提至 67.3%，采用 §IV 的表和正文口径，Figure 1 另标基线 27.3%，差异待核实。导航成功率与操作部分完成度各有独立含义。 [论文 v1][anchor]

### 1.4 Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents（2026，arXiv preprint）

**解决的问题。** 规划器调用更便宜的模型之后，连续的无效移动和重试仍可能抬高完成一件任务的成本。

**主框架。** LLM 给出几何目标和朝向 → 运行时解算运动并检查实际到达状态 → 每个代码单元最多执行一个改变机器人状态的原语 → 返回新图像和数值反馈供下一轮决策。

**亮点与局限。** RoboDojo 上，DeepSeek Flash/high 配合 ManipISA 达到 32.65% 成功率，DeepSeek Flash direct 为 1.92%，论文引用的 GPT-6 Astra direct 为 22.48%。ManipISA 配合 GPT-6 Astra 达到 57.14%。DeepSeek Flash/high 的每次成功 API 费用为 0.4592 美元，分子计入失败试验的 token 成本。原文评测是仿真，该费用口径覆盖模型调用。 [论文 v1][manipisa] · [代码][manipisa-code]

### 1.5 SCAR: Stage-Contracted Adaptation and Refinement of Executable Code Policies for Robot Manipulation（2026，arXiv preprint）

**解决的问题。** 上一阶段达到局部目标后，夹爪可能尚未释放，物体可能尚未稳定，下一阶段的物理执行条件仍未满足。

**主框架。** 技能注册表包含代码、类型化接口与状态谓词 → 阶段回执记录已验证的子目标 → 读取当前状态检查夹爪、物体归属和场景稳定性 → 执行记录保留进度与预算 → 从当前状态重规划受阻的后续阶段。

**亮点与局限。** RoboDojo-Sim 的 6,300 次初始试验中，针对技能和提示的修改配合选择性近成功重启，将宏平均成功率从 34.37% 提至 36.12%，增加 111 次成功（Table 2–3）。双臂 Cobot Magic 的 0/10 到 8/10 在人工引导的预评估改进后取得。论文还展示从单次遥操作示范得到按布局参数化的轨迹生成器。仿真数字包含重启收益，真机结果依赖前期改进。 [论文 v1][scar]

## 2. 交接状态与部署分布变化

### 2.1 Where Should VLA Policies Take Over? Learning Capability Regions for Handoff State Selection（2026，arXiv preprint）

**解决的问题。** 运动控制器可以到达物体附近的多个位置，冻结 VLA 的抓取成功率却会随接管位姿变化。

**主框架。** 执行候选位姿并验证已到达 → 收集冻结策略的抓取结果 → 用交叉注意力融合视觉语言特征、本体状态与候选位姿 → 以分类和成对排序监督训练评分器 → 选择最高分位姿，到达后交给 VLA。

**亮点与局限。** 十个固定 LIBERO-Object 换位场景中，π₀.₅、OpenVLA-OFT 和 GR00T N1.7 对应整任务成功率为 86.2%、55.0%、37.0%（Table 1），优于固定中心交接与直接执行。与历史最佳固定点相比，抓取成功率改善更明确，整任务差异较小。评分器的直接监督来自到达后的抓取，其他接触技能是否也形成可迁移的区域仍需验证。 [论文 v1][handoff] · [项目][handoff-project] · [代码][handoff-code]

### 2.2 VLAs Execute, Code Recovers: 3D Skill Envelopes Bridge the Compositional Gap in Agentic Manipulation（2026，arXiv preprint）

**解决的问题。** 前一技能移动物体后，遗留物可能挡住后一冻结策略的惯用轨迹，即使机器人已归位，或遮掉残留物的视觉信息，也会出现碰撞。

**主框架。** 从成功的单技能试验测量机器人经过的三维体积 → 用 `CHECK` 判断当前障碍物是否侵入技能包络 → 用 `FREE` 寻找可用位置，交给代码控制恢复场景 → 由冻结策略执行技能。

**亮点与局限。** Figure 1–2 的 640 次受控交接中，在归位基础上将残留物恢复原位，成功率提高 10.0 个百分点，碰撞率降至 2.0%。论文报告接缝预测 AUROC 为 0.902，VLM 对照为 0.793，自动组合成功率在 LIBERO-Goal 从 84.0% 提至 91.4%，在 BOSS-44 从 25.7% 提至 60.0%。包络需要成功轨迹来估计，并随底层策略和运动几何变化。 [论文 v2][envelope]

### 2.3 World-as-Prompt: Rewriting Robot Observations for Robust Policy Execution（2026，arXiv preprint）

**解决的问题。** 光照、颜色、传感器噪声与背景纹理可能改变策略收到的图像，即使任务和物理动作需求保持一致。

**主框架。** 部署图像估计深度 → 结合域内参考图和结构化外观描述 → 用 World-to-World 生成模型重写观测 → 冻结 VLA 或世界动作模型（WAM）依据重写后的 RGB 执行。

**亮点与局限。** RoboTwin2.0 Clean2Random、LIBERO-Plus 和 Piper 真机叠布实验中，论文报告不同设置的闭环成功率增益为 10.3–53.3 个百分点。真机三类视觉偏移合计从 6/30 提至 22/30（Table 3）。LIBERO-Plus 的留出轨迹来自翻译器训练已覆盖的配置。深度误差和接触几何失真会削弱效果，翻译器每次策略查询增加约 7–9 秒。 [论文 v2][wap] · [项目][wap-project] · [数据][wap-data] · [代码][wap-code]

### 2.4 Right Goal, Wrong Body: Re-grounding Frozen VLAs under Actuation Shift（2026，arXiv preprint）

**解决的问题。** 控制器参数、坐标系或延迟变化会让同一动作指令产生不同的实际运动，正确的目标理解也可能导向失败。

**主框架。** 用与任务无关的试探动作辨识部署动力学 → 检测动作到运动的映射是否发生偏移 → 触发 ReGround 控制，在尽量贴近冻结 VLA 计划的同时跟踪其预期运动。

**亮点与局限。** 两种 VLA、八项 LIBERO 任务和五类偏移的仿真中，400 ms 延迟条件下，π₀.₅ 的成功率从 16% 恢复至 90%。方法的适用范围取决于动力学辨识与偏移检测的覆盖，真机迁移仍需验证。 [论文 v1][reground] · [项目与代码入口][reground-project]

## 3. 经验、代码与记忆进入闭环

### 3.1 CARE-VLA: Context-Aware Retrieval of Execution Experience for Agentic VLA Planning（2026，arXiv preprint）

**解决的问题。** 整段轨迹或整回合记忆不一定对应当前的局部决策，过多相似记录还会干扰 planner。

**主框架。** 只读的 step-level bank 将每次原语执行与前置上下文、结果、执行前后观测关联起来 → 在决策边界按上下文兼容性过滤 → 融合任务文本和视觉排序 → 约束候选记录来自不同 episode，且下一原语保持多样 → 形成紧凑 Memory Card 供 planner 使用。planner 和 VLA 参数都冻结。

**亮点与局限。** LIBERO-Pro 上 CARE-VLA（Codex）达到 80.3%，对应 Harness VLA（Codex）为 72.1%；RoboTwin C2R 达到 61.6%，对应 Harness VLA（Codex）和 CC 分别为 58.0% 和 58.4%。两种方法都完成的 LIBERO-Pro episode 中，平均原语执行次数减少 8.9%。LIBERO-Pro 经验库含 1,093 条记录，来自 80 个参考 episode。收益依赖参考库覆盖和检索排序，不能直接解释为增加了底层动作能力。 [论文 v1][care]

### 3.2 VLCP: Vision Language Control Policy, Closed-Loop Code Replanning for Robot Manipulation（2026，arXiv preprint）

**解决的问题。** VLM 一次性写出的控制函数是开环的，固定重试或切换子任务没有修改真正失败的控制逻辑。

**主框架。** 冻结 VLM 首次生成短 Python 控制函数 → 每隔 K 步读取多视角 RGB、本体状态和状态差分 → 在当前 episode 内重写控制函数 → 将通过的控制块写入跨 episode 技能库。

**亮点与局限。** 57 个 MuJoCo/RoboVerse 任务中，闭环 pooled success 为 35.1%，每 episode 只询问一次为 3.5%；失败抓取的 within-episode recovery rate 为 27.3%。中位 84% 输入 token 命中缓存，每回合约 10 次紧凑查询。方法把恢复定位到代码层，但多次 VLM 查询和 Python 控制接口增加延迟，证据主要来自仿真。 [论文 v1][vlcp]

### 3.3 ASPIRE: Agentic Skill Discovery for Robotics（2026，arXiv preprint）

**解决的问题。** 机器人程序需要同时处理多模态感知、接触动力学、场景变化和失败恢复，人工修补难以持续复用。

**主框架。** 闭环执行引擎提供感知叠加、抓取候选、轨迹和碰撞反馈 → agent 诊断并生成修复 → evolutionary search 产生多个候选程序并验证 → 将有效修复蒸馏到可复用技能库，跨任务、仿真、真机和 embodiment 累积。

**亮点与局限。** §3.4 的双臂交接成功率从 20% 提至 92%，BEHAVIOR-1K 的导航取收音机任务从 56% 提至 88%。在代表性的未见长任务上，复用技能库达到 31%，对照为 4%。论文另报告使用 Claude Opus 5.5 时在 LIBERO-Pro 的 80 个任务中平均达到 99%。LIBERO-Pro 和 Robosuite 按任务在调试种子上改进程序，再用固定程序评测留出种子。BEHAVIOR-1K 则按执行反馈分块生成代码。 [论文 v2][aspire] · [项目][aspire-project] · [代码][aspire-code]

### 3.4 GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots（2026，arXiv preprint）

**解决的问题。** 长时序控制器常在完成多个阶段后才失败，需要保留已有能力，只修改造成失败的部分，并把经验带给后续任务。

**主框架。** coding agent 根据 rollout 反馈修改 RGB/RGB-D 与本体状态闭环控制器 → 父代与子代在相同任务配置上成对评测 → quality-diversity archive 保留不同策略 → 持久库保存可执行技能、文字洞见和完整 planner → 新任务从已有库初始化。

**亮点与局限。** 14 个 BEHAVIOR-1K 任务平均 task-level Q-score 为 0.689，MIKASA-Robo-VLA 90 个任务成功率为 98.36%，RoboMME Original 为 99.63%。作者还展示从仿真到三种真实机器人平台的 real-to-sim-to-real 迁移。完整控制器进化的计算量和候选评测成本仍需结合部署预算解读。 [论文 v1][gigaevo] · [项目][gigaevo-project]

### 3.5 ReSkill: Selective Self-Improvement for Robot Manipulation（2026，arXiv preprint）

**解决的问题。** 组合任务通常只缺少少数能力，整体重写会破坏已成功阶段，也会把临时试验错误写进技能库。

**主框架。** coding agent 根据指令和技能库建立 object-centric task graph → 用节点级执行记录定位失败 → 在任务层调整阶段顺序、交接和恢复路径 → 在技能层改进感知、运动、操作和验证函数 → 候选版本经过全任务评估和 paired comparison 后才采纳。部署阶段不再调用 agent。

**亮点与局限。** 十个 RoboDojo 任务的开发集成功率由 30.0% 提至 86.2%，保留版本在 robustness/model-selection 上为 83.6%；八个真实任务为 62/80（77.5%）。中位 revision 只改三个函数、约 0.5% 程序，后加入任务有 39% 的任务函数复用旧实现。它把搜索和验证预算放在开发期，部署程序无模型 API 调用。83.6% 来自稳健性和版本选择评估，结果随验证与选版协议变化。 [论文 v2][reskill] · [项目][reskill-project]

## 4. 训练组件、部署时智能与策略蒸馏

### 4.1 Harness²: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation（2026，arXiv preprint）

**解决的问题。** coding agent 可以修改提示、程序和工具库，却不能凭文字补足毫米级感知和高速接触控制。为每个新任务手工建立训练管线又成本很高。

**主框架。** coding agent 读取一份任务无关的方法说明 → 自动为 VLM 无法精确控制的阶段建立由 RL expert 提供的 visuomotor skill → 为 VLM 无法精确感知的阶段建立 visual localizer → 由 VLM harness 编排这些组件和原有技能。

**亮点与局限。** 八个 RoboDojo 精细任务上，平均成功率为 69.0%，逐任务最佳先前结果为 38.5%；真实双臂插入任务中，不用真机示范也超过每任务 100 条真实示范训练的 VLA。它把 harness 从“调用已有能力”推进到“自动构建缺失组件”，但新增的技能训练和 localizer 仍需要仿真与接口支持。 [论文 v2][harness2] · [项目页][harness2-project]

### 4.2 Beyond Static Policies: Deployment-Time Intelligence Across the Execution Timeline of Vision-Language-Action Models（2026，arXiv preprint）

**解决的问题。** VLA 综述通常围绕模型结构、训练和动作表示，难以描述部署后“如何调用、检查、恢复和更新”对可靠性的影响。

**主框架。** 论文提出 deployment-time intelligence 的五类视角：动作前的 thinking，动作生成时的 inference steering and decoding，执行前的 verification，执行中的 adaptation，以及跨步骤和 episode 的 deployment-state reuse。它把部署机制作为贯穿执行时间线的比较轴。

**亮点与局限。** 这篇综述提供了按执行时机对照方法的术语。同一个系统可能横跨多个环节，例如 Harness VLA 同时涉及动作验证、反馈调整和任务记忆。 [论文 v2][deployment]

### 4.3 InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning（2026，arXiv preprint）

**解决的问题。** System 2 VLM planner 可能继续依据旧状态发命令，System 1 低层策略已经产生的真实变化没有进入下一轮计划。

**主框架。** 执行前 world-state verifier 检查命令预期造成的状态变化 → 低层策略执行 → 执行后 verifier 检查下一轮计划是否适应实际状态 → 两阶段结果作为 GRPO reward。verifier 只用于训练，部署时移除。

**亮点与局限。** EB-ALFRED 中，Qwen3.5-4B 规划器配固定符号技能，从监督微调基线的 63.3% 提至 83.7%（Table 1）。RoboLab-120 中，同一冻结 π₀.₅ 配零样本规划器为 13.9%，配 InSync 训练的规划器为 30.3%（Table 2）。该规划器迁移到 Cosmos3-Nano-Policy 后为 35.8%，对照直接执行为 20.6%（Figure 6）。训练期的规则验证器使用仿真器状态，部署时由规划器根据观测决策。 [论文 v1][insync] · [项目][insync-project] · [代码][insync-code] · [模型与数据][insync-data]

### 4.4 ATLAS: Agentic Harness for Whole-Body Intelligence from Human Video（2026，arXiv preprint）

**解决的问题。** 人类示范包含导航、抓取和全身协调，直接把视频轨迹交给机器人容易出现几何和执行器不匹配。针对每个任务收集大量机器人示范或训练 VLA/WAM 又成本高。

**主框架。** 预训练 agent 将一个人类视频和一个 prompt 拆为导航与交互阶段 → 按目标 affordance 和感知几何编辑交互片段 → 冻结的全身跟踪策略执行 → 快速环通过在线模型式强化学习减少跟踪误差，慢速环根据新观测修正场景定位和目标绑定 → 成功检查触发原地重试。系统使用机载传感器。

**亮点与局限。** 真实 humanoid 的三个 floor-pick 任务中，在线修正将成功率从 25% 提至 63%。论文还演示下楼取物再上楼和写字等全身操作，同一个人类视频用于 SIMPLE 的三个仿真任务，分别成功 29/30、28/30 和 30/30（Table 1）。结果仍依赖全身 tracker、affordance 对齐和具体 humanoid 的传感器布局。 [论文 v1][atlas] · [项目][atlas-project]

### 4.5 What Can a VLA Learn from the Agent That Calls It? Task-Level Experience Distillation for Embodied Navigation（2026，arXiv preprint）

**解决的问题。** LLM planner 可以修复 VLA 导航中的越过目标、停止过早和偏离后不恢复，但每个 episode 调用 planner 会产生 token 成本和延迟。planner 的绕路也不能直接作为 VLA 的正确示范。

**主框架。** 保留到达目标的 agent session → 将其中的运动统一标为原任务的 VLA action → 屏蔽远离目标的步骤 → 将靠近目标的状态标为 end → 用 LoRA 训练 VLA → 测试时移除 LLM。它明确针对导航中的任务级标签、进度掩码和终点标签。

**亮点与局限。** 正式场景是 REVERIE-CE 和 NavRAG-CE 导航。REVERIE-CE 上基础 8B VLA 的 SR 35.0%，H2E 一轮 44.9%、两轮 50.6%，相对基础提高 15.6 个百分点；NavRAG-CE 从 21.3% 提至 32.4%，提高 11.1 个百分点。蒸馏后 VLA 不再需要 LLM token，论文报告速度提高 3.7 倍。这些结果的适用范围是两个导航基准的未见场景。 [论文 v4][h2e]

### 4.6 PAT: A Local Physical Agent That Teaches Its Own VLA（2026，arXiv preprint）

**解决的问题。** VLA 接收到 orchestrator 的子目标后，可能还没有训练过这种指令形式；简单微调又可能损害原有整体成功率。云端 orchestrator 还带来成本与隐私问题。

**主框架。** 先将云端 orchestrator 的成功调用蒸馏为本地 VLM → 用本地 orchestrator 给冻结 VLA 逐阶段下达子目标 → 仅保留完全由 VLA 完成且通过 simulator 或本地 VLM 检查的 episode → 将这些自举 episode 与 DROID 混合微调 VLA。收集阶段与部署阶段使用同一个已蒸馏的本地调度器，部署时换用微调后的 VLA。

**亮点与局限。** 八个 benchmark、三个 simulator 上，PAT 相对 VLA alone 的最高增益为 21.5 个百分点。同一个 distilled orchestrator 下，self-bootstrapping 在新生成任务上相对冻结 VLA 提高 8.0–13.1 个百分点，没有 simulator success signal 时仍提高 7.8 个百分点。方法依赖成功过滤器和任务生成器，若检查器偏差持续存在，蒸馏数据会放大错误。 [论文 v1][pat] · [项目][pat-project]

## 5. 横向比较

### 5.1 组合链路

把这些工作放进同一条概念链路，可以看到各自改变的接口。World-as-Prompt 先修正策略看到的观测，ReGround 修正动作到机器人运动的映射，Capability Regions 决定从哪个姿态交接，Harness VLA、RoboHarness-Zero、ANCHOR、ManipISA 或 SCAR 负责调用和验证，CARE-VLA、VLCP 和 Skill Envelope 为下一步提供局部证据，ASPIRE、GigaEvo-Robotics 与 ReSkill 把成功修复写回程序或技能库。H2E 和 PAT 再把 agent 的帮助蒸馏回 VLA，降低之后的在线调用成本。ATLAS 将同一思路扩展到全身运动和人类视频参考。

### 5.2 “冻结”指的是哪一层

“冻结 VLA”不等于系统没有学习。Harness VLA 学习 planner 如何组织固定原语，Capability Regions 学习 handoff scorer，ReGround 学习部署动力学，World-as-Prompt 学习观测翻译，InSync 学习 planner 的执行对齐。H2E 和 PAT 最终改变 VLA 参数，ReSkill 则只在开发期修改可执行技能。阅读结果时应同时记录冻结层、在线试错预算、参考轨迹、成功检查器和人工重置规则。

### 5.3 指标应和协议一起读

成功率、q-score、SPL、AUROC、执行时间和 token cost 反映不同层次。Harness VLA 的 Flash 是同批种子上的最佳卡片选择，CARE-VLA 的经验库来自参考 episode，ManipISA 的 cost per success 把失败 episode 的 token 费用放入分子，H2E 的实验是导航。比较时至少需要同时报告任务协议、是否允许参考种子、是否允许重试或重规划、是否更新策略权重、是否有人确认成功，以及失败后的场景是否重置。

目前仍缺少一个统一 benchmark，同时改变视觉条件、目标绑定、执行器延迟、技能交接和长时序恢复，并能报告 token 成本、延迟、碰撞、人工介入与成功率。后续实验可以固定一个 VLA 后端和一组 primitive API，逐项开关记忆、handoff scorer、观察翻译、执行验证器和策略蒸馏，从而区分 planner、状态接口和额外试错预算的贡献。

## 6. 来源

[harness]: https://arxiv.org/pdf/2607.08448v5
[harness-project]: https://harnessvla.github.io/
[harness-code]: https://github.com/RLinf/RPent
[robozero]: https://arxiv.org/abs/2611.30550v1
[robozero-project]: https://odessey159.github.io/roboharness-zero/
[robozero-code]: https://github.com/polyadic-research/roboharness0
[anchor]: https://arxiv.org/abs/2612.02981v1
[manipisa]: https://arxiv.org/abs/2612.05002v1
[manipisa-code]: https://github.com/Harbara-Ai/ManipISA
[scar]: https://arxiv.org/abs/2612.01225v1
[handoff]: https://arxiv.org/abs/2612.03777v1
[handoff-project]: https://mr-hanxu.github.io/VLA-Handoff/
[handoff-code]: https://github.com/Mr-HAnXu/VLA-Handoff-Project
[envelope]: https://arxiv.org/abs/2611.32245v2
[wap]: https://arxiv.org/abs/2612.03472v2
[wap-project]: https://embodiedcity.github.io/WAP/
[wap-data]: https://huggingface.co/datasets/EmbodiedCity/WAP
[wap-code]: https://github.com/EmbodiedCity/WAP.code
[reground]: https://arxiv.org/abs/2611.20244v1
[reground-project]: https://umersiddique94.github.io/ReGround/
[care]: https://arxiv.org/abs/2612.05148v1
[vlcp]: https://arxiv.org/abs/2608.16978v1
[aspire]: https://arxiv.org/abs/2607.00272v2
[aspire-project]: https://research.nvidia.com/labs/gear/aspire/
[aspire-code]: https://github.com/NVlabs/ASPIRE
[gigaevo]: https://arxiv.org/abs/2612.02290v1
[gigaevo-project]: https://gigaevo-robotics.github.io/
[reskill]: https://arxiv.org/abs/2611.10510v2
[reskill-project]: https://zainzh.github.io/ReSkill/
[harness2]: https://arxiv.org/abs/2611.41846v2
[harness2-project]: https://galaxygeneralrobotics.github.io/Harness-2/
[deployment]: https://arxiv.org/abs/2612.03897v2
[insync]: https://arxiv.org/abs/2612.04415v1
[insync-project]: https://insync-robotics.github.io/
[insync-code]: https://github.com/InSync-robotics/InSync
[insync-data]: https://huggingface.co/insync-robotics
[atlas]: https://arxiv.org/abs/2611.39194v1
[atlas-project]: https://atlas-humanoid.github.io/
[h2e]: https://arxiv.org/abs/2611.16246v4
[pat]: https://arxiv.org/abs/2612.04896v1
[pat-project]: https://lukelin-web.github.io/pat-website/
