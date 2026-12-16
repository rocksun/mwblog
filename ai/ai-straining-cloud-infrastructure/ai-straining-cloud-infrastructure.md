<!--
title: 供不应求将是常态：11位技术领袖谈AI对云基础设施的巨大压力
cover: https://cdn.thenewstack.io/media/2026/12/29418486-yianni-mathioudakis-jyic0sfjswk-unsplash-1024x550.jpg
summary: 本文汇总了11位云原生与AI领域技术领袖的观点，探讨了人工智能工作负载对当前云基础设施带来的严峻压力，包括GPU短缺、遥测数据激增、数据主权回归以及智能体身份安全等核心挑战。
-->

本文汇总了11位云原生与AI领域技术领袖的观点，探讨了人工智能工作负载对当前云基础设施带来的严峻压力，包括GPU短缺、遥测数据激增、数据主权回归以及智能体身份安全等核心挑战。

> 译自：[Sajjan Gundapunnedi, senior engineering manager, Amazon EKS, AWS](https://thenewstack.io/ai-straining-cloud-infrastructure/)
> 
> 作者：TNS Staff

在过去的一个月中，*The New Stack* 在两场会议上进行了播客采访：加利福尼亚州圣何塞的 AGNTCon + MCPCon，以及犹他州盐湖城的 KubeCon + CloudNativeCon North America。过去十年的云原生工作为开发者提供了稳定、大多时候波澜不惊的基础设施。然而，AI工作负载正在以全新的方式对其进行考验：稀缺的GPU、爆炸式增长的遥测数据、需要身份的智能体，以及企业突然希望收回到自己硬件上的数据。

我们向那些运行和构建该基础设施的人询问了其压力最大的地方。以下是他们给出的11个回答。

## Sajjan Gundapunnedi, 亚马逊 EKS 高级工程经理, AWS

“[对GPU算力的需求](https://thenewstack.io/ai-cloud-taxonomy-2026/)或任何加速算力的需求在各地都超过了供应。所以真正的问题不仅在于你如何获得算力；还在于你如何充分利用手头已有的算力。……我认为短缺问题不会得到解决。我认为供应将永远落后于需求。”

> “真正的问题不仅在于你如何获得算力；还在于你如何充分利用手头已有的算力。我认为供应将永远落后于需求。”

*观看完整采访：*[获得GPU只是开始。询问AWS EKS。](https://www.youtube.com/watch?v=9_P9h3iI3yM)

## Dan Garfield, 开源副总裁, Octopus Deploy

“第一个牺牲品是GitHub。突然之间，GitHub总是宕机。嗯，发生什么了？好吧，人们只是提交了更多代码。……这就像这股巨浪拍击着那个服务。好吧，浪潮还在向前移动。下一个受到影响的是什么？是CI。”

*观看完整采访：*[AI正涌入软件流水线。Octopus Deploy称CD是下一个瓶颈](https://www.youtube.com/watch?v=qc94J4nL4qE)

## Shahar Azulay, 首席执行官兼共同创始人, groundcover

“由于云带来的复杂性、创新和模糊性，他们的遥测数据呈爆炸式增长，每年翻一番。……因此，他们在当前的可观测性供应商身上为这些数据付费，随着时间的推移，这基本上是以越来越大的规模把他们自己的数据租回给他们，价值开始停滞不前。”

*观看完整采访：*[为什么groundcover的首席执行官说智能体是可观测性的超级用户](https://www.youtube.com/watch?v=HiJVR8n1CYE)

## Robert Hodges, 实时分析高级副总裁, EDB

“现在，企业对其数据进入诸如OpenAI等公司的训练集感到非常非常 paranoid（戒备/多疑）。因此，他们想做的是把数据带回家。这意味着数据库也需要在家里运行，在网络内部运行。”

*观看完整采访：*[“数据层极具粘性”：EDB谈为什么AI智能体仍然需要受信任的数据库](https://www.youtube.com/watch?v=G0eW8LSplkc)

## Bianca Lewis, 执行董事, OpenSearch Software Foundation

“总拥有成本不再是我运行平台或向供应商付费的成本。如果我没有[数据主权](https://thenewstack.io/enterprise-ai-agent-governance/)基础设施，重新架构一切将花费我多少成本。当把这些成本分解开来时，它们是惊人的。”

*观看完整采访：*[“我们不再像人类那样进行查询了”：OpenSearch的Bianca Lewis谈AI智能体为何失败](https://www.youtube.com/watch?v=GC58GOJk1Qc)

## Jeu George, 共同创始人兼首席执行官, Orkes

“AI智能体和LLM模型何时变得有用？当它们拥有数据时。企业的数据保留在公司的云基础设施内部。他们希望保证其安全。”

*观看完整采访：*[Orkes ParticleDB如何将令人印象深刻的演示转化为卓越的应用程序](https://www.youtube.com/watch?v=JLpOzs1zFjE)

## Sean O’Dell, 开发者体验, Dynatrace

“我们是否会去构建超越Kubernetes的[运行AI工作负载的东西](https://thenewstack.io/5-tech-predictions-for-2026-from-ai-inference-to-kubernetes/)？也许最终会，但如果没有Kubernetes，我认为我们不会看到AI的激增。”

> “我们是否会去构建超越Kubernetes的运行AI工作负载的东西？也许最终会，但如果没有Kubernetes，我认为我们不会看到AI的激增。”

*观看完整采访：*[Dynatrace在KubeCon上发布其AI可观测性手册](https://www.youtube.com/watch?v=k_f4tvbZPiM)

## Manik Surtani, 共同创始人兼首席技术官, Agentic AI Foundation

“技术栈并没有真正明确定义。它不像云技术栈和CNCF或诸如此类的东西那样，非常非常清晰地定义了运行类似东西所需的部分，即云基础设施，对吧？这里并非如此。原因在于这是一个非常非常年轻的领域。”

*观看完整采访：*[“为变化做好准备”：AAIF的首席技术官谈为什么智能体技术栈不会定型](https://www.youtube.com/watch?v=KY7oz7qOpXI)

## Boris Kurktchiev, 现场首席技术官, Teleport

“你最终会发现，哦，我有Entra或者我有集中式目录，这意味着我有身份。但实际上，我有300个工具，它们对身份以及其他东西如何访问它有自己的理解。”

*观看完整采访：*[“沙盒化AI智能体是不够的”：Teleport的Boris Kurktchiev谈保护自主AI的安全](https://www.youtube.com/watch?v=kBrNFSAWmKE)

## Mike Chambers, 高级AI开发者体验工程师, AWS

“我真的希望我的智能体，或者智能体框架代码，然后去我的长期记忆里说，他刚刚打了个招呼。对于打招呼，我们有什么真正重要的记忆需要保留吗？大概没有吧，对吧？所以这在浪费计算周期。”

*观看完整采访：*[你的AI智能体需要LLM来决定下一步做什么吗？](https://www.youtube.com/watch?v=AiC47db6eEA)

## Todd Willey, 首席架构师, EDB

“过去是人们办公桌底下的台式机在运行服务器软件。现在将是我的智能体在云中运行它。”

*观看完整采访：*[“数据层极具粘性”：EDB谈为什么AI智能体仍然需要受信任的数据库](https://www.youtube.com/watch?v=G0eW8LSplkc)

在 *The New Stack* 的 YouTube 频道上观看我们所有近期的采访，并订阅以免错过接下来的采访。