---
layout: post
lang: zh-CN
title: "用 GPT-6.3 API 直接控制机器人：开源方案与实验复核"
date: 2026-12-15
author: Keith
categories: research
tags: [GPT-6.3 Astra, Robot-Use Agent, 机器人控制, 机械臂, 文献调研]
toc: true
toc_depth: 3
excerpt: "核对 6 个开源项目的动作接口和评测记录，复算 GPT-6.3 Astra 的双臂仿真结果，分析 SO-101 真机恢复与 Cruzr S2 分拣的接入方案。"
---

**GPT-6.3 Astra 可以通过 API 看图、指定机械臂下一步的目标位姿，并根据执行反馈继续操作。** 本地控制器负责把位姿转换成关节运动，并维持高频控制。 想复现这条最直接的路线，首选 RoboRookie。它公开了模型配置、逐回合结果和从工具调用到机械臂运动的源码。有标定好的深度相机时，可以参考 EVO-RUA，把三维定位交给本地工具。真机上更值得先验证的是 SO-101 的做法，让 GPT 在一次抓取结束后判断结果，并为失败的抓取选择补救动作。

这三项工作的证据强度不同。前两项给出了 GPT-6.3 双臂仿真记录，第三项给出了单项真机任务的 10 次试验。**本次查到的材料尚不能证明 GPT-6.3 可以按工业节拍连续控制真机。** 例如，RoboRookie 的 60 回合中，实际经过时间的中位数约为 35.8 分钟，仿真内时间的中位数约为 2.7 分钟。两者之差包括模型、通信、仿真及运行环境开销。[逐回合数据][rcsv] · [部署配置][rdep]

## 一、怎样判断 GPT 直接控制到了哪一层

以“把工件放进指定料框”为例。GPT 如果只说“先抓取，再放置”，就无法从这句话判断它会不会抓。要沿着执行链往下看，找到**最后一个由模型决定、会改变机器人运动的参数**。

| 模型每次给出什么 | 剩下的动作由谁决定 | 代表工作与代码许可 |
| --- | --- | --- |
| 指尖的位置、朝向和夹爪开度 | 本地逆运动学求关节目标并执行 | [RoboRookie][rread] · [MIT][rlic] |
| 要测量的像素、运动目标和夹爪命令 | 标定与深度工具求三维点，控制器执行 | [EVO-RUA][eread] · [MIT][elic] |
| 结束、重试，或抓取像素与恢复动作 | SmolVLA 先尝试，本地几何程序补救 | [SO-101 Geometric-Agentic][gread] · [MIT][glic] |
| 一组相对移动、转动、开合指令 | 命令解析器和运动规划器 | [RoboDawn][dread] · [MIT][dlic] |
| 组合运动与观测的短程序 | 本地解释器、机器人函数库 | [PyRUA-Lean][lread] · [Apache-2.0][llic] |
| 直接给动作，或审核并修正策略提案 | 混合模式下由 π₀.₅ 生成候选动作 | [GPT-as-Policy][tread] · [MIT][tlic] |

筛选截至 2026-12-15。检索 arXiv 和 GitHub 中的 GPT-6.3 Astra、Robot-Use Agent、RoboDojo、SO-101 等关键词，要求有明确的代码许可、能追到执行端的实现和可核对的实验记录。前三项有 GPT-6.3 运行证据，后三项用 GPT-6 Astra 做方法对照。开源范围为各仓库授权的代码，GPT 服务、仿真资产和第三方权重各有使用条件。本文核读源码并复算公开记录，实验数据均来自原作者。

OpenAI 官方 Python SDK 的模型列表包含 `gpt-6.3-astra`。项目中还要核对请求协议、实际模型 ID 和运行记录。支持 OpenAI 兼容接口的程序可以连接不同服务商，单看接口名称无法确定模型版本或请求经过的服务。[官方 SDK 模型定义][sdk] · [RoboRookie 模型与网关记录][rdep]

## 二、三项使用 GPT-6.3 的开源实践

### 1. RoboRookie：让模型自己决定怎样移动、何时停下

这项评测要求双臂在抽屉、水果篮等场景里找出所有目标。目标数量保密，可能一个也没有。标准设置只给三路 RGB 图像，模型必须主动调用 `done()`，环境再检查是否真的完成。这个设置把“物体移动成功”和“知道还有没有遗漏”放到了同一个任务里。[任务与评分规则][rread]

**一次调用怎样变成运动？** 评测使用 `gpt-6.3-astra`、`reasoning_effort=medium`、Chat Completions 和 `action_mode=ee_pose`。模型调用 `observe()` 读相机，接着通过 `move_arm()` 指定左臂或右臂的指尖目标。位置用世界坐标，姿态用角度，夹爪单独给值。标准评测记录里有 4,560 次观察、8,870 次移动，模型可以连续移动多次再看图。[部署说明][rdep] · [工具桥接][rnan]

执行端的 `_exec_move_arm()` 检查数值与工作空间，调用 `solve_tip()` 求逆运动学，再由 `_drive_joints()` 执行。它有两种看似相同的失败返回。目标不可达时，`target_not_reached` 搭配空的 `moved`，两臂都没动。实际运动后误差超限也会返回同一状态，但附有移动过的手臂和实测误差。第二种情况需要重新观察物体，再决定能否重试。[执行源码][renv]

#### 拆开 68.3% 的成功率

按作者的标准组 CSV 重算，每项任务有 4 个种子，每个种子重复 3 次。按 `K_total > 0` 筛出确实有目标的回合，按 `outcome` 统计整项成功、提前结束与预算耗尽。每项恰有 3 个空场景回合。下表各列均为回合数。[GPT-6.3 原始 CSV][rcsv] · [汇总指标][ragg]

| 任务 | 全部成功 | 有目标时成功 | 提前结束 | 耗尽预算 |
| --- | ---: | ---: | ---: | ---: |
| 抽屉取金条 | 12/12 | 9/9 | 0 | 0 |
| 杂物下找代币 | 12/12 | 9/9 | 0 | 0 |
| 泡沫箱取罐头 | 11/12 | 9/9 | 0 | 1 |
| 清理猫砂结块 | 3/12 | 0/9 | 0 | 9 |
| 挑出坏苹果 | 3/12 | 0/9 | 9 | 0 |
| **合计** | **41/60** | **27/45** | **9** | **10** |

相同的 3/12 对应两种瓶颈。挑苹果时，所有非空回合都提前宣告完成，适合优先检查被遮挡区域有没有看全。清猫砂时，8 次耗尽仿真时间，1 次连续多轮没有物理动作，适合先看每次铲取带来多少进展。这些是下一步排查方向，日志本身只确定了终止原因。[终止记录][rcsv]

同一标准组中，GPT-6.2 Astra 成功 31/60，GPT-6.3 Astra 成功 41/60。增加的 10 次成功中，5 次来自空场景（9/15 → 14/15），5 次来自非空场景（22/45 → 27/45）。两组使用的程序快照和部分调用上限设置有差异，且每项只有 4 个不同种子。评估抓放能力时，建议单列非空回合。[6.2 数据][r62] · [6.2 配置][r62dep] · [6.3 数据][rcsv] · [6.3 配置][rdep]

**复现成本。** 项目估算 6.3 的 60 回合共 362.08 美元，折合每回合约 6.03 美元，计入失败后每次成功约 8.83 美元。原始费用列为空，估算依赖约 98% 的输入缓存命中率。作者用 8 张 A800 并发评测，这描述的是整批实验的资源配置。最省成本的起点是下载一条成功和一条提前结束的记录，先离线检查工具参数与结束判定。[费用汇总][ragg] · [硬件与缓存][rdep] · [轨迹与图像入口][rcsv]

### 2. EVO-RUA：把像素位置变成可执行的三维目标

在 RoboDojo 双臂仿真里，GPT-6.3 Astra 可以调用 `locate`，利用标定与深度把图像上的点投回三维，再用 `move`、`set_gripper` 和 `finish` 操作。读代码可从 `NativeAgent.run()` 开始，看它如何注册工具、把新图像放进上下文、调用 `client.chat()`，以及怎样把每次执行结果带回下一轮。客户端经 OpenAI SDK 提交模型名、工具定义和推理强度。[控制循环][eloop] · [API 客户端][eclient] · [传感器与工具][eread]

项目提供 40 个不同任务各一条记录。复算清单得到 30 条满分、5 条部分得分、5 条零分，原生得分均值为 **0.81125**。总计 3,778 轮、4,417 次工具调用，单条记录总耗时中位数约 28 分钟。记录适合研究成功轨迹和接口开销，无法估计同一任务换布局后的稳定性。该项目用 RGB-D，RoboRookie 标准组用 RGB，两者的得分定义也不同。[原始清单][ecsv] · [项目回放入口][eread]

**复现建议。** 对同一个静态抓放场景，先保留位姿接口，再开放 `locate`。用同一相机、同一布局和同一模型配置，分别统计目标位置误差、不可达比例和首次抓取成功率。这样能看出把空间测量交给工具后，实际改善的是哪一步。

### 3. SO-101 Geometric-Agentic：真机抓空后怎样恢复

任务是把海绵放进笔筒。SmolVLA 先运行约 22 秒，随后 GPT 读取带标记的俯视图和腕部图像，返回包含 `tool` 的 JSON。可选动作包括结束、重跑策略，或在像素 `(u, v)` 执行几何抓放。抓放程序用相机标定、目标高度与夹爪偏移求空间位置，运动后回到观察姿态复查。最后由人判断海绵是否在笔筒内、过程中是否无人协助。[图像请求与 JSON 解析][gvlm] · [评测和人工评分][geval]

作者的第二轮真机日志中，初始策略独立完成 2/10，剩下 8 次各经过一次恢复后完成，最终为 **10/10**。第 5 次试验累计等待模型 **193.8 秒**。这组数据支持在固定桌面上试验低频恢复。由于同时使用了标定、海绵检测和特定抓取几何，单靠这 10 次试验无法量化 GPT 的独立贡献。[逐次真机日志][glog] · [标定与实验条件][gread]

一个值得复用的对照已经在代码里。规则分支能直接用检测中心发起同一几何抓放。将它和 GPT 分支放在相同失败布局下比较，才能判断哪些情况需要模型。另一个实现细节是 API 请求出错时，当前脚本会以 `finish` 退出恢复循环，随后仍有人评分。自动化部署应单独记为通信失败，保留独立的任务验收。[决策分支与退出逻辑][geval]

## 三、三组对照实验如何指导接口选择

### 4. RoboDawn：模型能否从一个示范学会操作顺序

RoboDawn 把动作写成“左臂沿某轴移动几厘米”“旋转几度”“闭合夹爪”等短命令。每轮由 `run_episode()` 拼接示范、当前相机图像、状态和上次动作结果，调用 Chat Completions，再把命令交给规划器。模型可以从示范里同时看到观测、指令写法和动作顺序。[请求实现][dclient] · [任务循环][dagent]

在 RoboTwin 2.0 C2R 上，GPT-6 Astra 零样本成功率为 **53.2%**，加入一次任务示范后为 **73.6%**（368/500）。对工件分拣，可把一次完整的“抓取、转向扫码、放置”示范随请求提供，再用新位置检验迁移。示范中的相对位移依赖坐标系约定，移植时要先对齐单位、基准轴和夹爪含义。[预印本 v1，表 1][dpaper] · [评测设置][dread]

### 5. PyRUA-Lean：哪些动作可以合并成一次请求

让 GPT 写一小段 Python，调用本地运动、读取状态和条件判断函数，可以把“移动到预抓取位，检查偏差，满足条件才闭合夹爪”放在一轮内。共用变量的程序也能在失败时提前返回图像。真机移植时更适合预先实现这类函数，由模型选择函数和受限参数。[程序接口与示例][lread]

论文在三个仿真基准的 700 个配对实例上，固定 GPT-6 Astra、原语和调用预算，工具调用与代码执行分别成功 **63.1% 和 71.7%**。在双方均成功的子集上，后者少用 49% 的模型调用、65% 的输入 token。论文实验通过 Codex CLI 运行。仓库另有 `--runtime openai`，可直接读到 Chat Completions 工具循环和图像回传做法。将其换成 GPT-6.3 时，需重测成功率与开销。[预印本 v2，§3][lpaper] · [API 实现][lapi]

### 6. GPT-as-Policy：已有动作策略时，GPT 该接管多少

项目在 RoboDojo 的 10 项任务中各选 5 个对齐场景，对比 GPT-6 Astra 独立给动作、以及 GPT 检查并按需修正 π₀.₅ 动作。两组成功率分别为 **26% 和 48%**，混合组中 GPT 修正的控制步占 14.4%。成功率分母均为 50，直接控制组只有 48 条原生评分可用。这是经 Codex 运行的项目技术报告，适合研究动作审核，复现还需要对应的仿真资源和策略权重。[技术报告与运行依赖][tread] · [分任务成绩][tcsv]

## 四、Cruzr S2 分拣的最小验证方案

下面是针对本站已有场景的工程建议。目标是抓起工件、移到扫码位、按解码结果放入指定料框。先固定底盘，使用单臂和夹爪。真机接口需确认末端目标控制权限、夹爪反馈、标定与图像时间戳，特别是相机坐标到机械臂基座的变换。[原始场景与待确认接口]({{ '/wam-cruzr-s2-factory-sorting-research/' | relative_url }})

### 一次动作请求应包含什么

| 环节 | 最小信息或操作 | 出错时的处理 |
| --- | --- | --- |
| 本地采集 | 带编号和采集时间的图像、末端位姿、夹爪读数、上次执行结果 | 观测过期就重拍，工件移动后重新定位 |
| GPT 决策 | 每轮只选一个工具。可查询像素位置、请求末端目标、控制夹爪、请求扫码或结束 | 缺字段、目标越界或单位不符时返回具体原因 |
| 本地执行 | 绑定观测编号和动作编号，统一到基座坐标系，检查可达性与路径，交给机器人控制器 | 请求超时后先查实际状态，避免重复下发已经完成的动作 |
| 独立验收 | 记录实际到达误差、是否夹到工件、扫码器返回值和落料检测 | 分开记录抓空、扫码失败、错放与模型提前结束 |

例如，扫码器返回“未识别”时，可把当前图像、夹爪读数、已经试过的视角发给 GPT，请它从预先验证的候选姿态中选下一个。机器人执行后由扫码器重读。解码成功后，本地映射表决定料框。这样一次失败能追溯到姿态选择、执行偏差或条码读取中的具体环节。

### 先做哪几组实验

1. **静态工件，验证直接控制。** 在仿真里固定一组初始布局，先用 RoboRookie 式末端位姿接口，再加入 EVO-RUA 式三维定位。固定模型、图像、推理强度和预算，按相同布局配对比较。记录首次抓取、不可达和实际落点误差。
2. **静态真机，验证恢复价值。** 在相同工件、初始位姿和光照分组下，比较本地固定恢复流程与 GPT 选择恢复动作。覆盖正常抓取、抓空、条码背向相机和空工位。单列恢复了多少失败、误改了多少原本正确的结果、增加了多少等待时间。
3. **移动工件，验证节拍。** 先让 GPT 只看实拍数据，记录建议到达时工件已移动多远。匀速时可用带速乘以从拍照到动作开始的延迟估算位移。若位移超过抓取容差，把连续跟踪与拦截留给本地控制器，GPT 只在工件停稳或异常时介入。

最终按“抓到正确工件、读码正确、放入正确料框”三项同时成立计算整项成功率。另报空工位误抓率、错误结束率、每回合耗时中位数与 P95、全部请求费用除以成功件数。预算耗尽和软件异常都保留在分母里。这些指标能回答现场最关心的问题——加入 GPT 后，每小时多完成了多少件合格分拣，代价是多少。

更广泛的机器人智能体研究可参看本站的 [Robot-Use Agent 文献调研]({{ '/robot-use-agent-survey/' | relative_url }})。

[sdk]: https://github.com/openai/openai-python/blob/59acf71bc9c45061d41ca8b929d7c36368ed77a9/src/openai/types/shared/chat_model.py#L10
[dpaper]: https://arxiv.org/abs/2609.22966v1
[lpaper]: https://arxiv.org/abs/2610.01939v2
[rread]: https://github.com/Elvin-yk/RoboRookie/blob/bf63bde9474809155f25a501657532e1d0d91bd1/README.md
[rlic]: https://github.com/Elvin-yk/RoboRookie/blob/bf63bde9474809155f25a501657532e1d0d91bd1/LICENSE
[rdep]: https://github.com/Elvin-yk/RoboRookie/blob/bf63bde9474809155f25a501657532e1d0d91bd1/leaderboard/results/gpt-6-3-astra/DEPLOYMENT.md
[rnan]: https://github.com/Elvin-yk/RoboRookie/blob/bf63bde9474809155f25a501657532e1d0d91bd1/roborookie/nanobot_harness.py
[renv]: https://github.com/Elvin-yk/RoboRookie/blob/bf63bde9474809155f25a501657532e1d0d91bd1/roborookie/agent_env.py
[rcsv]: https://github.com/Elvin-yk/RoboRookie/blob/bf63bde9474809155f25a501657532e1d0d91bd1/leaderboard/results/gpt-6-3-astra/episodes.csv
[ragg]: https://github.com/Elvin-yk/RoboRookie/blob/bf63bde9474809155f25a501657532e1d0d91bd1/leaderboard/results/gpt-6-3-astra/aggregate.json
[r62]: https://github.com/Elvin-yk/RoboRookie/blob/bf63bde9474809155f25a501657532e1d0d91bd1/leaderboard/results/gpt-6-2-astra/episodes.csv
[r62dep]: https://github.com/Elvin-yk/RoboRookie/blob/bf63bde9474809155f25a501657532e1d0d91bd1/leaderboard/results/gpt-6-2-astra/DEPLOYMENT.md
[eread]: https://github.com/Ru-hulu/EVO-RUA/blob/17ae80cb01672faee0b667afff889f77da312cd7/README.md
[elic]: https://github.com/Ru-hulu/EVO-RUA/blob/17ae80cb01672faee0b667afff889f77da312cd7/LICENSE
[eloop]: https://github.com/Ru-hulu/EVO-RUA/blob/17ae80cb01672faee0b667afff889f77da312cd7/evoab/agent/loop.py
[eclient]: https://github.com/Ru-hulu/EVO-RUA/blob/17ae80cb01672faee0b667afff889f77da312cd7/evoab/agent/client.py
[ecsv]: https://github.com/Ru-hulu/EVO-RUA/blob/17ae80cb01672faee0b667afff889f77da312cd7/result/manifest.csv
[gread]: https://github.com/Uljh/so101-geometric-agentic/blob/0425fa454e90a28cc8b38fa7f2b8a616f63e847c/README.md
[glic]: https://github.com/Uljh/so101-geometric-agentic/blob/0425fa454e90a28cc8b38fa7f2b8a616f63e847c/LICENSE
[gvlm]: https://github.com/Uljh/so101-geometric-agentic/blob/0425fa454e90a28cc8b38fa7f2b8a616f63e847c/hand_eye/vlm_client.py
[geval]: https://github.com/Uljh/so101-geometric-agentic/blob/0425fa454e90a28cc8b38fa7f2b8a616f63e847c/hand_eye/07_agentic_smolvla_eval.py
[glog]: https://github.com/Uljh/so101-geometric-agentic/blob/0425fa454e90a28cc8b38fa7f2b8a616f63e847c/docs/results/run2_api_gpt63_summary.txt
[dread]: https://github.com/CSCG-FIT/RoboDawn/blob/9247f366cd31f278e10f2fbe5fe8469b5f1b5b94/README.md
[dlic]: https://github.com/CSCG-FIT/RoboDawn/blob/9247f366cd31f278e10f2fbe5fe8469b5f1b5b94/LICENSE
[dclient]: https://github.com/CSCG-FIT/RoboDawn/blob/9247f366cd31f278e10f2fbe5fe8469b5f1b5b94/harness/agent/llm_client.py
[dagent]: https://github.com/CSCG-FIT/RoboDawn/blob/9247f366cd31f278e10f2fbe5fe8469b5f1b5b94/harness/agent/mllm_agent.py
[lread]: https://github.com/DAGroup-PKU/PyRUA-Lean/blob/264862317e9957ae2f44c859acb7802142692b89/README.md
[llic]: https://github.com/DAGroup-PKU/PyRUA-Lean/blob/264862317e9957ae2f44c859acb7802142692b89/LICENSE
[lapi]: https://github.com/DAGroup-PKU/PyRUA-Lean/blob/264862317e9957ae2f44c859acb7802142692b89/src/pyrualean/openai_runtime.py
[tread]: https://github.com/anonymous-report-421/GPT-as-Policy/blob/8f3d362b077d8efb77e2a7274d5b2c20e2243846/README.md
[tlic]: https://github.com/anonymous-report-421/GPT-as-Policy/blob/8f3d362b077d8efb77e2a7274d5b2c20e2243846/LICENSE
[tcsv]: https://github.com/anonymous-report-421/GPT-as-Policy/blob/8f3d362b077d8efb77e2a7274d5b2c20e2243846/public_results/scores.csv
