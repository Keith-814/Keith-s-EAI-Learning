---
layout: post
lang: zh-CN
title: "GPT 控制机器人：6 个开源项目"
date: 2026-12-15
author: Keith
categories: research
tags: [GPT-6.3 Astra, Robot-Use Agent, 机器人控制, 机械臂, 文献调研]
excerpt: "3 个 GPT-6.3 Astra API 项目和 3 个 GPT-6 Astra 项目的控制方式与实验结果。"
---

## GPT-6.3 Astra API

| 开源项目 | GPT 控制方式 | 作者报告的结果 |
| --- | --- | --- |
| [RoboRookie][rread] | 看 RGB 图像，直接指定双臂末端位姿和夹爪开度 | 双臂仿真 [41/60 成功（68.3%）][ragg] |
| [EVO-RUA][eread] | 调用 RGB-D 三维定位、移动和夹爪工具 | RoboDojo 仿真 [40 项任务中 30 项满分][ecsv] |
| [SO-101 Geometric-Agentic][gread] | 检查 SmolVLA 抓取结果，抓空后指定像素位置补抓 | 真机海绵入筒 [10/10 成功，其中 8 次靠补抓][glog] |

## GPT-6 Astra

| 开源项目 | GPT 控制方式 | 作者报告的结果 |
| --- | --- | --- |
| [RoboDawn][dread] | 根据示范输出相对位移、旋转和夹爪指令 | RoboTwin 2.0 仿真成功率 [无示范 53.2%，一次示范 73.6%][dpaper] |
| [PyRUA-Lean][lread] | 在线编写 Python，组合感知和运动指令 | 700 个仿真实例成功率 [工具调用 63.1%，代码执行 71.7%][lpaper] |
| [GPT-as-Policy][tread] | 直接生成动作，或修正 π₀.₅ 的候选动作 | RoboDojo 仿真成功率 [直接控制 26%，混合控制 48%][tcsv] |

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
