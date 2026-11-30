![In this episode of The New Stack Podcast, recorded at KubeCon + CloudNativeCon North America 2026, Matt Burns speaks with CloudBolt CEO, Alexander Thomson and CloudBolt COO, Yasmin Rajabi about GPU optimization, Kubernetes resource management and building trust in AI-driven automation.](https://cdn.thenewstack.io/media/2026/11/528741cf-thumbnail-26-1024x576.png)

**一张云账单可以告诉你你在 GPU 上花了多少钱。**但当财务部门询问是哪个工作负载推动了成本增长，或者当工程师想知道集群是否能在不增加节点的情况下处理另一个任务时，它就没那么大帮助了。在设备级别，GPU 看起来似乎已被占用，但分配给工作负载的一些容量实际上却闲置了。

这些是需要解决的不同问题，即使它们出现在同一行账单上。

视频

在盐湖城举行的 [KubeCon + CloudNativeCon](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/) 会议上，*The New Stack* 的 Matt Burns 与 CloudBolt 首席执行官 [Alexander Thomson](https://www.linkedin.com/in/adthomson7/) 和首席运营官 [Yasmin Rajabi](https://www.linkedin.com/in/yasminrajabi/) 进行了交谈，探讨了为什么不断增长的 AI 基础设施成本正受到高管和董事会越来越多的关注。

曾经由基础设施团队内部消化的问题，现在不仅有了截止日期，很可能还附带了来自 CFO 的日历邀请。“我们必须提高我们花钱的效率，”Thomson 告诉 TNS。

## 顺着成本找 Pod

[CloudBolt](https://www.cloudbolt.io/) 借助 KubeCon 宣布推出针对 [Kubernetes 的 GPU 优化](https://www.cloudbolt.io/blog/kubecon-2026-ai-kubernetes-optimization/)功能。Rajabi 表示，该产品可收集 Pod 级别的使用指标，并以分钟级的精度将它们映射到云成本数据中。这让平台工程师能够查看哪些工作负载正在增加开销、GPU 容量在何处闲置，以及 GPU 消耗了多少功率。它还会推荐一些更改，例如将工作负载迁移到不同的节点类型。

“我们将其映射回云成本，以便你获得每个 Pod 准确的 GPU 成本，”Rajabi 说。

这种细节改变了与应用程序团队的对话方式。工程师不用再要求每个人少用 GPU，而是可以指出某个工作负载并询问其当前放置位置是否合理。如果某些任务可以在其他节点类型上运行，这可能会为需要它们的任务释放稀缺的容量。

我们的采访还涵盖了 CloudBolt 将网络和存储费用追溯到单个容器的工作，这有助于解释为什么即使 GPU 账单看起来保持稳定，总账单仍在不断上升。

## 更便宜的集群依然必须挺过周一早晨

Rajabi 表示，在部署 CloudBolt 的智能体几分钟内，就会开始出现优化建议。团队可以在启用自动化之前预览更改。这很重要，因为同一个集群中可能既有占用闲置容量的工作负载，也有已经承受压力的工作负载。Rajabi 描述了一项检测 CPU 压力的功能，因此团队可以在工作负载遇到麻烦之前为其提供更多资源。

> “当智能体做错了事时，你是否有故障保护、自动回滚以及到位的治理机制？”

当智能体能够根据这些建议采取行动时，风险就会上升。Thomson 告诉 TNS，他会让智能体预订酒店，因为如果事情搞砸了，他可以重新预订。而生产环境故障提供的灵活性要少得多。Rajabi 围绕着做出错误决定后会发生什么，来构建工程学上的问题。

“当智能体做错了事时，你是否有故障保护、自动回滚以及到位的治理机制？”Rajabi 说。

两人讨论了策略如何限制建议，以及审计追踪如何帮助团队在委托更多工作时了解发生了什么。同样的问题也适用于相反的方向。如果智能体可以配置基础设施，谁来设定其预算？CloudBolt 将其视为一项更广泛工作的一部分，旨在治理智能体可以做什么、它们可以使用哪些凭据以及它们如何进行通信。

在 [*The New Stack* 的 YouTube 频道](https://www.youtube.com/@TheNewStack)上观看**完整采访**，了解 Rajabi 对平台工程师在安装该工具后所看到内容的演练，Thomson 对客户何时开始看到 AI 支出回报的看法，以及他们关于如何在保持足够冗余空间以应对下一波高峰的同时回收容量的讨论。

文章 [CloudBolt wants to show which Kubernetes pods run up the GPU bill](https://thenewstack.io/cloudbolt-gpu-cost-kubernetes/) 最初发布于 [The New Stack](https://thenewstack.io)。