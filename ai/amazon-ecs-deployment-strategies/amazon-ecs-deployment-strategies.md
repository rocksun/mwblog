<!--
title: 各大部署构建块如何映射到 Amazon ECS
cover: https://cdn.thenewstack.io/media/2026/11/87fffaf2-point-normal-5vjupgpqxj4-unsplash-1024x576.jpg
summary: 本文介绍了 Amazon ECS 如何内置蓝绿部署、金丝雀部署及线性部署等高级策略，摆脱了传统容器编排中复杂的自建工具链，通过原生 API、流量切分、云监控报警和生命周期钩子实现安全高效的容器更新。
-->

本文介绍了 Amazon ECS 如何内置蓝绿部署、金丝雀部署及线性部署等高级策略，摆脱了传统容器编排中复杂的自建工具链，通过原生 API、流量切分、云监控报警和生命周期钩子实现安全高效的容器更新。

> 译自：[How the building blocks map to ECS](https://thenewstack.io/amazon-ecs-deployment-strategies/)
> 
> 作者：Simon Gao

**在大规模下安全地部署容器**可能意味着组装你自己的系统：流量切分逻辑、警报评估、回滚自动化、审批门禁。这种基础设施的存在纯粹是为了保护部署本身。AWS 已将所有这些功能直接内置到 [Amazon Elastic Container Service](https://thenewstack.io/amazon-ecs-express-mode/) (ECS) 中，因此你无需亲自动手。

> “在大规模下安全地部署容器可能意味着组装你自己的系统：流量切分逻辑、警报评估、回滚自动化、审批门禁。这种基础设施的存在纯粹是为了保护部署本身。”

你可以通过单个 API 端点访问所有这些工具。当你将 Amazon ECS 与 Amazon ECS 部署控制器一起用作[容器编排平台](https://thenewstack.io/kubernetes-teams-ai-automation/)时，AWS 构建的这些工具开箱即用。因此，你无需构建自己的抽象层或学习新的框架来获得所需的部署行为。相反，你可以通过服务部署配置来挑选所需的功，并根据需求的变化进行更新。

## 各大部署构建块如何映射到 ECS

如果你曾在 Kubernetes 上使用 [Argo Rollouts 或 Flagger](https://thenewstack.io/how-to-scale-gitops-without-hitting-the-argo-ceiling/) 运行渐进式交付，你就会熟悉这种技术栈的形态：一个你需要安装并保持更新的控制器，连接到指标后端分析，以及用于加权金丝雀的流量提供商。Argo Rollouts 通过副本计数近似金丝雀权重，并使用入口控制器、服务网格或网关 API 来实现精确的百分比。Flagger 使用服务网格或入口控制器来实现加权金丝雀，并使用普通的 Kubernetes Services 实现蓝绿部署。两者都是成熟的开源项目，当你想要拥有并调优每一层时，它们是非常合适的选择。ECS 采取了不同的方法，将相同的功能内置到服务中。以下是不同部署控制器的对比：

|  |  |  |
| --- | --- | --- |
| **你需要什么** | **使用 Argo Rollouts 或 Flagger (Kubernetes)** | **内置于 ECS** |
| 部署策略 | 滚动更新随 Kubernetes Deployments 提供；蓝绿部署和金丝雀部署来自你安装并保持更新的控制器 | 滚动、蓝绿、线性和金丝雀部署，在服务的部署配置中进行设置 |
| 流量切换 | Argo Rollouts：默认按副本计数加权，或使用入口控制器、服务网格或网关 API 实现精确百分比。Flagger：使用服务网格或入口控制器进行加权金丝雀 | ECS 通过你的 ALB、NLB、ECS Service Connect 或 VPC Lattice 切换流量，或通过生命周期钩子调用你自己的逻辑 |
| 健康状况和指标分析 | 针对你的指标提供商（Prometheus、Datadog、CloudWatch 等）的分析模板或内置检查 | 部署断路器加上 CloudWatch 警报监控 |
| 自动回滚 | 当分析失败时，控制器中止并将流量切回稳定版本 | ECS 在断路器触发或警报触发时回滚，你也可以通过 StopServiceDeployment API 手动中止 |
| 自定义检查和审批门禁 | Webhooks、自定义分析步骤或手动提升 | 使用 Lambda 或暂停目标的生命周期钩子，通过 ContinueServiceDeployment API 恢复 |

## 滚动部署何时不再够用？

滚动部署是 ECS 的起步方式，对于大多数客户而言，它仍然是正确的默认设置。在滚动部署中，ECS 每次替换一批运行旧版本的任务为运行新版本的任务。新任务一旦通过健康检查就会开始接收生产流量，随着新任务接管，ECS 会停止旧任务。两个设置（`minimumHealthyPercent` 和 `maximumPercent`）控制可以同时替换多少任务以及部署可以使用多少额外容量。滚动部署同时支持部署断路器和基于 CloudWatch 警报的自动回滚，我们将在下面介绍。

那么，差距在哪里？假设你有一个运行在 ECS 上、位于 ALB 背后的 API 服务。你发布了一次重大重构。出现了一个 Bug，但由于指标发出和警报处理延迟，发现它需要时间。当你的警报触发时，你的很大一部分任务（可能全部任务）已经运行了新版本并正在为生产流量提供服务。ECS 会为你回滚，但在滚动部署中，回滚意味着对上一个任务定义进行另一次重新部署：ECS 必须启动新任务、通过健康检查并替换有问题的任务。你的应用程序可用性将在一段时间内暴露风险。

> “滚动部署的回滚速度存在极限，这会增加新版本应用程序带来的客户影响（以每单位时间的失败请求数衡量）。”

因此，滚动部署的回滚速度存在极限，这会增加新版本应用程序带来的客户影响（以每单位时间的失败请求数衡量）从新的、有问题的应用程序版本中产生。蓝绿部署可以缩短影响持续时间。借助 [ECS 内置的蓝绿部署策略](https://aws.amazon.com/about-aws/whats-new/2025/07/amazon-ecs-built-in-blue-green-deployments/)，旧版本与新版本并肩运行一个可配置的烘焙期（最长 24 小时）。所有生产流量都路由到新版本，但旧版本的任务保持注册状态，随时准备通过拨动开关接管流量。如果出现问题，回滚只是一个简单的流量切换，而不是完全重新部署。

![Diagram showing ECS routing all production traffic to the green service revision while the blue revision stays running.](https://cdn.thenewstack.io/media/2026/11/9d8a2e2a-image1-1024x613.png)

*图 1：在烘焙期间，ECS 将所有生产流量路由到绿色服务版本，同时蓝色版本保持运行，因此回滚只是一个流量切换。*

权衡之处在于，你在部署窗口期间将计算容量翻倍。对于一个有问题的发布即使提供几分钟的 100% 流量代价高昂的服务来说，这种权衡是值得的。

## ECS 如何知道出问题了？

Amazon ECS 怎么知道何时将流量切回？有几种方法可以执行服务部署回滚，它们都可以通过 ECS 服务的部署配置进行配置：

* 在部署过程中通过断路器监控任务启动和健康状态
* Amazon CloudWatch 警报监控和自动回滚
* 通过 StopServiceDeployment API 控制回滚正在进行的服务部署
* 服务部署生命周期钩子（Lambda 或暂停目标类型）

对于 API 服务器故障，你可以设置 [Amazon CloudWatch 警报](https://thenewstack.io/cloudwatch-accelerated-compute-insights/)来监控服务器响应代码，并在检测到大量 4xx 或 5xx 代码时触发回滚。但是，如果你的应用程序监控架构在 Amazon CloudWatch 之外，并存储在 Datadog、Splunk 或 Grafana 等其他服务中呢？通过服务部署生命周期钩子，你可以通过在 Lambda 函数中实现该逻辑并配置 Lambda 目标类型，来实现轮询这些数据源以获取警报数据的自定义自动化。主要的考量是为 `POST_PRODUCTION_TRAFFIC_SHIFT` 阶段配置生命周期钩子。

![Diagram showing the lifecycle stages for blue/green, linear, and canary service deployments, with lifecycle hook integration points.](https://cdn.thenewstack.io/media/2026/11/e2cd8baf-image2-1024x672.png)

*图 2：蓝绿、线性和金丝雀服务部署的生命周期阶段，带有生命周期钩子集成点。*

如果你无法使用 Lambda 函数，则可以改用带有暂停钩子目标类型的 Amazon EventBridge 触发器。当服务部署到达为生命周期钩子配置的生命周期阶段时，Amazon ECS 将发送一个 Amazon EventBridge 事件。该触发器应启动你自己的进程，运行相同的轮询循环来监控警报或指标。一旦监控条件成功，调用 `ContinueServiceDeployment` API 以允许服务部署继续进行。

除了警报和生命周期钩子之外，服务部署断路器监控器还可以阻止有问题的部署继续进行。该部署监控器在服务部署期间查找失败或不健康的任务，并将总和与阈值进行比较。借助[可配置的断路器设置](https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-ecs-circuit-breaker-settings/)，你可以自定义计数器算法以忽略间歇性的任务启动或健康失败。你还可以根据应用程序的需求自定义失败阈值。

## 高级部署策略

上面的示例只是使用内置 ECS 功能自定义服务部署的一种方法。如果一步式流量切换不适合你的应用程序，[线性部署和金丝雀部署](https://aws.amazon.com/about-aws/whats-new/2025/10/amazon-ecs-built-in-linear-canary-deployments/)也是替代方案。

线性部署和金丝雀部署类似于蓝绿部署，因为它们使用定义明确的流量切换步骤来隔离不同版本之间的应用程序流量。线性部署根据你的配置以相等的增量移动流量。金丝雀部署则有些不同，应用程序流量采用两步迁移，而不是 $n$ 次增量切换。

## 还不够高级？还有更多！

我们今天讨论的所有部署工具都适用于 ECS 支持的所有部署策略。同样，所有部署策略都与 ECS Service Connect 和 VPC Lattice 网络集成兼容。唯一的注意事项是，对于滚动部署，生命周期钩子只能应用于两个阶段，因为该生命周期的本质比蓝绿、线性和金丝雀部署更简单。

> “所有部署策略在没有负载均衡器、ECS Service Connect 或 VPC Lattice 集成的情况下也能工作！没错，甚至连蓝绿、线性、金丝雀部署都可以。”

所有部署策略在没有负载均衡器、ECS Service Connect 或 VPC Lattice 集成的情况下也能工作！没错，甚至连蓝绿、线性、金丝雀部署都可以。我们在开发这些服务部署生命周期钩子时考虑了自定义性，因此我们创建了特定的集成点来切换你的应用程序流量。你可以通过编写自己的逻辑来控制行为，Amazon ECS 会在生产流量切换阶段调用生命周期钩子。请注意，此阶段采用 Lambda 目标，因为无法在那里配置暂停钩子。

## 你应该选择哪种策略？

以下是上述内容的简短版本：

| **你的情况** | **选用** | **你得到什么** | **代价是什么** |
| --- | --- | --- | --- |
| 大多数日常变更，或成本敏感的服务 | 带有断路器和警报的**滚动部署** | 针对失败任务或警报的自动回滚，你可以调整 `minimumHealthyPercent` 和 `maximumPercent`，这样你就不用为服务的第二份副本付费 | 回滚是一次重新部署，因此有问题的版本会一直为流量服务，直到它被替换 |
| 错误发布的代价昂贵，且你需要即时回滚方法 | **蓝绿部署** | 旧版本在烘焙期间保持热备；回滚就是一次流量切换 | 部署窗口期间计算容量翻倍 |
| 你希望在完全暴露之前从一小部分流量中获得生产信号 | **金丝雀部署** | 一小部分流量首先命中新版本，然后在第二步移动其余流量 | 与蓝绿部署相同的容量权衡，且 rollout 较慢 |
| 你希望流量稳步增长并捕获与负载相关的问题 | **线性部署** | 流量以相等的增量移动，在每个步骤都有机会回滚 | 相同的容量权衡，且 rollout 时间最长 |
| 你的监控位于 CloudWatch 之外（Datadog、Splunk、Grafana） | **蓝绿、线性或金丝雀部署**，加上在生产后流量切换阶段的**生命周期钩子**（滚动部署也支持钩子，但阶段较少） | 你自己的检查通过 Lambda 或暂停目标来把关部署 | 你编写并拥有的代码 |
| 你不使用负载均衡器、Service Connect 或 VPC Lattice | **蓝绿、线性或金丝雀部署**，加上在生产流量切换阶段的 **Lambda 生命周期钩子** | ECS 调用你的逻辑来切换你自己的流量 | 你编写并拥有的代码 |

## 选择一个策略

无论你选择哪种部署策略，防护栏（警报、断路器、生命周期钩子和回滚）都是服务自带的。配置一次，将你的工程时间花在产品上，而不是流水线上。

选择一个服务，开启带有 CloudWatch 警报的蓝绿部署，亲自体验一下。一旦你需要自定义检查，[Amazon ECS 生命周期钩子指南](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-lifecycle-hooks.html)将是一个很好的下一步。