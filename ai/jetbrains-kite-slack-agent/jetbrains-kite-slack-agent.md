<!--
title: 给AI智能体更多Slack空间：JetBrains推出Kite智能体入驻Slack
cover: https://cdn.thenewstack.io/media/2026/12/a5d333d6-stephen-phillips-hostreviews-co-uk-ae0ix-blcjc-unsplash-1024x683.jpg
summary: JetBrains推出全新AI智能体Kite，允许软件开发团队直接在Slack中进行协作、排查Bug并自动化执行工程任务，标志着JetBrains业务正逐步超越传统IDE。
-->

JetBrains推出全新AI智能体Kite，允许软件开发团队直接在Slack中进行协作、排查Bug并自动化执行工程任务，标志着JetBrains业务正逐步超越传统IDE。

> 译自：[Cutting agents some slack](https://thenewstack.io/jetbrains-kite-slack-agent/)
> 
> 作者：Paul Sawers

JetBrains 推出了最新举措，旨在将 [Air](https://www.jetbrains.com/air/) 打造成工程团队进行智能体驱动软件开发的中心，将 AI 智能体引入软件项目日常协调的核心阵地：Slack。

这家总部位于捷克的开发者工具公司以集成开发环境（IDE）闻名，如 IntelliJ IDEA、PyCharm 和 WebStorm。目前，该公司已为其直接在 Slack 中运行的 AI 智能体 [Kite 开启了抢先体验计划](https://kite.jetbrains.media/)。Kite 可以利用团队的对话、代码库、问题追踪器和积累的知识，按需或自主地承担工程任务。

在周三发布的一篇[博客文章](https://blog.jetbrains.com/air/2026/12/air-kite-agent/)中，[JetBrains AI 编码智能体 Junie](https://thenewstack.io/jetbrains-junie-local-agent/) 的营销负责人 Dmitry Savelev 表示，在团队确定的参数范围内，Kite 可以响应预定义事件、将任务执行到底，并承担例行职责。

他写道：“你来决定 Kite 可以访问什么以及它被允许做什么。”

![Kite in Slack](https://cdn.thenewstack.io/media/2026/12/cf3c1bc8-slack-imgs-1024x640.png)

*Kite in Slack*

## 给AI智能体更多 Slack 空间

值得注意的是，对于希望将 AI 智能体引入软件开发团队日常运营的公司来说，Slack 已经成为了一个焦点。

就在本周，Anthropic [推出了正式版 Claude Tag](https://claude.com/resources/articles/claude-tag-generally-available-in-slack)，使团队[能够在 Slack 对话中直接调用 Claude](https://thenewstack.io/anthropic-claude-tag-slack/)，并让它监控频道以寻找可以自主承担的任务。上个月，[Vercel 推出了 Board](https://thenewstack.io/vercel-board-agent-swarms/)，这是一个用于协调与 Slack 同步的智能体群（swarms）的系统，而 Cognition 的 Devin [也继续拥抱 Slack](https://devin.ai/blog/introducing-devin-bots)。

Salesforce 首席执行官 [Marc Benioff](https://www.linkedin.com/in/marcbenioff/) 在五年前以 277 亿美元的交易[收购了 Slack](https://investor.salesforce.com/news/news-details/2021/Salesforce-Completes-Acquisition-of-Slack/default.aspx)。[他上个月在 X 上](https://x.com/Benioff/status/2123249365875904551)表达了对这一发展的热情，指出 Cognition 等公司是如何将“Slack 作为可信的智能体基础设施”来使用的。

就 JetBrains 而言，它正在将 Slack 视为其不断增长的智能体开发工具生态系统的又一个切入点。至关重要的是，这代表着它迈出了超越 IDE 的又一步，使 JetBrains 能够为整个软件开发团队服务，无论其开发人员使用哪种代码编辑器。

## 开始放飞 Kite

简要回顾一下，早在 9 月份，JetBrains 就将其多项智能体开发计划[整合到了 Air 旗下](https://thenewstack.io/jetbrains-air-agents-ide/)，涵盖了针对个人开发者、团队协作和企业治理的工具。Kite 建立在 Air Teams 的基础之上，重复使用了团队已经配置的代码库、云环境和外部服务。

JetBrains 在 9 月份的发布会上还低调预告了一个名为 [Air Mate](https://www.jetbrains.com/help/air/air-mate.html) 的基于 Slack 的智能体，现在它似乎已经演变成了 Kite。

JetBrains 首席执行官 [Kirill Skrygan](https://www.linkedin.com/in/kirill-skrygan-7b86073a/) 于周三在 X 上将 Kite 描述为一个“元智能体”（meta agent），旨在协调其他智能体并适应软件工程团队的组织结构。

Skrygan[写道](https://x.com/kskrygan/status/2130683513053589816?s=20)：“你可以在组织内部同时拥有个人 Kite 和团队相关的 Kite。”

确实，这意味着个人可以通过 Slack 私信私下使用 Kite 来完成自己的任务，而团队则可以建立共享实例，拥有自己的集体记忆、指令和访问权限。

例如，开发人员可以在 Slack 线程中标记 Kite 来调查 Bug，并选择 Claude Code、Codex 或 Junie 来执行工作。Kite 可以检查代码、实现修复、发起 Pull Request 并处理后续的评审反馈。

> “只有当智能体理解其工作环境时，自主性才有用。”

团队还可以配置 Kite 以响应特定事件（如 CI 失败），或执行例行任务而无需任何人标记它。JetBrains 表示，Kite 甚至可以从频道对话中识别潜在工作并主动提出承担。

![Kite undertaking tasks directly from Slack](https://cdn.thenewstack.io/media/2026/12/1053c45d-thegiftouse.gif)

*Kite 直接在 Slack 中承接任务*

Kite 的核心是一个共享内存，当团队成员与智能体互动时，它会自动建立，利用 Slack 对话、问题追踪器和代码库。通过一个人与 Kite 的互动获得知识可以为它为团队中其他人所做的工作提供参考。

Savelev 写道：“只有当智能体理解其工作环境时，自主性才有用。”

例如，在实现修复时，Kite 可以参考早期的架构讨论并链接到原始对话来解释其方法，同时遵循关于应针对哪些分支以及谁应该审查更改的特定频道指令。

> “当 Kite 工作时，它会使用你的产品上下文，例如关于目标、架构、团队流程以及谁拥有什么的信息。”

Savelev 补充说：“当 Kite 工作时，它会使用你的产品上下文，例如关于目标、架构、团队流程以及谁拥有什么的信息。”

管理员还可以配置 Kite 可以访问哪些代码库和服务，以及其云执行环境的网络限制和其他参数。团队可以决定哪些操作需要批准，并限制 Kite 将 Pull Request 合并到主分支中。

![Configuring Kite's execution environment in JetBrains Air](https://cdn.thenewstack.io/media/2026/12/c0d3c341-image-6-1-1024x634.jpg)

*在 JetBrains Air 中配置 Kite 的执行环境*

JetBrains 表示，它已经在 500 多个内部 Slack 频道中使用了 Kite，员工向该智能体发送了 45,000 条消息。此外，它表示 Kite 占 Kite 自身代码库中合并的 Pull Request 的 20%，并已从头到尾完成了这些工作。

## IDE 之外的生活

Kite 的抢先体验计划向所有 JetBrains 企业客户开放，使用费用通过 JetBrains 在 [2025 年 8 月引入的 AI 额度系统](https://blog.jetbrains.com/ai/2025/08/a-simpler-more-transparent-model-for-ai-quotas/)进行计费，其中一个额度等同于 1 美元的 AI 使用费。管理员可以施加月度限制，并通过活动（包括聊天、预定任务和监控）来追踪消耗量。

![Tracking Kite's AI credit consumption in JetBrains Air](https://cdn.thenewstack.io/media/2026/12/f2f8cc13-image-7-1-1024x634.jpg)

*在 JetBrains Air 中追踪 Kite 的 AI 额度消耗*

正如 *The New Stack* [之前报道的那样](https://thenewstack.io/ide-vs-desktop-agent/)，编码智能体的崛起引发了对 IDE 未来以及以此为基础建立业务的公司的未来的质疑。

Kite 的到来对 JetBrains 来说是一个特别有趣的节点。该公司[上周宣布了](https://thenewstack.io/jetbrains-ide-subscription-price-hikes/)新一轮的订阅价格上涨，同时[向员工提供自愿离职的机会](https://blog.jetbrains.com/blog/2026/12/01/jetbrains-at-26-our-priorities/)，以重新评估其战略重点。

与此同时，JetBrains 正在投资自己的 AI 编码模型，[最近发布了 Mellum2.1 Instruct](https://thenewstack.io/jetbrains-mellum2-1-instruct-coding-model/)，旨在降低与常规编码任务相关的计算成本。

有了 Kite，JetBrains 赋予了企业在 IDE 之外为其产品付费的又一个理由。

那些希望尝试 Kite 的人可以[申请抢先体验](https://kite.jetbrains.media/)，该智能体可通过 [Slack 市场](https://slack.com/marketplace/A0BJYJRLZKQ-kite)获取，并通过 JetBrains Air 进行配置。