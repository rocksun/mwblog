<!--
title: AWS开源Strands Stash，让Claude Code与Codex实现单文件夹上下文拉取
cover: https://cdn.thenewstack.io/media/2026/12/cd75125c-bekeen-co-gbthzioybp8-unsplash-scaled.png
summary: AWS开源了全新工具Strands Stash，允许AI智能体通过类似文件系统的单一目录管理外部上下文。该工具可有效减少Token消耗，支持Claude Code和Codex等多种主流智能体框架。
-->

AWS开源了全新工具Strands Stash，允许AI智能体通过类似文件系统的单一目录管理外部上下文。该工具可有效减少Token消耗，支持Claude Code和Codex等多种主流智能体框架。

> 译自：[AWS open-sources Strands Stash so Claude Code and Codex can pull context from a single folder](https://thenewstack.io/aws-strands-stash-context/)
> 
> 作者：Paul Sawers

当智能体（Agent）完成一项任务可能只需要文档或数据库中的区区几行代码，但工具响应的完整内容却常常全部涌入模型的上下文窗口。随着智能体承担更长、更复杂的任务，这意味着它们将宝贵的上下文空间和 Token 消耗在了那些可能永远也用不到的信息上。

这是亚马逊云科技（AWS）正试图通过一项名为 [Strands Stash](https://strandsagents.com/docs/user-guide/stash/overview/) 的全新开源工具来解决的问题，该工具为 AI 智能体提供了一种通过文件系统管理上下文的方法。

Stash 是 AWS Strands 家族的最新成员。该家族始于 [Strands Agents](https://github.com/strands-agents/)，这是一个 AWS [去年推出的](https://aws.amazon.com/blogs/opensource/introducing-strands-agents-an-open-source-ai-agents-sdk/)开源 SDK，旨在简化 AI 智能体开发。随后在 9 月，AWS [开源了 Strands Harness](https://thenewstack.io/aws-strands-harness-agent/)，这是一个即开即用的通用智能体，据称其性能可媲美 Anthropic 的 Claude Code 和 OpenAI 的 Codex，同时 Token 成本降低了 28%。

## 将上下文作为文件

在周二发布该工具的[博客文章](https://strandsagents.com/blog/introducing-strands-stash/)中，AWS 解释说，开发人员通常只能诉诸于截断工具结果、精简上下文窗口或为单个数据源构建自定义工具。然而，这些方法可能会损害智能体性能，并使得在不同 harness 之间切换变得更加繁琐。

> “这些变通方法仍然让智能体状态与其 harness 绑定在一起。”

“这些变通方法仍然让智能体状态与其 harness 绑定在一起，”作者写道，“harness 自身的压缩和记忆功能停留在该 harness 内部，因此团队在更换 harness 时不得不重新构建上下文层。”

通过 Strands Stash，AWS 将智能体已经熟悉的文件系统接口扩展到了外部上下文源。一个小型后台程序与智能体并行运行，将来自内存存储、知识库、MCP 服务器和其他来源的信息作为 Markdown 和 JSON 文件整合到一个单独的目录中。

![Strands Stash 给智能体提供了一个用于上下文的文件系统](https://cdn.thenewstack.io/media/2026/12/dff063ec-gif1.gif)

*Strands Stash 给智能体提供了一个用于上下文的文件系统。图片来源：AWS。*

每个源都有自己的子文件夹，并在 `_sources/` 下有一个描述性页面，解释其包含的内容以及如何访问它。开发人员只需几行配置或通过插件即可添加新的源，从而为智能体提供了一种在不同数据源之间访问和搜索数据的一致方法。

当工具返回大量数据时，Stash 会在符合配置存储限制的前提下，将完整结果保存到文件中，并向智能体提供简短的预览和文件路径。其余数据则保留在上下文窗口之外，直到需要时再调用。

至关重要的是，智能体本来就懂得如何导航文件系统。通过使用诸如 `ls`、`cat` 和 `grep` 等熟悉的 shell 命令，智能体可以定位、读取和过滤其所需的信息。例如，查询客户订单记录的智能体可以隔离出已退款的订单，而无需将每条记录都发送给模型。

![智能体使用标准的 shell 命令来检索和过滤上下文。](https://cdn.thenewstack.io/media/2026/12/86785364-gif2.gif)

*智能体使用标准的 shell 命令来检索和过滤上下文。图片来源：AWS。*

由于该上下文独立于 harness 存在于文件系统中，智能体还可以在支持的情况下与子智能体共享其工作区。笔记和内存可以跨会话甚至跨不同的 harness 持久保存。

Stash 兼容 [Claude Code](https://strandsagents.com/docs/user-guide/stash/integrations/claude-code/) 和 [Codex](https://strandsagents.com/docs/user-guide/stash/integrations/codex/)，以及 AWS 的 [Kiro](https://strandsagents.com/docs/user-guide/stash/integrations/kiro/) 和 [Strands Agents](https://strandsagents.com/docs/user-guide/stash/integrations/strands-agents/)。它自带对 AWS 服务（如 Bedrock AgentCore Memory 和 Bedrock Knowledge Bases）的内置集成，同时支持模型上下文协议（MCP）服务器。

值得注意的是，Stash 并不一定对所有智能体都有益。对于涉及小型工具结果的较短任务，AWS 承认导航文件系统的额外开销可能会超过其带来的好处。

要开始使用，开发人员可以通过 npm (`npm install -g @strands-agents/stash`) 或 Python (`pipx install strands-stash`) 全局安装 Stash，同时也可以[通过 GitHub](https://github.com/strands-agents/stash) 获取独立安装脚本。`stash configure` 命令可指导开发人员设置上下文源，而 `stash attach` 则用于连接他们选择的 harness。

Stash 目前正面向 Linux 和 Apple 硅芯片 Mac 提供预览版，AWS 还[发布了一份快速入门指南](https://strandsagents.com/docs/user-guide/stash/quickstart/)，无需 AWS 账户即可上手。

## 超越上下文管理

Strands Stash 是 AWS 旨在降低运行 AI 智能体成本的更广泛举措的一部分。本周，该公司[还在其开源智能体评估工具包](https://strandsagents.com/blog/introducing-harness-optimization-strands-evals/) [Strands Evals](https://github.com/strands-agents/evals) 中[引入了 harness 优化](https://strandsagents.com/blog/introducing-harness-optimization-strands-evals/)功能。

这项新功能使针对开发人员自己的测试用例调优系统提示词、工具描述、技能和其他 harness 设置的过程实现了自动化。在一个涉及模拟电信客户服务任务的基准测试中，AWS 将 Claude Haiku 5.5 的任务成功率从 60% 提高到了 99%，同时将 Token 成本降低了 16%，尽管其他基准测试表明，提高准确性有时会以消耗更多 Token 为代价。

> “智能体正出现在那些启动时间、内存和并发性至关重要的场景中。”

此外，AWS 还在针对基础设施开销，推出了[面向 Rust 的 Strands Harness 及其底层 SDK](https://strandsagents.com/blog/strands-agents-rust-harness-sdk/) 的开发者预览版。

AWS 首席工程师[阿伦·贝利斯（Arron Bailiss）](https://www.linkedin.com/in/arronbailiss/)在宣布支持 Rust 的[博客文章](https://strandsagents.com/blog/strands-agents-rust-harness-sdk/)中，指出了 AI 智能体在无服务器计算、机器人技术和资源受限的边缘设备中日益增长的应用。

贝利斯写道：“智能体正出现在那些启动时间、内存 and 并发性至关重要的场景中。”

在 AWS Lambda 上的测试中，Rust 实现记录的中位冷启动时间为 50 毫秒，而 TypeScript 为 635 毫秒，Python 为 2,428 毫秒，同时其内存消耗大约仅为另外两种实现方式的四分之一。

值得一提的是，AWS 是[使用 Strands Factory](https://strandsagents.com/blog/introducing-strands-factory/) 构建的 Rust 实现。Strands Factory 是一个基于 Strands Harness 及其 SDK 的自主软件开发系统，该公司也在本周将其开源。

这些进展是 AWS 降低各个层面（包括模型本身）智能体运营成本的更广泛努力的一部分。就在上周，[AWS 发布了 Strands Decider v2](https://thenewstack.io/aws-strands-decider-v2/)，这是一系列开源权重模型，旨在处理常规智能体决策，而无需承担调用大型语言模型的昂贵费用。