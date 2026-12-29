![In this episode of The New Stack podcast, Paul Zerdilas Herrera of Nutanix discusses the complexities of Kubernetes management, the importance of staying close to upstream Kubernetes and the benefits of running containers and virtual machines (VMs) on shared infrastructure.](https://cdn.thenewstack.io/media/2026/12/396f9085-paul-zerdilas-herrera_-cloud-native-ai-architect-1024x576.png)

你已经安装了 Kubernetes。接下来就是处理其他所有事情了。在 The New Stack 的播客中，我们与 Nutanix 的 Paul Zerdilas Herrera 进行了深入交流，探讨了为什么团队在维护 Kubernetes 集群时会举步维艰、“纯粹上游”的重要性，以及为什么你的容器和虚拟机应该共享基础设施。

## Kubernetes 插件陷阱

让 Kubernetes 运行起来很简单。然而，随着时间的推移，团队会开始在 Kubernetes 集群“之上添加各种东西”，比如用于“监控、备份、证书、GitOps、安全策略”的工具，Zerdilas Herrera 说道。

VIDEO

添加几个插件会有什么问题？团队很快就会在 Kubernetes 之上堆叠几十个开源工具，从而导致更新的噩梦。Kubernetes 本身每年更新三次，这使得插件更新变成了一场周而复始的 saga。

随着时间的推移，原本健康的 Kubernetes 安装开始退化。为什么团队会陷入如此明显的陷阱？Zerdilas Herrera 认为，因为找到要附加到 Kubernetes 上的新工具实在是太轻而易举了。

因此，开源世界的丰富性实际上促使企业发现，他们现在需要测试、验证、确保兼容性，并维护在其 Kubernetes 集群之上一堆可能无法很好协同工作的异构软件产品。

## 你应该独自单干吗？

这是否意味着任何人都不应该独自使用 Kubernetes，而是应该转向供应商来处理复杂性？

Zerdilas Herrera 在承认他所在的公司的确提供 Kubernetes 服务（Nutanix Kubernetes Platform）后，表示答案并不一定如此。

他说：“如果你正在构建的平台就是产品，并且你拥有一支经验丰富的专业团队，”那么你可能想要自己搭建 Kubernetes 实例。而其他人或许通过寻求一些帮助会过得更好。

如果你属于后一种阵营，应该如何选择供应商？要注意你所签约的提供商是否遵循“纯粹上游”。当然，紧贴原版有助于避免供应商锁定，这在当今高速发展的技术业务中尤为重要。

## 虚拟机与 Kubernetes 结合

最后，谈谈虚拟机。智能体的崛起提振了传统的 CPU，它对虚拟机也起到了同样的作用。Zerdilas Herrera 认为，企业应该在相同的底层基础设施上运行虚拟机和 Kubernetes。为什么？这样同一个团队就可以同时管理两者的硬件——既然团队已经在虚拟机之上运行 Kubernetes 了，为什么还要把它们分开呢？

无论你处于 Kubernetes 旅程的哪个阶段，Zerdilas Herrera 都有适合你的观点。点击播放，让我们开始享受乐趣吧！

这篇文章最初发布于 [The New Stack](https://thenewstack.io)，标题为 [Deploying durable Kubernetes in the AI era](https://thenewstack.io/kubernetes-cluster-maintenance-nutanix/)。