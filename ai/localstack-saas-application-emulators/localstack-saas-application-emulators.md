
<!--
title: 第三方应用扩展
cover: https://cdn.thenewstack.io/media/2026/12/dcbc279a-ayush-kumar-1024x731.jpg
summary: LocalStack推出了面向SaaS应用的本地测试服务，通过在本地环境中仿真Stripe、Slack等第三方应用，帮助开发者和智能体避开实时API调用的延迟、风险与瓶颈。
-->

LocalStack推出了面向SaaS应用的本地测试服务，通过在本地环境中仿真Stripe、Slack等第三方应用，帮助开发者和智能体避开实时API调用的延迟、风险与瓶颈。

> 译自：[Third-party application extensions](https://thenewstack.io/localstack-saas-application-emulators/)
> 
> 作者：Adrian Bridgwater

LocalStack 将自己定位为本地云开发专家。这是一个略显同义反复的术语，从这个意义上讲，我们可以将本地云定义为一种允许开发人员在自己的机器上（或在隔离的、有时是沙盒化的本地环境中）构建、测试和模拟基于云的服务的的方法，而不是依赖于实时的云基础设施服务。

上周，[这家瑞士公司](https://www.localstack.cloud/)推出了 [LocalStack for SaaS Applications](https://www.localstack.cloud/localstack-for-saas-applications)，这是一项允许开发人员在本地构建和测试应用程序集成，而无需承担连接到实时[应用程序 API](https://thenewstack.io/why-most-apis-fail-in-ai-systems-and-how-to-fix-it/) 所带来的延迟、风险或挑战的服务。

## 第三方应用 extensions

LocalStack 的新产品线目前处于公开测试阶段，Stripe、Slack、Plaid、Xero、Resend 和 Logo.dev 的仿真器可供所有 LocalStack 用户使用。这些应用程序仿真器将 LocalStack 的本地云开发平台（该平台可仿真 AWS 和 Snowflake，自 10 月起 Azure 也处于公开测试阶段）扩展到了现代应用程序所依赖的第三方服务。

> “LocalStack for SaaS Applications 将彻底改变用户验证云基础设施行为的本地优先开发体验，带入了更广泛的第三方应用生态系统中。”

LocalStack 联合创始人兼 CTO [Waldemar Hummer](https://www.linkedin.com/in/whummer/) 表示：“类似于我们多年来一直进行仿真的 AWS 和 Azure 等超大规模云基础设施服务，传统上，可靠地测试与第三方应用程序的集成需要访问实时服务。LocalStack for SaaS Applications 将彻底改变用户验证云基础设施行为的本地优先开发体验，带入了更广泛的第三方应用生态系统中。”

Hummer 提到了多年来的 Azure 支持，但（如上所述）微软的超大规模云服务在经历了早期的 alpha 阶段后，直到今年 10 月才进入公开测试阶段。尽管如此，他称这一产品开发是 LocalStack 为其用户所扮演角色的“自然延伸”，特别是因为其社区越来越多地采用需要隔离的、可复现环境来独立构建、验证应用程序并将其交付到云端的 AI 智能体。

## 为什么 API 具有延迟、风险和挑战

为什么对 API 的缺点大惊小怪，特别是当[API 激增](https://thenewstack.io/what-is-api-sprawl-and-why-is-it-important/)是一个众所周知的问题，并且像 Google Cloud 的 Apigee、Salesforce 的 MuleSoft Anypoint Platform、Kong、Postman、SmartBear 等供应商一直在努力解决这个问题时？

因为（这并不是一个详尽的列表）API 测试会通过速率限制、网络延迟和测试瓶颈引入延迟，特别是当多个编码智能体同时生成和验证代码时。安全风险包括意外的数据泄漏和暴露的用户凭据。其他挑战包括不可预测的应用程序状态、不可靠的共享沙盒以及难以持续复现特定的测试场景。

值得注意的是，LocalStack 并没有消除 API 测试。它正在改变开发人员对其进行测试的端点——系统仍然进行 API 调用，但调用的是本地仿真器，而不是实时的 SaaS 提供商。

[ECI Research](https://www.efficientlyconnected.com/eci-research/) 的实践负责人兼首席分析师 [Paul Nashawaty](https://www.linkedin.com/in/paulnashawaty/) 表示：“LocalStack 进军 SaaS 应用程序仿真领域是本地优先开发演进中的自然下一步，尤其是随着企业加速采用 AI 驱动的软件开发。”

根据 Nashawaty 的说法，这一宣布引人注目的是，LocalStack 正在将基础设施仿真从云平台扩展到应用程序所依赖的 SaaS 服务。

“通过为 [Stripe](https://stripe.com/gb)、[Slack](https://slack.com/)、[Plaid](https://plaid.com/en-gb/) 和 [Xero](https://www.xero.com/uk/) 等服务提供本地仿真器，LocalStack 为开发人员和 AI 智能体提供了一种更受控的方式来验证应用程序行为、减少外部依赖并更早地在开发周期中发现集成问题。

Nashawaty 补充说：“最终，只有当团队能够验证、保护和可靠地发布这些智能体产生的内容时，更快的代码生成才能创造商业价值。随着智能体驱动开发的成熟，本地仿真、确定性测试和安全隔离将成为现代 AppDev 平台日益重要的组成部分。”

## 为什么共享沙盒并非小事

使用场景包括本地基础设施上的开发人员沙盒，以便按需测试代码更新，无论是手动编码还是通过对编码智能体的提示。根据 LocalStack 的说法，软件团队通常在连接到实时第三方 API 的共享沙盒环境中验证集成，这通常会导致延迟、施加速率限制并增加凭据泄漏的风险。

> “传统的沙盒对应用程序状态和行为的控制也有限，这使得复现复杂的业务场景（如特定历史计费交易序列、支付生命周期事件、API 故障或速率限制）变得困难。”

该公司在一份声明中指出：“传统的沙盒对应用程序状态和行为的控制也有限，这使得复现复杂的业务场景（如特定历史计费交易序列、支付生命周期事件、API 故障或速率限制）变得困难。随着智能体驱动的 AI 工作流增加了代码量，这些挑战减慢了速度并增加了生产中故障的风险。”

该公司表示，借助 LocalStack for SaaS Applications，软件开发人员和 AI 智能体可以在本地基础设施上将第三方应用程序仿真为单租户、按需的沙盒，从而提供即时集成验证，而没有连接到实时 API 的延迟、风险或挑战。

这种体验使开发人员和 AI 智能体能够在受控的、可重复的环境中模拟特定的业务场景，从而释放出更全面的测试覆盖率以及对业务关键型应用程序逻辑的验证，这在传统的开发沙盒中很难实现。

## LocalStack 客户怎么说？

基于云的支付平台公司 [PayNetWorx](https://www.paynetworx.com/) 的首席云架构师兼首席安全官 [John Calhoun](https://www.linkedin.com/in/john-m-calhoun/) 在一篇[LocalStack 客户故事](https://www.localstack.cloud/customer-stories/paynetworx)中出镜，解释了他为什么是其拥趸。

Calhoun 证实：“LocalStack 允许我们从昂贵的共享测试环境转向本地环境，开发人员可以在这里自由试验和积极测试，而不会互相干扰。”

通过将第三方 SaaS 仿真引入本地机器，LocalStack 旨在为脆弱的共享沙盒和实时 API 瓶颈提供一个实用的替代方案。如果这意味着软件工程师（他们可能已经认为自己是云原生皈依者）必须在真实云环境的规模上权衡高保真控制，那就这样吧。