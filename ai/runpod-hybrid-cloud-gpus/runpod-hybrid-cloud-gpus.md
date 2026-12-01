<!--
title: Runpod现在可以帮你管理你已经拥有的GPU了
cover: https://cdn.thenewstack.io/media/2026/11/adad4c7e-runpod-billboard-768x1024.jpg
summary: Runpod推出混合云服务，允许企业将自有或租用的GPU纳入Runpod的编排层统一管理，通过标准工具进行部署，仅在需求超出时调用云端算力，有效应对当前碎片化的算力市场。
-->

Runpod推出混合云服务，允许企业将自有或租用的GPU纳入Runpod的编排层统一管理，通过标准工具进行部署，仅在需求超出时调用云端算力，有效应对当前碎片化的算力市场。

> 译自：[Runpod can now manage the GPUs you already own](https://thenewstack.io/runpod-hybrid-cloud-gpus/)
> 
> 作者：Frederic Lardinois

[Runpod](https://www.runpod.io/) 于周二推出了 [Runpod Hybrid Cloud](https://www.runpod.io/hybrid-cloud)，该服务将公司已经拥有或租用的 GPU 纳入 Runpod 的编排层中。开发人员可以使用与在 Runpod 自有云上相同的工具向这些机器进行部署，而 Runpod 的算力仅在需要时才会介入。

由于全球 [GPU 危机](https://www.runpod.io/blog/the-gpu-supply-supercycle-is-here)，AI 团队现在经常在各种云平台以及自己的几机架服务器之间运行工作负载。

[Runpod](https://thenewstack.io/runpod-ai-infrastructure-reality/) 最初是通过提供其两位[创始人的地下室](https://www.runpod.io/blog/a-note-to-the-developers-who-built-runpod-with-us)里的 GPU 起家的，现在它希望管理这一切。

![](https://cdn.thenewstack.io/media/2026/11/437c7550-runpod-hybrid-cloud-screenshot.png)

Runpod 混合云。图片来源：Runpod。

### 卖方市场

Runpod 联合创始人兼 CEO Zhen Lu 告诉 *The New Stack*，无论好坏，我们现在都处于“更多的卖方市场”。他指出，超大规模云厂商过去似乎拥有无限的计算能力。但现在，提供商决定了你获得多少算力以及需要支付多少费用——而且他们不接受讨价还价。

Lu 表示，这造成了一个“非常、非常碎片化的计算格局”，大多数公司都无力应对。以前依赖单一超大规模云厂商的团队现在不禁会想，正如他所说，“为什么我突然有了 10 个云和大约 30 个部署？”

### 诞生于地下室

Lu 表示，Runpod 从第一天起就一直在处理这种碎片化问题，这使其处于独特的地位，能够为客户解决这些问题。

它的第一批计算合作伙伴是其他在家中拥有 GPU 的人，因此它的软件必须应对消费级互联网连接（以及随之而来的“非常、非常糟糕的上行速度”）以及合作伙伴碰巧拥有的任何网络设置。

“所以我们最终编写了自己的网络层，对吧？”Lu 说。“我们有自己的覆盖网络。”

今天，他强调，Runpod 甚至将其次世代云（neocloud）合作伙伴视为裸机提供商，不再授予他们访问操作系统的权限。“我们发现我们在安全性方面比所有人都要好，”Lu 说。

### 工作原理

Runpod 混合云现在将同样的层引入了客户自己的硬件。通过一条命令安装的主机智能体（host agent），通过加密的覆盖网络连接到 Runpod 的控制平面，因此无需打开入站端口。

Runpod 验证每台机器，并将其添加到一个只有该特定客户组织才能看到的池中。工作负载在标准容器中运行，SSH 依然有效。客户可以随时卸载该智能体。

Runpod 对硬件管理收取年费，该费用随客户机群规模的扩大而增长。

目前，Runpod 的工程师直接为每位客户进行上手引导，早期客户名单也很短。跨自有和云端算力的共享角色、预算和审计日志功能尚未发布。

Lu 还反驳了那些承诺散布在各个数据中心中的 GPU 可以表现得像一个紧密联网的集群的供应商。“例如，如果你最终需要一个九节点的 InfiniBand 集群，那么你应该去尝试采购一个九节点的 InfiniBand 集群，”他说。

### 不是次世代云

对于一家靠出售 GPU 小时数赚钱的公司来说，把客户自己的机器放在首位是一个有点奇怪的举动。Lu 表示，当算力紧张时，Runpod 有时会建议潜在客户保留现有硬件并在其之上运行 Runpod。

“实际上，我们并不在乎，因为我们只做底层算力的事情，是因为我们觉得开发者需要它，”他说。

Lu 表示，他“非常尊重” [CoreWeave](https://www.coreweave.com/)，但以这种规模运营一个次世代云“并不是我非常感兴趣的事情”。

Lu 说，Runpod 从客户和潜在客户那里经常听到的抱怨是，他们的 GPU“太贵了，但它们却大部分时间都闲置在那里什么也不做”。

事实上，[Cast AI 对](https://cast.ai/reports/kubernetes-optimization-report/) AWS、Azure 和 Google Cloud 上数万个 Kubernetes 集群的分析显示，今年早些时候平均 GPU 利用率仅为 5%，而 H100 的[中位数按需价格](https://getdeploying.com/gpu-price-index)在过去 12 个月中上涨了约三分之一。对于已经拥有大量闲置硬件的公司来说，让它们运转起来可能比签署另一份 GPU 预留合同更容易推销。