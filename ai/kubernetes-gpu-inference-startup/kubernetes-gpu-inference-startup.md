<!--
title: 让Kubernetes承担更多工作
cover: https://cdn.thenewstack.io/media/2026/11/05aacb78-thumbnail-19-1024x576.png
summary: 本文介绍了AWS EKS如何通过容量预留、动态资源 allocation 以及缓存编译产物等技术，帮助开发者解决AI大模型推理和训练中的GPU硬件紧缺与漫长启动等待问题，让Kubernetes承担更多任务。
-->

本文介绍了AWS EKS如何通过容量预留、动态资源 allocation 以及缓存编译产物等技术，帮助开发者解决AI大模型推理和训练中的GPU硬件紧缺与漫长启动等待问题，让Kubernetes承担更多任务。

> 译自：[Give Kubernetes more to do](https://thenewstack.io/kubernetes-gpu-inference-startup/)
> 
> 作者：Chris J. Preimesberger

**等待另一个 AI 模型副本来处理流量需要八分钟，这是一个很长的时间**。当请求已经涌入时，这种等待会显得格外漫长。尽管 Kubernetes 可以调度另一个副本，但仍然需要配置文件硬件、拉取容器镜像、加载模型权重以及编译 GPU 代码。

自动扩缩容工具收到了消息，但模型还在“穿衣打扮”。

在本月的盐湖城 [KubeCon + CloudNativeCon](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/) 大会上，*The New Stack* 的 Matt Burns 采访了 [Amazon Elastic Kubernetes Service (EKS)](https://aws.amazon.com/pm/eks/) 的高级工程经理 [Sajjan Gundapunnedi](https://www.linkedin.com/in/sgundapu/)，探讨了开发者在这八分钟里可以做些什么。他们的对话从争夺 GPU 的激烈竞争开始，深入探讨了决定这些 GPU 实际工作量的工程决策。

Gundapunnedi 告诉 TNS：“对 GPU 容量或任何加速计算容量的需求在各地都超过了供应。”

## 让Kubernetes承担更多工作

在我们的采访中，Gundapunnedi 描述了通过 [EKS Auto Mode](https://aws.amazon.com/eks/) 和 Kubernetes 节点调配工具 [Karpenter](https://docs.aws.amazon.com/eks/latest/best-practices/karpenter.html) 来排列加速容量的两种方法。[按需容量预留（On-Demand Capacity Reservations）](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/capacity-reservation-overview.html)可在特定[可用区（Availability Zone）](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-availability-zones.html)内确保容量，具体取决于可用性。[容量块（Capacity Blocks）](https://aws.amazon.com/ec2/capacityblocks/)允许团队为未来的固定时间窗口预定容量。这为计划进行训练或微调运行的团队提供了一种围绕预留来调度任务的方法。

> Gundapunnedi 告诉 TNS：“这能让你的任务实现更快的通信。”

硬件到位后，设备放置就至关重要了。借助 EKS Auto Mode 中对 NVIDIA GPU 和[弹性fabric适配器（Elastic Fabric Adapters）](https://aws.amazon.com/hpc/efa/)的[动态资源分配（Dynamic Resource Allocation）](https://aws.amazon.com/blogs/containers/unlocking-next-generation-ai-performance-with-dynamic-resource-allocation-on-amazon-eks-and-amazon-ec2-p6e-gb200/)支持，开发者可以指定工作负载需要的设备，并请求在同一 PCIe 路由上配备 GPU 和适配器。

*TNS* 的采访中，Gundapunnedi 表示：“这能让你的任务实现更快的通信。”

训练和微调任务会重复交换数据。等待这些交换所花费的时间可能会导致 GPU 闲置，即使计费仍在继续。让 Kubernetes 在放置工作负载时考虑硬件拓扑，可以帮助缩短这种等待时间。

## 那八分钟去哪了

推理带来了不同的调度问题。流量呈爆发式增长，新的副本必须在对其需求依然存在时变得有用。

Gundapunnedi 向我们介绍了他的团队尝试过的方法，首先是在 Karpenter 中使用容量缓冲区，以便在流量激增期间副本可以落在现有节点上。他还描述了使用可寻址 OCI（seekable OCI）并行拉取和解压容器镜像，以及使用 vLLM 和 [Run:ai Model Streamer](https://docs.vllm.ai/en/stable/models/extensions/runai_model_streamer/) 并行下载模型权重。

对于示例中的较小模型，编译成本特别高。节点上的每个副本都在重复相同的工作。团队将编译后的构件缓存在节点上，以便后续副本可以重用它们。Gundapunnedi 指出了带来的回报。

> “对我们来说，这是性价比最高的配置调优，带来了最大的收益。”

Gundapunnedi 说：“对我们来说，这是性价比最高的配置调优，带来了最大的收益。”

讨论还涉及团队想要拥有多少基础设施。在 Auto Mode 中，AWS 管理工作节点镜像、打包的插件及其升级生命周期，并运行 Karpenter 控制器。对于需要 Auto Mode 尚未涵盖的配置的团队，Gundapunnedi 推荐了独立运行的 Karpenter。

对于应用开发者而言，当工作从部署模型转向维护使其保持运行的机械装置时，这种区别就很重要了。

在 [*The New Stack* 的 YouTube 频道](https://www.youtube.com/@TheNewStack)上观看**完整采访**，了解 Gundapunnedi 对启动瓶颈的剖析，以及他对 GPU 共享、工作负载队列和推理路由未来发展的看法。