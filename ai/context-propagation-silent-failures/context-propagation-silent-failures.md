<!--
title: 你的Traces看起来很完美，但上下文传递其实已经坏了
cover: https://cdn.thenewstack.io/media/2026/12/d9083f3d-abdillah-studio-1-lm2ipkt9i-unsplash-1024x640.jpg
summary: 本文探讨了分布式系统中跨服务边界时，上下文（Trace ID和Baggage）容易静默丢失的问题。作者开发了一个开源测试工具来测量不同语言、Tracer和协议下的上下文传递可靠性，揭示了看似正常的Tracing UI背后可能隐藏的上下文断层，并建议在CI中加入单跳传播检查。
-->

本文探讨了分布式系统中跨服务边界时，上下文（Trace ID和Baggage）容易静默丢失的问题。作者开发了一个开源测试工具来测量不同语言、Tracer和协议下的上下文传递可靠性，揭示了看似正常的Tracing UI背后可能隐藏的上下文断层，并建议在CI中加入单跳传播检查。

> 译自：[The question kept coming back with no stable answer](https://thenewstack.io/context-propagation-silent-failures/)
> 
> 作者：Arjun Iyer

**每一个跨越服务边界的请求**都必须携带其上下文：将各个跨度（Spans）串联起来的 trace ID，以及下游服务读取的 baggage。我们构建了一个开源测试工具，用于测量在不同的 tracers、语言和协议之间，这种传递的可靠性究竟如何。

两类工具需要这种上下文。第一类是可观测性。基于 OpenTelemetry 的追踪和应用性能监控（APM）产品（如 Datadog、New Relic 和 Elastic APM）只有在每个服务都传递 trace ID 的前提下，才能将各个 span 合并为一个完整的 trace。第二类是任何根据 W3C baggage 标头做出决策的工具，例如路由特定租户的流量、选择功能开关（feature-flag）组别，或者向特定服务版本发送测试请求。这两类工具都不会自己进行传递。这需要由每个服务运行的语言、tracer 和客户端库来完成。

当某个值丢失时，不会产生任何错误。请求成功了，仪表盘依然是一片绿色的正常状态，而几个跳数之外的服务则使用默认值做出了决策。

> “当某个值丢失时，没有任何错误。请求成功了，仪表盘保持绿色，而几个跳数之外的服务则使用默认值做出了决策。”

我们对第二类工具更感兴趣。我们构建了一个用于在[共享 Kubernetes 集群](https://thenewstack.io/virtual-clusters-kubernetes-cost-isolation/)上测试变更的工具，它通过 baggage 中携带的键来路由测试请求。在每一个跳数（hop）中，带有该键的请求会进入正在测试的版本，而所有其他请求则进入共享的稳定版本。如果路径上的某个服务丢弃了这个键，它之后的所有跳数都会走向稳定版本，测试最终针对的其实并非那个变更的代码。

我们的客户一直在问一个具体的问题：在某种特定的语言、特定的 tracer 下，上下文能否在一个协议到另一个协议的跳数中存活？我们找不到一个中立的答案，因此我们构建了一个[开源测试工具](https://github.com/signadot/context-propagation-matrix)，在网络层（on the wire）对其进行测量，并将结果发布在 [contextpropagation.io](https://contextpropagation.io/?utm_source=tns&utm_medium=sponsorship&utm_campaign=q4_26_sponsored_content) 上。

## 这个总是出现却没有稳定答案的问题

这一切始于 baggage。Datadog 的用户经常发现 W3C baggage 标头无法穿透他们的服务，而较旧的 ot-baggage-* 标头则可以。

某个技术栈是否能携带该键取决于四件事：语言、tracer 及其挂载方式、每个协议的客户端库，以及跳数两侧的协议。厂商的兼容性页面列出了支持的库，这告诉你 span 会被创建。但它们很少说明哪些标头被写入了 [Kafka 记录](https://thenewstack.io/the-new-look-and-feel-of-apache-kafka-4-0/)，或者接收时提取的上下文是否会成为处理该消息的代码的当前上下文。

> “Tracers 每隔几周就会发布新版本，所以在 3 月份正确的回答到 6 月份可能就错了。”

很长一段时间里，我们都是通过阅读埋点源码和运行一次性实验来逐个案例进行解答的。Tracers 每隔几周就会发布新版本，所以在 3 月份正确的回答到 6 月份可能就错了。

## 标准止步于 HTTP

定义了 traceparent 和 tracestate 的 W3C Trace Context 于 2020 年成为 W3C 推荐标准。W3C Baggage 目前仍是候选推荐标准。两者都是作为 HTTP 标头规范编写的。

gRPC 元数据可以干净利落地映射到 HTTP 标头上，因此大多数传播器（propagators）对这两者的处理方式相同。Kafka 记录标头和高级消息队列协议（AMQP）消息属性则没有 W3C 规范。[OpenTelemetry 的消息语义约定](https://thenewstack.io/opentelemetry-roadmap-sampling-rates-and-collector-improvements-ahead/)建议复用相同的标头名称，但将具体行为留给各自的实现。

消息传递设置了两个陷阱，两端各一个。在生产端（produce side），某些埋点从自身的发送 span 而不是当前的上下文注入标头，因此 trace 标头出来时是对的，但 baggage 永远不会到达消息中。在消费端（consume side），轮询循环（poll loop）没有一个显而易见的时刻来使消息的上下文成为当前上下文。一些埋点将生产者的上下文作为链接（link）附加到消费者 span 上，但从不将其设为处理程序的当前上下文，因此处理程序的下一次出站调用将不携带任何 baggage。

![Workflow diagram illustrating the process inside one Kafka consumer.](https://cdn.thenewstack.io/media/2026/12/b4019096-image-1024x512.png)

由于没有标准来解决这个问题，答案可能会随着任何版本的发布而改变，Datadog 的 Java tracer 就是这种情况。当用户在 5 月份报告它在 Kafka 丢弃了 baggage 时，[一位 Datadog 维护者解释说，W3C baggage 的支持最初仅限于 HTTP](https://github.com/DataDog/dd-trace-java/issues/11286)，其他传输方式正在考虑中。1.69.1 版本在测试的所有 16 个协议对上都延续了 trace，但 W3C baggage 仅从 HTTP 传递到 HTTP。

发布的结果为用户和维护者提供了可以据此工作的具体依据。12 月 3 日，构建了该测试工具的 Signadot 工程师 Joe Horsnell 在该 issue 中发布了我们的测试结果，显示 Datadog 针对几种其他语言的 tracers 确实通过 gRPC 和 Kafka 传递了 baggage。对两者的支持以及 RabbitMQ 的支持，已于 12 月 14 日在 [1.70.0 版本](https://github.com/DataDog/dd-trace-java/releases/tag/v1.70.0)中发布，我们当天重新运行的测试显示所有 16 个配对上都有 baggage。仅仅一周前写出的答案就已经过时了。

## 追踪 UI 无法向你展示的故障

显而易见的故障是缺少 traceparent。Trace 从中断开，然后有人注意到了。

常见的故障则更加安静。在我们 [12 月 14 日的运行结果](https://contextpropagation.io/results/runs/run-2026-12-14.2/?utm_source=tns&utm_medium=sponsorship&utm_campaign=q4_26_sponsored_content)中，有 97 个结果显示 trace 仍在继续，而 baggage 却丢失了。New Relic 的 Python 代理（agent）是最典型的例子。版本 14.4.0 在所有 16 个配对中都延续了 traceparent 并转发了 tracestate，但 W3C baggage 标头在任何一个配对中都没有到达。New Relic 的追踪模型不包含 baggage，因此该 agent 的工作符合其设计。检查仪表盘的团队看到的是完整的 traces。

> “最具误导性的结果是，traceparent 携带了一个发送者从未发出的 trace ID。我们在 61 个结果中看到了这一点，其中 55 个发生在从 Kafka 或 RabbitMQ 消费者开始的跳数上。”

最具误导性的结果是，traceparent 携带了一个发送者从未发出的 trace ID。接收端的埋点启动了一个全新的 trace，然后忠实地传播了它，因此每个下游标头都是格式良好的，而传入的 baggage 则消失了。我们在 61 个结果中观察到了这一点，其中 55 个发生在从 [Kafka 或 RabbitMQ 消费者](https://thenewstack.io/testing-microservices-message-isolation-for-kafka-sqs-more/)开始的跳数上。

![Diagram comparing passed, dropped baggage, and new trace headers across services.](https://cdn.thenewstack.io/media/2026/12/7671f357-image-1024x597.png)

用路由术语来说，一个测试请求带着它的键进入，通过 gRPC 调用跨入运行 New Relic agent 的 Python 服务，然后落入此后每个服务的稳定版本中。Trace 是完整的，而测试对这个变更没有做任何验证。

![Flowchart showing dropped baggage routing test requests to stable code silently.](https://cdn.thenewstack.io/media/2026/12/7b0f7ae5-image-1024x529.png)

## 异步跳数与语言选择决定了答案

在不需要修改代码或只需初始化器的 24 种默认设置中，traceparent 在 90% 的 HTTP 和 gRPC 边界以及 52% 涉及消息中间件（broker）的边界中存活了下来。对于 baggage，这两者的比例则是 59% 对 37%。

结果在单个工具内部也各不相同。OpenTelemetry 的默认设置在 Java 和 Node.js 的全部 16 个协议对上都携带了 baggage，在 Python 中是 12 个，在 .NET 和 Ruby 中是 8 个，在 PHP 能运行的 12 个中占 2 个。Python 的 Kafka 消费者埋点丢失了所有东西，而其 RabbitMQ 埋点则通过了所有东西，这指向的是库的设计而非语言本身。在我们测试的七种语言中，有六种语言的 New Relic agent 在任何边界上都不携带 baggage。24 种默认设置中只有 6 种在所有 16 个配对上都携带了 baggage。

## 为什么我们选择测量而不是提问

答案必须从网络层得出，并且任何人都可以重新运行并对其提出异议。

该测试工具每种语言运行一个简单的应用程序。它通过 HTTP、gRPC、Kafka 或 RBMQ 接收消息，并通过有效负载（payload）指定的任何协议转发新消息，而自身不读取或写入标头。Tracer 是按照其厂商记录的方式挂载的，因此任何到达远端的东西都是由埋点携带的。

每种语言也在没有任何挂载的情况下运行。八个对照组中有七个是空的。在没有 tracer 的情况下，.NET 能够自行通过 HTTP 和 gRPC 携代码上下文和 baggage，如果没有对照组，我们就会将这归功于 tracer 了。真实的中间件将消费者代码保留在测试中，并且每个 tracer 和客户端库都精确锁定到一个与每个结果一同记录的具体版本。

重新运行也能发现回归问题。11 月份，RabbitMQ.Client 7.3.0 修改了一个 Datadog .NET tracer 会挂载的私有方法，通过它发布的消不再携带 trace context。该测试工具在客户端发布后的第二天就捕获到了这一点。我们针对这个失败的组合[提交了一个 issue](https://github.com/DataDog/dd-trace-dotnet/issues/9818)，Datadog 在[版本 3.60.0](https://github.com/DataDog/dd-trace-dotnet/releases/tag/v3.60.0) 中增加了对新客户端的支持，该版本在所有 16 个配对中都传递了上下文。Signadot 在 Apache 2.0 许可证下维护这个测试工具，因此埋点维护者拥有一个可以运行的复现环境。

## 结果改变了我们怎样的指导方针

我们现在告诉团队在边缘（edge）同时在 baggage 和 tracestate 中注入路由键，因为当一个 tracer 丢弃其中一个时，它往往会携带另一个。我们告诉他们不要将完整的 trace 视为键已到达的证明。并且我们告诉他们在持续集成（CI）中为路由依赖的每个路径添加单跳传播检查，以便破坏它的 tracer 或客户端升级导致构建失败。

## 检查网络层，而不是 Trace

上下文传播失败时不会报错，最常发生在异步跳数中。追踪 UI 只能看到存活下来的上下文。[contextpropagation.io](https://contextpropagation.io/?utm_source=tns&utm_medium=sponsorship&utm_campaign=q4_26_sponsored_content) 上的结果以及 [GitHub 上的测试工具](https://github.com/signadot/context-propagation-matrix)展示了每个技术栈在网络层上实际携带了什么。如果你的技术栈缺失了，或者结果与你在生产环境中看到的 không 一致，请提交 issue 或 pull request。我们希望社区帮助保持这一资源的最新状态。[我们的发布博文](https://www.signadot.com/blog/measuring-context-propagation/?utm_source=tns&utm_medium=sponsorship&utm_campaign=q4_26_sponsored_content)详细介绍了该网站与测试工具是如何协同工作的。