![In this episode of The New Stack Podcast, recorded at KubeCon + CloudNativeCon 2026 in Salt Lake City, Sean O'Dell of Dynatrace joins Frederic Lardinois to discuss the future of full-stack observability and AI-driven development.](https://cdn.thenewstack.io/media/2026/11/48f2a966-thumbnail-26-1024x576.png)

**一个新的AI模型向一小群用户上线了。** 其中一些用户开始看到错误。每个人构建的版本都是相同的，因此检查部署历史记录只能做到这一步。哪些用户获得了新模型？当错误开始出现时，应用程序中还发生了什么？你能在事件频道充满各种猜测之前关闭该功能吗？

这就是 [Dynatrace](https://www.dynatrace.com/) 负责开发者体验的 [Sean O’Dell](https://www.linkedin.com/in/theseanodell/) 想要让事情变得更简单的调查。在盐湖城举行的 [KubeCon + CloudNativeCon](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/) 上，O’Dell 与 *The New Stack* 的 Frederic Lardinois 进行了一场对话，他解释了 Dynatrace 如何将来自应用程序代码、基础架构和AI工作负载的数据汇聚在一起，以便开发者能够查看发生了什么并决定如何应对。

视频

## 让发布拥有自己的信号

O’Dell 表示，这个项目可以从一个功能标志（feature flag）开始。团队可以发布一个构建版本，然后使用标志将某个功能或模型向一小部分用户开放。如果团队能够将该标志与其遥测数据结合起来看，他们就可以检查错误是否集中在获得了该功能的用户群中。

O’Dell 描述了一位开发者可能会得出的结论。“这类似于，‘嘿，我发现了一些问题，但它不是一个构建版本；它实际上是一个功能，’”他说。

这就是 Dynatrace 对 [OpenFeature](https://www.dynatrace.com/news/tag/openfeature/) 感兴趣的地方。O’Dell 认为功能标志和可观测性在渐进式发布期间协同工作，此时团队需要知道谁获得了更改以及应用程序此后的表现如何。如果发布开始引发问题，该标志可以让团队在调查时禁用该功能。拉取请求（pull request）可以稍后再处理。

## 从 OpenTelemetry 开始，然后追踪请求

Lardinois 询问 AI 智能体是否需要他们自己的新可观测性项目。O’Dell 的回答从开发者可能已经部署的埋点开始。[OpenTelemetry](https://opentelemetry.io/) 为我提供了一个可以构建的起点，”他说。

> “UI 中的一个奇怪答案可能会使团队直接寻找模型，即使其需要的证据在技术栈的其他地方。”

O’Dell 指出了 OpenTelemetry 针对生成式 AI 的约定以及建立在 OpenTelemetry 之上以提供 AI 埋点的 [OpenInference](https://www.openinference.ai/)。对于开发者而言，实际问题是如何在请求跨越应用程序、数据库和模型调用时进行追踪。UI 中的一个奇怪答案可能会使团队直接寻找模型，即使其需要的证据在技术栈的其他地方。

Dynatrace 宣传其 Grail 数据湖屋和 Smartscape 是帮助团队共同理解这些证据的工具。调查回归问题的开发者可以查看所涉及服务之间的关系，并思考代码或基础架构中发生了什么变化。协助站点可靠性工程师的智能体也可以借鉴这些上下文。

> “我们希望智能体在正确的时间做出正确的决定”

O’Dell 描述了遥测在这些决策中可以发挥的作用。“我们希望智能体在正确的时间做出正确的决定，”他说。

这次采访深入探讨了是什么让这一切变得困难。试图了解用户看到了什么的前端工程师可能需要真实用户监控，而追踪慢请求的平台工程师则需要查看后端。智能体需要适合其所分配任务的上下文。这使得决定公开哪些证据成为工程工作的一部分，与最初收集证据的工作并驾齐驱。

在 [*The New Stack* 的 YouTube 频道](https://www.youtube.com/@TheNewStack)上**观看完整采访**，听 O’Dell 和 Lardinois 讨论开源标准的边界在哪里、可观测性平台如何增加价值、为什么 Token 经济学正在成为一个工程问题，以及当智能体承担更多运维工作时哪些护栏至关重要。

文章发布于 [The New Stack](https://thenewstack.io)：[Dynatrace 刚刚在 KubeCon 上公布了其 AI 可观测性策略。以下是它对开发者至关重要的原因。](https://thenewstack.io/ai-feature-flags-observability/)