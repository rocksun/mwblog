![In this episode of The New Stack Podcast, recorded at KubeCon + CloudNativeCon in Salt Lake City, Dilpreet Bindra, senior director of engineering for VMware Cloud Foundation at Broadcom, discusses how industry-wide collaboration is helping make Kubernetes more enterprise-ready.](https://cdn.thenewstack.io/media/2026/11/770bd484-thumbnail-27-1024x576.png)

**一家主流航空公司希望开发者在云端部署到** [Amazon EKS](https://aws.amazon.com/pm/eks/) 以及在本地部署到 [VMware 的 vSphere Kubernetes Service (VKS)](https://www.vmware.com/products/cloud-infrastructure/vsphere-kubernetes-service) 时，能够拥有完全相同的体验。该公司已经在 [Harness](https://www.harness.io/) 中建立了 CI/CD 流水线。其难点在于让两处的身份验证工作流感觉完全一致。Kubernetes 已经在迁移的两端投入使用，但凭据仍然需要它们自己的“差旅安排”。

VIDEO

[Dilpreet Bindra](https://www.linkedin.com/in/dbindra) 是 [Broadcom 旗下 VMware Cloud Foundation](https://www.vmware.com/products/cloud-infrastructure/vmware-cloud-foundation) 的工程高级总监，他在盐湖城举行的近期 [KubeCon + CloudNativeCon](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/) 大会上接受 *The New Stack* 的 Nick Lucchesi 采访时讲述了这个故事。Broadcom 与该航空公司和 Harness 合作，使工具在两个环境中表现一致。这是一个实际的例子，说明了可移植性在很大程度上取决于应用程序在启动之前所依赖的系统。

## 让工作负载验证实现可复用

软件供应商通常会针对不同的 Kubernetes 发行版分别对其应用程序进行认证。Bindra 表示，Broadcom/VMware 的测试表明，应用程序通常可以在各个发行版之间运行，尽管某些特定的差异仍然会给它们带来麻烦。

“它们各自之间存在一些具体的差异，这使得应用程序的可移植性充满挑战，”Bindra 告诉 *TNS*。

这正是 [CNCF](https://www.cncf.io/) 的 Kubernetes 工作负载一致性工作组试图解决的问题。其目标是为跨环境验证应用程序行为建立一个共同的基础。对于软件供应商来说，共享检查可以减少重复的认证工作。Bindra 表示，对于开发者和平台团队来说，这可以让他们在添加新的部署目标之前，更容易评估应用程序的需求。

Bindra 认为虚拟机也存在类似的机遇。[VMware 的 VM Operator](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere-supervisor/8-0/vsphere-supervisor-services-and-workloads-8-0/deploying-and-managing-virtual-machines-in-vsphere-iaas-control-plane.html) 为开发者提供了一个类似 Kubernetes 的 API，用于调配 vSphere 虚拟机，因此他们可以通过 YAML 描述虚拟机并通过 GitOps 管理其部署。

> “我们刚刚为 Kubernetes 构建了一个原生的 VM API。”

VM API 项目正是从这项工作中发展而来，并进入了 CNCF Sandbox。

“我们刚刚为 Kubernetes 构建了一个原生的 VM API，”Bindra 说道。

一个通用的 API 可以为开发者提供一种熟悉的方式，来跨环境请求和配置虚拟机。Bindra 设想了一个团队在云端对基于虚拟机的负载进行原型设计，然后将其迁移到本地生产环境，反之亦然。该项目的目标是简化该工作流，同时让开发者能够使用底层基础设施特定的功能。

## 引入数据与护栏

随后，对话转向了当工作负载包含需要保留的数据时会发生什么。Bindra 介绍了 [Velero 1.19 发布候选版本](https://velero.io/docs/v1.19/upgrade-to-1.19/)中的工作，该版本支持备份文件内更改的数据块。复制较少的一组更改可以缩短备份时间，并减少对正在运行的应用程序的影响。他还讨论了关于对象存储的 Kubernetes 原生接口的工作，其中请求存储的共享方式可以帮助团队与不同的提供商合作。

智能体引入了另一个可移植性问题：智能体的运行时需要考虑与其任务相适应的计算和网络访问权限。

> “你希望将该智能体的治理重点放在该智能体应该实现的具体事情上。”

Bindra 讨论了虚拟机和微虚拟机作为隔离可能基础的作用，并描述了明确的工作流步骤如何为团队提供在智能体运行时检查其行为的方法。

“你希望将该智能体的治理重点放在该智能体应该实现的具体事情上，”Bindra 告诉 *TNS*。

在 [*The New Stack* 的 YouTube 频道](https://www.youtube.com/@TheNewStack)上观看**完整采访**，了解 Bindra 关于与一家航空公司合作调整其流水线的经历、他认为为什么通用的 VM API 属于 Kubernetes，以及 VMware 在虚拟机备份方面的经验如何为 Velero 的工作提供参考。Lucchesi 还询问了一年后的智能体工作流可能会是什么样子，当时可移植的工作负载可能需要随身携带一组定义明确的检查。

文章 [打破混合云鸿沟：Broadcom 和 Kubernetes 如何应对工作负载可移植性](https://thenewstack.io/kubernetes-workload-portability-vmware/) 最初发布于 [The New Stack](https://thenewstack.io)。