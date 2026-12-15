---
layout: post
lang: zh-CN
title: "GPT 控制机器人：7 个开源项目"
date: 2026-12-15
author: Keith
categories: research
tags: [GPT-6.3 Astra, Robot-Use Agent, 机器人控制, 机械臂, 文献调研]
excerpt: "3 个 GPT-6.3 Astra API 项目和 4 个 GPT-6 Astra 项目的控制方式与实验结果。"
---

## GPT-6.3 Astra API

### 1. RoboRookie · 看图控制双臂

机器人要从抽屉里找出所有金条，或从果篮中挑出所有坏苹果。目标数量事先保密，GPT 根据三路相机图像指定夹爪的位置、朝向和开度，观察执行结果后自行决定何时结束。在 5 类任务的 60 个仿真回合中，机器人成功完成 **41 个（68.3%）**。[项目代码][rread] · [评测结果][ragg]

### 2. EVO-RUA · 用深度信息定位操作目标

在双臂插笔任务中，机器人需要一只手扶稳笔筒，另一只手按指定方向插入笔。GPT 在图像中选点，调用定位工具把像素和深度转换成三维坐标，再指挥机械臂移动和开合夹爪。项目公开的 40 条 RoboDojo 仿真任务记录中，**30 条获得满分**。[项目代码][eread] · [任务记录][ecsv]

### 3. SO-101 Geometric-Agentic · 真机抓取失败后补抓

SO-101 机械臂先用 SmolVLA 尝试把海绵放进笔筒。GPT 查看俯视和腕部相机图像，判断是否需要补抓。若需要，GPT 指出海绵在图中的位置，本地程序根据相机标定计算抓取点。作者的 10 次真机试验中，**2 次直接成功，8 次补抓后成功**。[项目代码][gread] · [真机日志][glog]

## GPT-6 Astra

### 4. RoboDawn · 看一次示范再操作

RoboDawn 把一次完整操作示范放进模型上下文。GPT 结合当前画面和机械臂状态，输出“左臂向下移动 5 厘米”“闭合夹爪”等短指令，本地规划器负责执行。在 RoboTwin 2.0 仿真中，加入一次示范后，成功率从 **53.2% 提升到 73.6%**。[项目代码][dread] · [论文表 1][dpaper]

### 5. PyRUA-Lean · 用短程序连续执行动作

GPT 每轮编写一小段 Python，把移动、读取夹爪状态和条件判断写在一起。程序可以根据现场反馈继续执行，也可以停下来把新图像交给 GPT。在三个仿真基准的 700 个配对实例中，逐次调用工具的成功率为 **63.1%**，生成程序执行的成功率为 **71.7%**。[项目代码][lread] · [论文第 3 节][lpaper]

### 6. GPT-as-Policy · 审核和修正已有策略的动作

GPT 可以直接决定下一步动作，也可以在机器人策略 π₀.₅ 提出一段动作后，检查并修正即将执行的轨迹。研究团队在 RoboDojo 仿真中选取 10 项任务，每项用 5 个场景测试两种方式。GPT 直接控制的成功率为 **26%**，两者协作的成功率为 **48%**。[项目代码][tread] · [分任务成绩][tcsv]

### 7. RoboHarness · 让 GPT 编写控制程序并采集轨迹

RoboHarness 把机器人配置、相机图像、关节状态和控制工具放在同一个工作目录里。GPT 可以读取最新观测，编写并运行 Python 脚本，再根据执行结果调整动作。作者用 GPT-6 Astra 控制仿真中的 R1 Pro，测试了 **100 项 BEHAVIOR 家务任务**，并公开了执行轨迹、提示词和模型设置。[项目代码][rhcode] · [论文第 5.1 节][rhpaper] · [轨迹与回放][rhruns]

[rread]: https://github.com/Elvin-yk/RoboRookie/blob/bf63bde9474809155f25a501657532e1d0d91bd1/README.md
[ragg]: https://github.com/Elvin-yk/RoboRookie/blob/bf63bde9474809155f25a501657532e1d0d91bd1/leaderboard/results/gpt-6-3-astra/aggregate.json
[eread]: https://github.com/Ru-hulu/EVO-RUA/blob/17ae80cb01672faee0b667afff889f77da312cd7/README.md
[ecsv]: https://github.com/Ru-hulu/EVO-RUA/blob/17ae80cb01672faee0b667afff889f77da312cd7/result/manifest.csv
[gread]: https://github.com/Uljh/so101-geometric-agentic/blob/0425fa454e90a28cc8b38fa7f2b8a616f63e847c/README.md
[glog]: https://github.com/Uljh/so101-geometric-agentic/blob/0425fa454e90a28cc8b38fa7f2b8a616f63e847c/docs/results/run2_api_gpt63_summary.txt
[dread]: https://github.com/CSCG-FIT/RoboDawn/blob/9247f366cd31f278e10f2fbe5fe8469b5f1b5b94/README.md
[dpaper]: https://arxiv.org/abs/2609.22966v1
[lread]: https://github.com/DAGroup-PKU/PyRUA-Lean/blob/264862317e9957ae2f44c859acb7802142692b89/README.md
[lpaper]: https://arxiv.org/abs/2610.01939v2
[tread]: https://github.com/anonymous-report-421/GPT-as-Policy/blob/8f3d362b077d8efb77e2a7274d5b2c20e2243846/README.md
[tcsv]: https://github.com/anonymous-report-421/GPT-as-Policy/blob/8f3d362b077d8efb77e2a7274d5b2c20e2243846/public_results/scores.csv
[rhcode]: https://github.com/BinceQu/RoboHarness
[rhpaper]: https://arxiv.org/abs/2610.14018v3
[rhruns]: https://roboharness-lab.github.io/astra/
