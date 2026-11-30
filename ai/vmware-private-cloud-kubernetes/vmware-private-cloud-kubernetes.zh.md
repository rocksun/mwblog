![In this episode of The New Stack Podcast, recorded at KubeCon + CloudNativeCon North America 2026 in Salt Lake City, Mark, senior director of product marketing for VMware Cloud Foundation (VCF) at Broadcom, discusses the benefits of running virtual machines, containers and AI workloads on a unified private cloud platform.](https://cdn.thenewstack.io/media/2026/11/53dcd10c-thumbnail-21-1024x576.png)

**需要两个容器**来测试更改或修改的开发者，与在多个 Kubernetes 集群上运行应用程序的平台工程师，面临的是不同的问题。

双方都需要基础设施，最好是在索取基础设施的工单“过生日”之前就能到位。[Broadcom](https://www.broadcom.com/) 对 [VMware Cloud Foundation](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-5-2-and-earlier/5-2/getting-started-with-vcf-5-2/natively-integrated-stack.html) 的宣传点在于，同一个私有云可以同时服务于这两类团队，以及那些仍然需要虚拟机的人。

视频

在盐湖城 [KubeCon + CloudNativeCon 2026](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/) 上近期录制的一段采访中，*The New Stack* 的 Nick Lucchesi 询问了 Broadcom VMware Cloud Foundation 产品营销高级总监 [Mark Chuang](https://www.linkedin.com/in/chuangmark/)，当开发者和运维人员将虚拟机、容器和 AI 工作负载混合到一个平台上时，他们会注意到什么。

> “在自助服务方面，他们获得了类似于公有云的体验。”

Chuang 告诉 TNS：“在自助服务方面，他们获得了类似于公有云的体验，”并从申请资源的体验开始谈起。“平台团队仍然负责制定管辖这些资源的策略。”

当一个 AI 应用程序依赖于在容器和虚拟机中运行的服务时，这一点确实很重要。Chuang 表示，运维人员可以应用通用的安全策略、管理这些工作负载的生命周期，并决定它们在哪里运行。开发者可以使用自助服务来获取所需的基础设施，并继续使用他们现有的 CI/CD 工具。

## 你到底需要多少编排？

Chuang 将直接部署容器描述为轻量级边缘应用程序或快速开发者检查的一个选项。当应用程序需要跨集群的自动化编排时，Kubernetes 就派上用场了。对于一个测试微小更改的团队来说，直接启动几个容器可以省去一些设置工作。对于平台团队而言，这两种方法都契合于同一个运营环境。

Lucchesi 还询问了 Broadcom 称某个合作伙伴应用程序已通过 [vSphere Kubernetes Service (VKS)](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/managing-vsphere-kubernetes-service/installing-and-upgrading-the-tkg-service/using-the-tkg-serivce.html) 验证是什么意思。Chuang 解释说，Broadcom 提供测试环境和自动化工具，而软件供应商则定义适合其应用程序的测试。

> “我们只是在试图减轻客户肩上的一些负担。”

这些检查可以涵盖初始部署、故障恢复、安全性，甚至是干净的卸载。Broadcom 会审查结果，合作伙伴则利用这些结果来产出参考架构和技术指南。

Chuang 说：“我们只是在试图减轻客户肩上的一些负担。”

如果更新无论如何都弄坏了合作伙伴的应用程序怎么办？Chuang 表示，客户可以联系 Broadcom 或软件供应商。如果他们致电 Broadcom，其支持团队会首先尝试确定问题是来自平台还是应用程序更新。对于一个清楚知道某事何时停止工作并有几种合理解释的开发者来说，这是一个务实的细节。

Broadcom 还将常用的工具（如 Prometheus、Argo CD 和 Harbor）打包为 VKS 插件。Chuang 表示，该公司在决定包含哪些内容时会参考使用情况和客户反馈。通过 VKS 处理安装和更新，减轻了团队的负担，否则这些团队将不得不自己维护这些集成。

这次对话触及了 Chuang 注意到客户发生的一个变化。如果一套精选的工具能让他们更快地进入工作环境，一些客户越来越愿意接受它。

> “是存储问题吗？是网络问题吗？还是 CPU 争用问题？”

TNS 还询问了 Chuang，一年后私有云可能会从运维人员手中接管什么工作。Chuang 的回答从一个关于应用程序运行缓慢的常见抱怨开始。

Chuang 反问：“是存储问题吗？是网络问题吗？还是 CPU 争用问题？”展望一年后，Chuang 期望 AI 能够在这些层之间完成更多的诊断工作。

在 [*The New Stack* 的 YouTube 频道](https://www.youtube.com/@TheNewStack)上**观看完整采访**，了解他对这种愿景的看法、合作伙伴验证究竟能为开发者带来什么，以及为什么测试容器的最快路径有时从较小的部署开始。

原文发表于 [The New Stack](https://thenewstack.io)：[一年后，VMware 希望由 AI 来对你的私有云进行故障排除](https://thenewstack.io/vmware-private-cloud-kubernetes/)