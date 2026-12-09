<!--
title: 谷歌、微软和英伟达已在使用Velox加速数据处理，现在Meta将其交给了Linux基金会
cover: https://cdn.thenewstack.io/media/2026/12/b822f422-tri-wiranto-dlfzo0l9r74-unsplash-scaled.jpg
summary: Meta将其开源数据执行引擎Velox移交给Linux基金会，并联合谷歌、微软、英伟达等巨头成立Velox基金会。此举旨在应对AI智能体时代激增的数据查询需求，通过中立治理推动模块化数据系统的行业协作与创新。
-->

Meta将其开源数据执行引擎Velox移交给Linux基金会，并联合谷歌、微软、英伟达等巨头成立Velox基金会。此举旨在应对AI智能体时代激增的数据查询需求，通过中立治理推动模块化数据系统的行业协作与创新。

> 译自：[Google, Microsoft, and Nvidia already use Velox to speed up data processing. Now, Meta's handing it to the Linux Foundation.](https://thenewstack.io/meta-velox-linux-foundation/)
> 
> 作者：Paul Sawers

各大科技公司正齐心协力支持一个新的基金会，旨在为广受欢迎的开源项目创建一个供应商中立的归属地，该项目旨在帮助开发者构建更快、更高效的数据管理系统。

这个名为 [Velox](https://velox-lib.io/) 的项目是 Meta 的心血结晶。Meta 在内部开发了这个执行引擎，以提高其数据管理系统的性能和互操作性，随后于 [2022年将其开源](https://engineering.fb.com/2023/03/09/open-source/velox-open-source-execution-engine/)。

现在，Meta 已将该项目[移交](https://engineering.fb.com/2026/12/07/open-source/meta-is-contributing-velox-to-the-linux-foundation/)给 Linux Foundation（Linux基金会）。该基金会[计划建立一个独立的 Velox 基金会](https://www.linuxfoundation.org/press/linux-foundation-announces-intent-to-launch-velox-foundation)，并得到微软、谷歌、英伟达、Uber 和 IBM 等公司的支持。Meta 的软件负责人、Velox 项目负责人 [Pedro Pedreira](https://www.linkedin.com/in/pedro-pedreira/) 于周一在领英上发文，回顾了该项目的成功最终如何引领了这一时刻。

“开源项目的最好结果是它超越了创建它的公司，”Pedreira [写道](https://www.linkedin.com/feed/update/urn:li:activity:7535849497743085568/)。“今天，Velox 迎来了这一时刻。”

> “开源项目的最好结果是它超越了创建它的公司。”

Velox 的核心理念是，不同的数据管理系统可以共享相同的底层处理组件，使开发者能够调整其系统以适应新兴的计算需求，而不必重新构建相同的技术。这就是为什么 Pedreira 相信该项目将受益于更广泛的工程专业知识池。

“在需要模块化、快速演进的数据系统的 AI 时代，为 Velox 提供一个中立的归属地，可确保社区在未来数十年内推动共享创新，”Pedreira 补充道。

## AI 智能体改变查询需求

Velox 使用 C++ 编写，本质上是一个组件库，开发者可以将其整合到现有的数据系统中，以处理计算密集型操作，如过滤、连接、排序和聚合数据。通过批量处理数据并利用现代处理器架构，Velox 承诺在提高查询性能的同时减少所需的计算资源。

现在将 Velox 纳入独立治理的原因之一是 AI 智能体的激增，它们可以自主地查询企业数据并发出多个查询来完成单一任务。这对底层数据基础设施的性能和运营成本都产生了影响。

Linux Foundation 法律和战略项目高级副总裁 [Mike Dolan](https://www.linkedin.com/in/michaelkdolan/) 表示，智能体的工作负载“与人类驱动的分析看起来截然不同”，因为智能体在探索结构化和非结构化数据时，会生成相当多的查询，而且通常是同时进行的。Dolan 认为，让直面这些技术挑战的公司共同解决这些问题具有巨大优势。

“这使得对以下引擎的需求变得极为迫切：能够弹性扩展、保持较低的每查询成本和延迟，以及采用新的硬件加速和数据格式，而不会强迫团队重写管道，”Dolan 告诉 *The New Stack*。“开源没有定义的终点状态，在我们看来，这就是它的优势。”

## 寻找共同点

支持新基金会的公司已经在 Velox 中拥有巨大的商业利益。英伟达的参与包括 [Velox-cuDF](https://github.com/velox-foundation/velox/blob/main/velox/experimental/cudf/README.md)，这是一个允许 Velox 用户[将数据处理任务卸载到 GPU](https://velox-lib.io/blog/extending-velox-with-cudf/) 的模块。此外，谷歌在其 [Lightning Engine for Spark](https://cloud.google.com/blog/products/data-analytics/introducing-lightning-engine-for-apache-spark) 中使用了这项技术，而微软则将其整合到 [Microsoft Fabric](https://thenewstack.io/microsoft-fabric-agent-context/) 的原生执行引擎中。

正如 *The New Stack* [早在 9 月份报道的那样](https://thenewstack.io/microsoft-fabric-agent-context/)，微软正越来越多地将 Fabric 定位为企业 AI 智能体的数据底层，使它们能够访问从历史业务指标到实时运营数据的各项内容。

在伴随 Velox 基金会宣布成立的声明中，微软 Azure 数据执行副总裁 [Arun Ulag](https://www.linkedin.com/in/arunulag/) 提及了围绕服务于行业共同目的的技术来汇聚工程资源的优点。

> “当最困难的问题被解决一次并由所有人共享时，开源的效果最好。Velox 对数据处理正是做到了这一点。”

“当最困难的问题被解决一次并由所有人共享时，开源的效果最好，”Ulag 指出。“Velox 对数据处理正是做到了这一点。”

对于在 Velox 之上构建商业产品的公司来说，还有一个保护其长期工程投资的问题。

“虽然 Velox 的大多数组件维护者已经在 Meta 之外工作，但 Linux Foundation 的中立治理将确保技术战略和架构决策完全在公开透明的环境中进行，”Dolan 说。“这种中立性提供了长期保证，即该项目永远不会变成专有软件，这是促使整个行业进行更深入、更广泛工程投资所需的最后催化剂。”

当然，该基金会还必须适应在云计算、数据分析和 AI 基础设施领域相互竞争的公司的优先级。Dolan 认为，这些公司在各自业务中遇到的不同技术问题最终可以使所有使用 Velox 的人受益。

> “商业利益可以成为开源创新的催化剂。”

“商业利益可以成为开源创新的催化剂，”Dolan 说。“每个组织都有塑造其开发优先级的独特生产需求。然而，这种差异可以帮助扩大项目的范围并加速共享进展。与此同时，中立治理确保了技术路线图保持由社区驱动，而不是偏向任何单一供应商。”

虽然 Linux Foundation 已经接受了 Meta 捐赠的 Velox，但它尚未明确建立 [Velox 基金会](https://github.com/velox-foundation/)的时间表，该基金会随着时间的推移还将容纳来自更广泛的 Velox 生态系统的其他项目。