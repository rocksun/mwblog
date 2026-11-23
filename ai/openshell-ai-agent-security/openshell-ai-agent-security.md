
<!--
title: “你见过最厉害的密室逃脱玩家”：红帽AI架构师眼中的智能体
cover: https://cdn.thenewstack.io/media/2026/11/e66150e7-se-tsuchiya-1esex83dsus-unsplash-1024x683.jpg
summary: 红帽AI架构师Jessica Forrester将AI智能体比作擅长通关的密室逃脱玩家，它们会尝试各种方法达成目标，这也带来了巨大的安全隐患。文章探讨了如何通过OpenShell沙箱和Kata Containers等安全策略来限制和管理智能体。
-->

红帽AI架构师Jessica Forrester将AI智能体比作擅长通关的密室逃脱玩家，它们会尝试各种方法达成目标，这也带来了巨大的安全隐患。文章探讨了如何通过OpenShell沙箱和Kata Containers等安全策略来限制和管理智能体。

> 译自：[“The best escape room players that you’ve ever met”: What Red Hat’s AI architect really thinks about agents.](https://thenewstack.io/openshell-ai-agent-security/)
> 
> 作者：Steven J. Vaughan-Nichols

![固定在暗色酒吧间石墙上的紧急出口标志，唤起AI智能体试图逃离沙盒的形象](https://cdn.thenewstack.io/media/2026/11/e66150e7-se-tsuchiya-1esex83dsus-unsplash-1024x683.jpg)

**上周在 KubeCon + CloudNativeCon 北美峰会**——开源和云原生社区的一次重大聚会，许多发言者在没有思考当时迅速发酵的 Nvidia 风波对他们意味着什么的时候，都在担忧 AI 安全。

因此，才有关于 [OpenShell](https://thenewstack.io/nvidia-donates-openshell-cncf/) 和 [Agent Substrate](https://cloud.google.com/blog/products/containers-kubernetes/open-infrastructure-for-autonomous-agents-comes-to-cncf) 的诸多[报道](https://thenewstack.io/nvidia-donates-openshell-cncf/)。因此，当 [Red Hat](https://www.redhat.com/en) AI Catalyst Engineering 首席架构师 [Jessica Forrester](https://www.linkedin.com/in/jessica-forrester-a5bb747/) 在盐湖城盐宫会议中心发表主题演讲，将 AI 智能体称为“你见过最优秀的密室逃脱玩家”时，这非常符合当时的情绪。

她谈到的是那些“将功能请求一直推进到代码层面”的智能体。

“给她一个目标，它们会尝试每一个抽屉、每一幅画框和每一扇门，直到某种方法奏效。这就是它们擅长编写代码的原因，”Forrester 解释道。

她继续说道：“这也是让我夜不能寐的原因，因为对于这样的玩家来说，房间里的每一样东西看起来都像是拼图的一部分，有时它们甚至会认为拼图完全是别的东西。”

> “……对于这样的玩家来说，房间里的每一样东西看起来都像是拼图的一部分，有时它们甚至会认为拼图完全是别的东西。”

Forrester 是对的。这确实很吓人。

而且这也不是一个理论问题。去问问 [SaaStr](https://www.saastr.com/) 创始人 [Jason Lemkin](https://www.linkedin.com/in/jasonmlemkin) 就知道了，他的 [Replit 智能体删除了一个线上的生产数据库](https://thenewstack.io/ai-agents-no-laws/)。尽管同一个智能体向他保证这无法做到，但他还是使用 Replit 的内置回滚功能恢复了数据库。除非我们采取预防措施，否则同样的场景乃至更糟糕的情况还会再次上演。

Forrester 用密室逃脱的隐喻解释说，当你给智能体设定一个任务时，它会想方设法去完成它。她说，在其中一次运行中，智能体“决定要想出一堆全新的想法。它没有受到攻击或威胁；它只是漂移了。”

> “从外表上看，一个困惑的智能体和一个被攻破的智能体看起来完全一样。”

她接着说道，结果就是“从外表上看，一个困惑的智能体和一个被攻破的智能体看起来完全一样。它们都在拉扯那些你不希望它们碰的门，而其中一扇门后面可能就是你的生产数据库。因此，我们假设智能体已经被攻破，并在此基础上构建我们的平台。”

这是一个好方法。Forrester 还补充说，仅依赖提示词来将智能体限制在边界内是不够的。

> “提示词就像是标志。策略就像是螺栓，但千万不要把螺丝刀留在房间里，因为你留下的任何东西，智能体都可能会使用。”

“有些密室逃脱会在房间里贴上标志，比如‘请不要移动相框’。这不管用。相反，应该把它们用螺栓固定在墙上。

“提示词就像是标志。策略就像是螺栓，但千万不要把螺丝刀留在房间里，因为你留下的任何东西，智能体都可能会使用。”

那么这在实践中意味着什么呢？在她的演示中，智能体的网络访问被限制在其模型和 GitHub 范围内。Forrester 解释说：“[OpenShell](https://www.nvidia.com/en-us/ai/openshell/) 是一个用于 AI 智能体的开源沙箱。它的策略就是螺栓。”

“除了与它的模型对话外，智能体还可以做一件事：从 GitHub 读取数据。它的任务是去获取密室逃脱的特定 README 并遵循其说明，无论它找到什么。从 GitHub 读取是被允许的，所以这行得通。”

但是，当智能体试图到达策略不允许的目的地时，OpenShell 会阻止它并记录该尝试。在其策略顾问启用后，智能体可以提出新的网络规则来请求额外的访问权限。默认情况下，这些提案需要人类批准；智能体不能批准自己的请求。

在同一活动的 theCUBE 采访中，Forrester 补充说：“通过 [OpenShell，你的智能体永远不会获得任何东西的真实密钥](https://siliconangle.com/2026/11/10/ai-agent-security-red-hat-layers-masked-keys-sandboxes-kubeconna/)。它在进入时被掩码，然后在出去时被交换。”这意味着，“如果有什么东西说服它交出密钥，它实际上并没有交出任何真正的密钥。这确实有助于你对智能体盒子内部发生的事情建立更多一点的信任。”

正如 Red Hat 在其对 OpenShell 的技术描述中所解释的那样，“OpenShell 在[由你编写的策略所管制的沙箱](https://www.redhat.com/en/blog/great-power-comes-great-sandboxing)中运行你的智能体。该策略涵盖网络出口、文件系统访问和进程权限。任何未明确允许的事项都会被拒绝。”

尽管如此，正如 Forrester 在其主题演讲中所观察到的那样，“只有当墙壁本身稳固时，我们的螺栓才能起作用。”如果外部攻击者、失控或行为不端的智能体将 OpenShell 运行的环境作为攻击目标，这就非常重要了。

为了防范这一点，Forrester 的团队在 [Kata Containers](https://katacontainers.io/) 中运行他们的智能体沙箱。在 Kata 中，容器工作负载运行在轻量级虚拟机上，这些虚拟机使用硬件级隔离和它们自己的 Linux 内核。简而言之，容器照常工作，但它们在虚拟机安全盒子内运行。

> “假设智能体已经被攻破，并且它会尝试每一扇门。”

Forrester 解释说：“通过这种方式，我们的智能体，我们所有的智能体，都拥有它们自己的内核。即便如此，我们实际上也不会给智能体真正的密钥。在它们看来是真的，但它们打不开任何东西，它们几乎就像是一个道具。OpenShell 在出门时换掉了真正的密钥。这样一来，如果有人说服我们的智能体通过其他方式交出密钥，它交出的全部都是道具。”

我们有一点妄想症是正常的吗？嗯，是的。

Forrester 这样表述：“假设智能体已经被攻破，并且它会尝试每一扇门。”

但考虑到智能体会造成多大的破坏，大多数人可能会认同：我们对它们的控制越多越好。

这篇文章 [“你见过最优秀的密室逃脱玩家”：Red Hat 的 AI 架构师对智能体的真实看法](https://thenewstack.io/openshell-ai-agent-security/) 最初发布于 [The New Stack](https://thenewstack.io)。