<!--
title: 核对已知，审视对象：Kubernetes条件授权解析
cover: https://cdn.thenewstack.io/media/2026/12/8ef8b732-thumbnail-30-1024x576.png
summary: 本文介绍了Kubernetes 1.38引入的条件授权机制，探讨了如何结合AWS Cedar策略语言解决Kubernetes工作负载和AI智能体的精细化权限控制与安全风险问题。
-->

本文介绍了Kubernetes 1.38引入的条件授权机制，探讨了如何结合AWS Cedar策略语言解决Kubernetes工作负载和AI智能体的精细化权限控制与安全风险问题。

> 译自：[Check what you know, then check the object](https://thenewstack.io/kubernetes-conditional-authorization-cedar/)
> 
> 作者：Chris J. Preimesberger

**Kubernetes 角色可以允许部署 bot 更新应用程序。** 这在有人提出更具体的问题之前非常有用。该 bot 是否只有在更改不包含特权容器的情况下才能更新部署？动词仍然是 *update*。其安全影响取决于请求中的内容。

周三发布的 [Kubernetes 1.38](https://kubernetes.dev/resources/keps/5681/) 将[条件授权](https://kubernetes.dev/resources/keps/5681/)作为 Alpha 特性引入。它允许授权者向请求附加条件，Kubernetes 可以在稍后看到拟议的更改时对其进行检查。对于部署 bot 而言，这可能意味着只有在更新排除了特权容器的情况下，才被允许更新应用程序。

上个月在盐湖城举行的 [KubeCon + CloudNativeCon](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/) 大会上，《The New Stack》的 Nick Lucchesi 向 [AWS 开源 Cedar](https://aws.amazon.com/about-aws/whats-new/2023/05/cedar-open-source-language-access-control/) 团队的高级应用科学家 [Lucas Käldström](https://www.linkedin.com/in/luxas/) 提出了这个问题。在智能体使得人们迫切需要了解软件能代表某人做多少事情之前，Käldström 就已经开始从事 Kubernetes 授权工作了。一项对更细粒度权限的长期诉求引起了他的注意。

Käldström 对 TNS 表示：“这彻底吸引了我这个技术宅。”

## 核对已知，审视对象

Kubernetes 基于角色的访问控制（RBAC）可以授予更新部署的权限。团队可以将其与验证准入策略或 Webhook 结合使用，以检查拟议的对象。这确实可行，但工程师必须从散落在不同地方的规则中拼凑出什么被允许。

Käldström 使用策略语言 Cedar 构建了一个[概念验证授权器](https://github.com/upbound/kubernetes-cedar-authorizer)。它可以从 Kubernetes 已经知道的细节开始，例如谁发出了请求、他们想做什么以及他们的目标是哪个命名空间。部分评估允许授权者利用这些信息解决它能解决的问题，并推迟任何依赖于对象的检查。其余的条件在验证期间进行检查，此时准入插件已经有机会修改该对象。

Käldström 说：“我们不断推进，并尽力做到最好。”

对于部署 bot 而言，这意味着授权决策可以考虑到 Kubernetes 实际准入的工作负载。开发人员可以根据他们愿意允许的更改来表达权限。

## 寻找无人意图授予的权限

Cedar 的自动化推理工具使工程师能够就策略如何协同行为提出问题。Käldström 举了一个例子：一个智能体既可以读取内部数据，又可以写入外部目标。单独审查任何一个权限都可能会忽视当同一个智能体同时拥有这两者时可能发生的情况。数学求解器可以搜索这些权限相匹配的情况，并为团队提供一个具体的例子来检查。

Käldström 告诉《The New Stack》：“当情况变得复杂时，我不可能想到所有可能的情况，对吧？”

当智能体调用使用其自身凭据与 GitHub 进行通信的[模型上下文协议（MCP）](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro)服务器上的工具时，审查会变得更加棘手。团队必须考虑到调用者可以直接做什么，以及服务器可以代表调用者做什么。在第一跳就停止的权限审查可能会漏掉第二跳增加的访问权限。

在另一项实验中，Käldström 的 [Cedar Woodpecker 概念验证](https://github.com/luxas/cedar-woodpecker)探讨了如何对这些路径进行建模，并检查组合权限是否越过了团队打算执行的边界。这个名字源于他的观察：啄木鸟会在树上寻找柔软的部位。当有更简单的路线可用时，去啄最坚硬的部分是没有什么回报的。

在 [*The New Stack* 的 YouTube 频道](https://www.youtube.com/@TheNewStack)上观看**完整访谈**，了解 Käldström 对条件授权的详细介绍，以及他对团队在为智能体提供另一个工具之前可以检查哪些内容的解释。他希望开发人员提出的问题是，添加该工具对整个系统的权限有什么影响。