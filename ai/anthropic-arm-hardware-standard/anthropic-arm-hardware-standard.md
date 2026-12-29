<!--
title: Anthropic希望AI智能体控制物理硬件
cover: https://cdn.thenewstack.io/media/2026/12/77b9c5cd-getty-images-myh7w9jksyi-unsplash-1024x576.jpg
summary: Anthropic与Arm合作推出模型硬件标准，旨在让授权的AI智能体能够跨网络发现并协同控制物理硬件设备，同时确保设备级安全。
-->

Anthropic与Arm合作推出模型硬件标准，旨在让授权的AI智能体能够跨网络发现并协同控制物理硬件设备，同时确保设备级安全。

> 译自：[Anthropic wants AI agents to control physical hardware](https://thenewstack.io/anthropic-arm-hardware-standard/)
> 
> 作者：Amanda Caswell

**Anthropic[周三宣布](https://www.anthropic.com/news/model-hardware-standard-arm)**，Arm已成为[模型硬件标准](https://modelhardwarestandard.com/)（MHS）的领先共同开发者，该规范扩展后将允许授权的智能体在网络中发现并协调物理设备集群，且不会覆盖设备级的安全控制。

## 网络化集群与微型芯片

MHS最初由Anthropic和HHMI Janelia研究园区设计用于科学研究，现在它支持整个网络化设备集群和低功耗硬件，包括可以直接与智能体通信的温度传感器。

> Anthropic表示，其收到的机构参与研究预览的请求数量是最初预计的46倍……

Anthropic表示，其收到的机构参与研究预览的请求数量是最初预计的46倍，不过该公司未透露基数。

## AI智能体操作硬件

正如Anthropic在其[8月27日研究预览公告](https://www.anthropic.com/news/model-hardware-standard-research-preview)中所解释的，MHS驱动程序公开了 `read` 和 `write` 原语，并根据描述设备功能、物理特征和操作限制的自然语言元数据生成参考文件。

这种与模型无关的规范支持[MCP](https://thenewstack.io/model-context-protocol-roadmap-2026/)、命令行接口和API，允许智能体为原本需要重复进行模型推理的操作生成确定性脚本。在早期的一项实验中，Claude通过观察其最初的调整编写了一个脚本，从而自动完成了激光对准。

## Arm的开源Device Connect

Arm贡献了其采用Apache 2.0许可的[Device Connect](https://github.com/arm/device-connect)协议，该协议支持直接的设备间通信，并通过发布-订阅消息传递扩展到数千个网络化设备。其[发现工具](https://deviceconnect.dev/)允许智能体按功能或物理位置定位设备，从而在集群扩展时减少了修改编排代码的需求。

> AWS正在向Strands Robots添加对MHS的原生支持，这是其开源Strands Agents SDK的延伸，用于将AI智能体连接到物理设备。

AWS正在向Strands Robots添加对MHS的原生支持，这是其开源Strands Agents SDK的延伸，用于将AI智能体连接到物理设备。Universal Robots计划在其PolyScope X软件中纳入智能体控制，而半导体制造商Infineon和NXP则在[探索硬件和软件集成](https://newsroom.arm.com/news/arm-anthropic-model-hardware-standard)。

## 设备级安全缺口

在MHS下，设备所有者决定[智能体可以请求哪些操作](https://thenewstack.io/ai-agent-security-lifecycle/)，而单个设备则强制执行自身的安全限制，从而将编排层留在协调共享物理工作空间的机器之间的操作。

> 运行自定义的机器人端软件时，除非明确指示规划智能体交替其移动，否则两个机械臂会同时运行。

AWS在一次[集群编排演示](https://aws.amazon.com/blogs/physical-ai/physical-ai-for-autonomous-fleet-operations-multi-robot-task-planning-on-aws/)中阐述了这一工程挑战，该演示任务是将两个物理机械臂的物体放置在共享容器中。运行自定义的机器人端软件时，除非明确指示规划智能体交替其移动，否则两个机械臂会同时运行。

在另一项使用MHS的测试中，AWS将一个模拟机器人连接到AWS IoT Core，并验证它拒绝了恢复操作的未经授权的指令，并且重启机器人需要来自人类操作员的密码学签名指令。

MHS目前仍处于研究预览阶段，计划稍后发布开源版本。Anthropic和Arm均未透露在该规范下测试的最大集群规模，也没有公布并发硬件操作的性能基准。