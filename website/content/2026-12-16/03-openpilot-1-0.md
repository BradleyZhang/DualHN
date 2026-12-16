---
title: '开放飞行员 1.0'
date: 2026-12-16T19:19:55+08:00
draft: false
source: "Hacker News"
originalTitle: 'Introducing openpilot 1.0'
originalUrl: "https://blog.comma.ai/openpilot1.0/"
hnUrl: ""
points: 
comments: 
---

> ## Drives like you do.

像你一样驾驶。

> openpilot 1.0 learned to drive by watching people drive. In training, we ask one question: “Given this video, how would a human steer and accelerate?” Nobody wrote a rule for stopping at a red light, staying between lane lines, or slowing for a curve. openpilot picked those up on its own from 10 million minutes of human driving.

openpilot 1.0 通过观察人们驾驶学会了驾驶。在训练中，我们只问一个问题：“Given this video, how would a human steer and accelerate？”没有人为红灯停车、保持在车道线之间或过弯减速编写规则。openpilot 从 1000 万分钟的人类驾驶数据中自行掌握了这些。

> ## Hands off. Eyes on.

双手离开，双眼注视。

> With an attentive driver, openpilot can drive for hours without a disengagement. Its vision-based driver monitoring system helps the driver stay attentive, and new in openpilot 1.0, sleep detection is always on, even when openpilot isn’t engaged. Think forward collision warning, but for falling asleep.

配合专注的驾驶员，openpilot 可连续行驶数小时而无需接管。其基于视觉的驾驶员监控系统可帮助驾驶员保持专注，而 openpilot 1.0 新增的睡眠检测功能始终保持开启，即便在 openpilot 未接管驾驶时也是如此。可将其理解为前向碰撞预警，但针对的是驾驶员入睡场景。

> ## Plugs into the car you already own.

## 连接到你已拥有的车辆

> The “car” half of self-driving cars was never the problem. That’s why openpilot supports 335 cars from 26 brands, including Toyota, Hyundai, Ford, and Rivian. Just as CarPlay upgrades your maps and music, openpilot upgrades your car’s cruise control. And with comma four, it plugs into your car in 5 minutes. [See if your car is supported.](https://comma.ai/vehicles)

“car” 半 of self-driving cars was never the problem. => 自动驾驶汽车的 “car” 部分从来不是问题。

That’s why openpilot supports 335 cars from 26 brands, including Toyota, Hyundai, Ford, and Rivian. => 因此 openpilot 支持 335 部车辆， 来自 26 个品牌，包括 Toyota 、 Hyundai 、 Ford 和 Rivian。

Just as CarPlay upgrades your maps and music, openpilot upgrades your car’s cruise control. => 正如 CarPlay 升级你的地图和音乐， openpilot 升级你的车辆巡航控制。

And with comma four, it plugs into your car in 5 minutes. => 而且 comma four 在 5 分钟内即可插入你的车辆。

[See if your car is supported.](https://comma.ai/vehicles) => [看看你的车是否受支持。](https://comma.ai/vehicles)

> ## Advancing the open frontier of autonomy.

## 开拓自主性的前沿。

> We’ve been building in the open since day one. Our research, datasets, and code are all public, and openpilot is free for anyone to use, fork, and ship. It was the first end-to-end driving policy shipped to users in the real world: steering in 2021, acceleration in beta in 2022, and now both in 1.0. **On NVIDIA’s own driving benchmark, openpilot achieves [state-of-the-art performance](https://blog.comma.ai/1.0release-model-card/#alpasim-closed-loop)** compared to leading open-source driving models like NVIDIA Alpamayo and Qwen-Drive.

我们从第一天起一直在公开开发。我们的研究、数据集和代码全部公开，而 openpilot 对任何人都免费使用、分叉和发布。这项是首个真正推向用户现实世界的端到端驾驶策略：2021 年实现转向，2022 年 beta 阶段实现加速，现在在 1.0 版本中也有。**在 NVIDIA 的自己的驾驶基准测试中，openpilot 取得了最先进性能（https://blog.comma.ai/1.0release-model-card/#alpasim-closed-loop），相比于领先的开源驾驶模型如 NVIDIA Alpamayo 和 Qwen-Drive。**
