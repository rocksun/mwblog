<!--
title: 保持镜像不变，灵活改变运行环境
cover: https://cdn.thenewstack.io/media/2026/11/d04814c1-thumbnail-25-1024x576.png
summary: 本文介绍了AWS推出的Nitro Sandboxes技术，该技术允许开发者在不改变容器镜像的前提下，通过硬件级隔离在同一EC2实例中安全运行AI智能体等容器工作负载，解决了企业将智能体投入生产环境时的安全和隔离难题。
-->

本文介绍了AWS推出的Nitro Sandboxes技术，该技术允许开发者在不改变容器镜像的前提下，通过硬件级隔离在同一EC2实例中安全运行AI智能体等容器工作负载，解决了企业将智能体投入生产环境时的安全和隔离难题。

> 译自：[Keep the image, change where it runs](https://thenewstack.io/aws-nitro-sandboxes-agents/)
> 
> 作者：Chris J. Preimesberger

**一个编码智能体已经编写好了一个脚本，并希望运行它。** 这个脚本可能完全符合开发者的预期。然而，接下来的决策权属于人类。

构建该系统的团队必须回答一连串的问题：这段代码应该在哪里运行？一旦它启动，它应该能够访问什么？

这个脚本没有投票权。

在盐湖城最近举行的 [KubeCon + CloudNativeCon](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/) 会议上，《The New Stack》的 Frederic Lardinois 询问了 AWS 高级产品经理 [Mike Stefaniak](https://www.linkedin.com/in/mike-stefaniak/)，是什么阻碍了更多团队将智能体投入生产环境。

Stefaniak 表示，他看到少数大型客户在大力投入。许多其他客户仍在摸索安全和身份验证问题。大会上公布的 [AWS Nitro Sandboxes](https://aws.amazon.com/blogs/compute/nitro-sandboxes-hardware-isolation-for-every-eks-pod-ecs-task-and-ec2-workload/) 为开发者提供了一个隔离的场所来运行容器工作负载，从而解决了一部分问题。

## 保持镜像不变，灵活改变运行环境

Stefaniak 将 Nitro Sandboxes 描述为一种将 Nitro 虚拟机监控程序的隔离能力引入单个 [EC2](https://aws.amazon.com/pm/ec2/) 实例中多个工作负载的方法。每个沙箱都从父实例中获取 CPU 和内存。

> “你不需要改变你的容器镜像。”

Stefaniak 表示，在 [EKS Auto Mode](https://aws.amazon.com/containers/) 或 [ECS Managed Instances](https://aws.amazon.com/ecs/managed-instances/) 上，运行时配置会告诉 AWS 将工作负载放置在沙箱中。

“你不需要改变你的容器镜像。”

这对拥有现有构建流水线、希望在不围绕新打包模型重新构建应用程序的情况下更改工作负载运行方式的开发者来说非常重要。Stefaniak 说，运行标准 EC2 实例的团队也可以使用这些沙箱，只需进行更多设置来连接运行时即可。

用例不仅限于智能体。SaaS 提供商通常可能需要将客户放在不同的节点或集群上以隔离他们的工作负载。Stefaniak 看到了一种在同一节点上运行多个租户同时保持其工作负载隔离的机会。这意味着需要管理的集群会减少，花一个下午协调升级的人都会欣赏这种好处。

## 决定什么可以离开沙箱

Stefaniak 区分了隔离模式和机密模式。他说，在机密模式下，父实例无法检查沙箱内部的内容。证明（Attestation）还为软件供应商或模型提供商开辟了一种分发选项。它可以将加密的代码或模型构件运送给客户，并使用策略来控制它们在哪里可以被解密和运行。

> “在运行智能体时，隔离只是拼图的一部分。”

不需要网络访问的工作负载可以在没有配置网络接口的机密沙箱中运行。需要调用模型或查询服务的智能体会引发另一系列问题。

Stefaniak 说：“在运行智能体时，隔离只是拼图的一部分。”

Stefaniak 确定了工作负载身份和出口控制是另外两个部分。团队需要决定智能体使用什么身份以及它可以访问哪些目的地。他描述了希望模型调用通过批准的网关的客户，他们可以在那里应用治理策略并跟踪支出。AWS 正在探索如何强制执行该路径，包括 [Envoy](https://aws.amazon.com/marketplace/pp/prodview-b25gyv774ip44) 可能发挥的作用。

> “我认为临界点已经临近。”

采访还深入探讨了 AWS 为 Linux 和 containerd 做出的贡献，以及为什么该公司希望 [Nitro Sandboxes](https://aws.amazon.com/blogs/compute/nitro-sandboxes-hardware-isolation-for-every-eks-pod-ecs-task-and-ec2-workload/) 与新兴的开源编排项目协同工作。

Stefaniak 表示与 Agent Sandbox 的集成已经在进行中，并将 Agent Substrate 的工作描述为早期的概念验证。“我认为临界点已经临近，”Stefaniak 说。

请在 [《The New Stack》的 YouTube 频道](https://www.youtube.com/@TheNewStack)上观看**完整采访**，了解 Stefaniak 关于如何让团队放心将智能体投入生产环境的看法、SaaS 开发者如何使用相同的隔离技术，以及为什么当智能体需要触及沙箱外部时，一些最艰难的工作才刚刚开始。