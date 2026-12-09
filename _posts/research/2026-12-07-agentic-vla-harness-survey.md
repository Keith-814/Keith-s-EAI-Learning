---
layout: post
lang: zh-CN
title: "VLA Harness 文献调研"
date: 2026-12-07
author: Keith
categories: research
tags: [VLA, VLM, VLA Harness, 部署时智能, 文献调研]
toc: true
toc_depth: 3
excerpt: "比较 Harness 如何向 VLA 下达指令、交接控制权、检查执行结果并从失败中恢复。"
---

把训练好的视觉语言动作模型（VLA）接入机器人后，系统仍要决定给它什么指令、让它从什么状态开始、何时停止，以及失败后由谁接管。本文将 **VLA Harness** 用作运行时框架的统称，关注它如何把 VLA 接到任务规划、机器人控制和环境反馈的闭环中。`Harness VLA` 是其中一篇论文的方法名。

以桌面分拣为例，规划器选定目标后，几何控制器可以先把机械臂移到适合抓取的位姿，再由 VLA 执行抓取。动作返回后，规划器检查抓到的是不是目标物体，然后决定继续搬运还是重新摆位。桌面、厨房和导航是评测场景，下面按控制权和调用链路来比较方法。

## 一、三种运行时调用方式

| 系统 | 谁决定什么时候运行 VLA | VLA 收到什么 | 什么时候检查或介入 | 失败后怎么处理 |
| --- | --- | --- | --- | --- |
| [Harness VLA][harness] | 规划器在接触阶段显式调用固定原语 `vla_act` | 任务相关提示和当前观测 | 原语满足停止条件或耗尽动作块预算时返回 | 检查新观测，必要时调整位姿后重新调用 |
| [RoboHarness-Zero][robozero] | VLA 默认控制机器人，VLM 在检查点监督 | 默认是完整任务，介入时可改写为当前子阶段指令 | 检查各阶段是否有进展，是否出现停滞或目标错误 | 先改写指令，满足条件后可短暂接管，再交还 VLA |
| [VoLoAgent][volo] | VLM 在执行中动态选择可中断工具 | 当前子目标和策略观测 | 工具执行与监控并行，可在运行中暂停并切换 | 恢复执行、重规划、改写子目标或调用抓放工具 |

### 1. Harness VLA：把冻结 VLA 封装为可重试的原语

规划器从任务描述、RGB-D、本体状态和记忆中确定下一条原语。运行时通过文件交换 JSON 命令与执行反馈。固定原语库同时提供 `move_to`、`set_gripper`、`release` 等解析控制和 `vla_act`。规划器可以先用解析控制摆位，再让 VLA 完成抓取、受限放置或关节物体操作。

论文 §2.3 和附录 B 给出了接口示例。以下是附录 B 中带执行臂、预算和停止条件的一次调用。

```json
{
  "action": "vla_act",
  "prompt": "grasp the black bowl",
  "arm": "auto",
  "max_chunks": 30,
  "stop": "object_lifted"
}
```

`prompt` 是交给策略的语言指令，有些后端也使用整条任务指令，例如 RoboCasa365。当前观测由环境提供。VLA 在这次调用内生成动作块，达到停止条件或动作块上限后，运行时把控制权和新观测交还规划器。**原语返回、局部操作成功和整个任务成功是三个不同的判断**。例如 Figure 7 中，规划器在后续搬运时发现物体实际没有抓住，便返回目标附近再次调用 VLA。

任务专用记忆保存参考种子上的成功命令轨迹，全局记忆记录可复用的成功规则与失败模式。严格评测禁用场景重置。Flash 模式把可复用的调用顺序编成预先准备的流程，仍可调用 VLA，并由预设检查和重试处理局部异常。

附录 F 的 Table 19–20 显示，`vla_act` 占 LIBERO、RoboCasa365 和 RoboTwin C2R 操作原语调用的 15.8%、35.3% 和 47.4%。分母是原语调用次数。Figure 8 的双 Franka 实验是定性演示，场景由人工重置，成功由人工确认。

<details markdown="1">
<summary>展开评测结果和口径（v5）</summary>

CC 指 Claude Code。

| 评测 | 原文结果 | 评测口径 |
| --- | --- | --- |
| 标准 LIBERO（Table 2） | 直接运行同一 πRLinf 为 95.3%，Harness VLA（CC）为 96.0% | 四个套件各 10 任务 × 10 种子 |
| LIBERO-Pro（Table 3） | πRLinf 为 50.0%，Codex 为 72.1%，CC 为 82.4% | 指令重定向 T 和位置交换 S 共八组，各 100 次。RATS 为 43.8%，其平均值只覆盖六组。摘要的 +38.6 个百分点采用 CC 与该外部基线，完整同协议下 CC 对直接 πRLinf 为 +32.4 个百分点 |
| RoboCasa365（Table 4） | RLDX-1 为 30.0%，Codex 为 57.2%，CC 为 48.8% | 每任务一个参考种子用于准备，五个留出种子用于评测，共 250 次。这里采用表中数值，摘要报告 +27.1 个百分点，正文另写 Codex 57.1%、CC 48.6%。差异原因待核实 |
| LIBERO-Pro Goal 严格零样本（Table 5） | CC 在位置交换和指令重定向上分别为 31.0% 和 79.0%。Cap-X 为 25.6% 和 16.8% | 每任务 10 个种子，移除目标设置对应的任务与全局记忆。Table 3 的对应少样本结果均为 87.0% |
| RoboTwin C2R（Table 6） | 直接 LingBot-VLA 为 50.4%，Codex 为 58.0%，CC 为 58.4% | 50 个任务 × 5 个随机种子。使用干净场景的参考轨迹，随机化场景上无需再做任务准备，LingBot-VLA 经后训练后在两种比较设置中均冻结 |
| LIBERO-Pro Flash（Table 7，附录 G） | Codex 高推理 78.50%，无推理 62.50%，Flash 72.63%（581/800） | 独立于 Table 3 的批次。Flash 在报告用的同批种子中选最佳任务卡，缺卡计失败。56.17 秒是源轨迹的工具耗时，529.23 秒和 344.17 秒是 Codex 规划耗时，端到端耗时须另行测量 |
| GPT-6 Astra 补充实验（附录 H，Table 21–22） | LIBERO-Pro 92.63%（741/800），RoboCasa365 59.20%（148/250），后者的未见复合任务为 42.50% | Codex 使用 GPT-6 Astra、低推理设置，沿用各基准主实验协议 |

</details>

[论文 v5 PDF][harness] · [项目主页][harness-project] · [RPent 代码][harness-code]

### 2. RoboHarness-Zero：让 VLA 默认执行，按进度介入

VLA 首先收到完整任务，连续生成动作块。VLM 从多视角图像、本体状态和上次检查以来的命令判断当前子阶段的进展。出现停滞时，VLM 可以把任务缩窄成眼前那一步，或用颜色、形状重新指明目标，底层控制仍交给 VLA。

同一子阶段出现两次经确认的物理失败后，可以触发有预算上限的接管。掉落、确认选错目标等事件可提前触发。接管结束时，VLM 调整机器人位姿，使目标可见、可达，重新发出当前阶段指令，把控制权交回 VLA。原生适配器负责转换相机图像、本体状态和指令，并统一返回动作块。技能成功率、典型耗时和停滞窗口来自策略配置。

论文 §4 的 200 个 RoboCasa365 配对场景中，GPT-6 Astra 版本将冻结 Xiaomi-Robotics-1 的成功率从 57.5% 提至 70.5%。系统保留了 104/115 次原有成功，挽回了 37/85 次失败。共享的 50 场景子集用于另外四种策略的迁移测试。配对结果也能看到介入代价，其中 11 个原本成功的场景在加上 Harness 后失败。

[论文 v1][robozero] · [项目][robozero-project] · [代码][robozero-code]

### 3. VoLoAgent：把 VLA 作为可中断的异步工具

VoLoAgent 把任务拆成子目标，然后启动 VLA 或其他工具。工具在执行时，VLM 并行读取最新观测、当前子目标和近期决策，选择继续、进入下一子目标或恢复。恢复时先暂停当前工具，再决定继续原动作、重规划、改写 VLA 指令，或者调用几何抓取和放置工具。论文 §4.2 将这套调用方式描述为监控、暂停、重定向。

RoboVoLo 的 Table 2 中，纯 π₀.₅ 为 12.57%，保留编排且只用 VLA 执行动作为 34.97%，移除 VLA 为 17.76%，完整配置为 41.80%。Table 3 在真机上列出四种配置，共用 14 项任务，每任务 3 次试验，各配置置信区间较宽。PAT 沿用 VoLo 的完整工具配置，并进一步训练编排器与执行器。

[论文 v1][volo] · [项目主页][volo-project]

## 二、调用前如何选择状态与上下文

### 4. Where Should VLA Policies Take Over?：从哪个位姿交给 VLA

可达位姿之间的抓取成功率可能相差很大。该研究用到达后实际的抓取结果训练评分器，输入包括相机观测、语言、机器人状态和候选位姿。部署时先为候选位姿打分，运动控制器接近并验证确实到达，随后把控制权交给冻结 VLA。

十个固定的 LIBERO-Object 换位场景中，π₀.₅、OpenVLA-OFT 和 GR00T N1.7 对应的整任务成功率为 86.2%、55.0%、37.0%（Table 1），高于固定中心交接和直接执行。与历史最佳固定位置相比，抓取阶段的改善更明确。对其他接触技能的适用性仍需验证。

[论文 v1][handoff] · [项目][handoff-project]

### 5. 3D Skill Envelopes：场景是否满足下一次调用的物理条件

即使机械臂已经归位，上一阶段移动过的物体也可能挡住下一项 VLA 技能的轨迹。论文用成功的单技能轨迹估计机器人扫过的三维体积。调用前，`CHECK` 检查障碍物是否侵入技能包络，`FREE` 寻找可放置位置，代码控制器必要时先清理现场，再调用冻结策略。

Figure 4 的自动组合实验中，LIBERO-Goal 的完成率从 84.0% 提至 91.4%。BOSS-44 从 25.7% 提至 60.0%，该组实验的底层是冻结的视觉运动模仿策略 BC-ViT-T。包络由具体策略的成功轨迹估计，依赖策略和运动几何。

[论文 v2][envelope]

### 6. CARE-VLA：下一次调用前给规划器哪些经验

CARE-VLA 将经验存成原语级记录，包含执行上下文、前后观测和结果。每到决策边界，系统先按执行上下文过滤，融合文本和视觉排序，再挑选来自不同回合、下一原语有差异的记录，形成 Memory Card 交给规划器。经验检索发生在规划器选择下一条原语之前，规划器和 VLA 参数均保持冻结。

论文报告 LIBERO-Pro 和 RoboTwin C2R 成功率分别为 80.3% 和 61.6%，对应的公开 Harness VLA Codex 结果为 72.1% 和 58.0%。两种方法都成功的 LIBERO-Pro 回合中，CARE-VLA 平均少执行 8.9% 的原语。比较时需要记录两种方法各自能使用的参考经验。

[论文 v1][care]

## 三、调用链路如何进入训练

- **PAT** 基于 VoLo，让本地 VLM 给冻结 VLA 逐阶段下达子目标，并筛选成功且动作全部由 VLA 完成的回合。自举数据与 DROID 数据混合用于微调，部署时仍由同一个本地编排器调度。在相同的蒸馏编排器下，作者报告新生成任务上比冻结 VLA 高 8.0–13.1 个百分点。该对照衡量执行器学会配合指令后的收益。 [论文 v1][pat] · [项目][pat-project]
- **InSync** 训练上层规划器，在执行前检查对状态变化的预期，执行后检查规划是否适应实际结果。使用仿真器状态的 verifier 用于提供训练奖励，部署时由训练后的规划器根据观测决策。RoboLab-120 上，同一个冻结 π₀.₅ 配零样本规划器为 13.9%，配 InSync 规划器为 30.3%（Table 2）。 [论文 v1][insync] · [项目][insync-project] · [代码][insync-code] · [模型与数据][insync-data]
- **H2E** 用 LLM 规划器和冻结的导航 VLA 收集成功回合，统一标注规划器与 VLA 产生的运动，屏蔽远离目标的步骤，并给接近目标的状态标上终止标签。训练后的 VLA 在部署时独立执行。REVERIE-CE 和 NavRAG-CE 上，8B VLA 分别提升 15.6 和 11.1 个百分点。这组结果反映调用经验蒸馏在两个导航基准上的效果。 [论文 v4][h2e]

## 四、相关方法与阅读范围

| 方向 | 在执行链路中改变了什么 |
| --- | --- |
| 输入与输出适配 | World-as-Prompt 改写 VLA 收到的图像。ReGround 在检测到执行器偏移时修正 VLA 动作到机器人运动的映射。 [World-as-Prompt][wap] · [ReGround][reground] |
| 使用其他执行器 | ANCHOR 和 ManipISA 调用几何模块与控制工具。ATLAS 跟踪编辑后的人类运动。Harness² 构建由 RL expert 提供示范的视觉运动技能与定位器，VLA 是其实验对照之一。 [ANCHOR][anchor] · [ManipISA][manipisa] · [ATLAS][atlas] · [Harness²][harness2] |
| 代码策略 | VLCP、SCAR 在运行时生成或改写可执行策略。ASPIRE、GigaEvo-Robotics、ReSkill 依据执行反馈改进程序和技能库。 [VLCP][vlcp] · [SCAR][scar] · [ASPIRE][aspire] · [GigaEvo-Robotics][gigaevo] · [ReSkill][reskill] |

《Beyond Static Policies》将模型推理时的引导、执行前验证、适配和状态复用等方法纳入更广的部署时智能框架。阅读时可先确认论文改动发生在哪一层，再比较调用机制。评估时可记录底层策略版本、任务和种子、直接执行基线，以及调用次数、干预和恢复成本，并注明哪些检查依赖仿真器状态。 [论文 v2][deployment]

[harness]: https://arxiv.org/pdf/2607.08448v5
[harness-project]: https://harnessvla.github.io/
[harness-code]: https://github.com/RLinf/RPent
[robozero]: https://arxiv.org/abs/2611.30550v1
[robozero-project]: https://odessey159.github.io/roboharness-zero/
[robozero-code]: https://github.com/polyadic-research/roboharness0
[anchor]: https://arxiv.org/abs/2612.02981v1
[manipisa]: https://arxiv.org/abs/2612.05002v1
[scar]: https://arxiv.org/abs/2612.01225v1
[handoff]: https://arxiv.org/abs/2612.03777v1
[handoff-project]: https://mr-hanxu.github.io/VLA-Handoff/
[envelope]: https://arxiv.org/abs/2611.32245v2
[wap]: https://arxiv.org/abs/2612.03472v2
[reground]: https://arxiv.org/abs/2611.20244v1
[care]: https://arxiv.org/abs/2612.05148v1
[vlcp]: https://arxiv.org/abs/2608.16978v1
[aspire]: https://arxiv.org/abs/2607.00272v2
[gigaevo]: https://arxiv.org/abs/2612.02290v1
[reskill]: https://arxiv.org/abs/2611.10510v2
[harness2]: https://arxiv.org/abs/2611.41846v2
[deployment]: https://arxiv.org/abs/2612.03897v2
[insync]: https://arxiv.org/abs/2612.04415v1
[insync-project]: https://insync-robotics.github.io/
[insync-code]: https://github.com/InSync-robotics/InSync
[insync-data]: https://huggingface.co/insync-robotics
[atlas]: https://arxiv.org/abs/2611.39194v1
[h2e]: https://arxiv.org/abs/2611.16246v4
[pat]: https://arxiv.org/abs/2612.04896v1
[pat-project]: https://lukelin-web.github.io/pat-website/
[volo]: https://arxiv.org/abs/2606.07723v1
[volo-project]: https://chicychen.github.io/VoLo/
