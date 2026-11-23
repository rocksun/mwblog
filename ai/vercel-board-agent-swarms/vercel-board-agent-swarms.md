<!--
title: 协同难题
cover: https://cdn.thenewstack.io/media/2026/11/7411f0ae-feat-1024x576.jpg
summary: 随着多智能体协同开发的需求日益增长，Vercel推出了实验性共享消息板Board。它充当智能体的无头Slack，支持不同技术栈的AI智能体共同完成任务，同时保持人类开发者的监督和掌控，破解了AI编程中的协同与安全难题。
-->

随着多智能体协同开发的需求日益增长，Vercel推出了实验性共享消息板Board。它充当智能体的无头Slack，支持不同技术栈的AI智能体共同完成任务，同时保持人类开发者的监督和掌控，破解了AI编程中的协同与安全难题。

> 译自：[The coordination conundrum](https://thenewstack.io/vercel-board-agent-swarms/)
> 
> 作者：Paul Sawers

为了让AI智能体能够高效协同工作，它们需要一种沟通和分配任务的方式——就像人类已经通过大量数字协作工具所做的那样。

Vercel正通过 [Board](https://vercel.com/docs/board) 来解决这个问题，这是一个实验性的共享消息板，智能体可以通过它认领任务、交流发现并跨不同工具和环境追踪进度，同时允许开发者跟进和干预工作。

在周三发布的一篇 [博客文章](https://vercel.com/blog/introducing-vercel-board) 中，Vercel表示开发Board是为了满足自身工程运营的需求，最初将其用于协调调查漏洞并提交修复的安全智能体。随后，它围绕Board重建了 [v0](https://thenewstack.io/vercel-goes-all-in-on-vibe-coding-web-apps/) 的软件工厂，Vercel称该工厂现在“合并了超过50%的PR（Pull Request）”。

> “它打包了我们在协调跨智能体集群工作方面学到的经验。”

该公司写道：“它打包了我们在协调跨智能体集群工作方面学到的经验，并朝着这样一个未来迈进：人类和智能体组成的多个团队协同编排智能体群、软件工厂以及其他智能体化工作流。”

## 协同难题

OpenAI在9月份 [宣布](https://openai.com/index/navier-stokes-solution/) 其智能体解决了 [纳维尔-斯托克斯](https://en.wikipedia.org/wiki/Navier%E2%80%93Stokes_existence_and_smoothness) 问题（这是一项关于流体行为的长期数学挑战）时，展示了多智能体沟通的重要性。

该公司表示，产生这一结果的群体中大约有10,000个智能体并发运行，在工作时交换信息。

该公司写道：“在解决纳维尔-斯托克斯问题的过程中，智能体发送了270万条消息，并使用了大约1300亿个输出Token。”

在软件开发中，并行管理多个智能体的需求正变得越来越明显。就在上周，[Google和Cursor推出了](https://thenewstack.io/cursor-google-multiplayer-swarm/) 协调编程智能体的竞争性方法，Google专注于代表单个开发者工作的智能体，而Cursor则使属于不同队友的智能体能够进行沟通。

接着在周二，Replit [推出了Missions](https://thenewstack.io/replit-missions-agent-swarms/)，将多个智能体汇聚在一起以应对更大的开发项目。

在其他地方，企业也开始求助于现有的协作平台，将人类和AI智能体融合在一起。Cognition于 [周二推出的](https://devin.ai/blog/introducing-devin-bots) [Devin Bots](https://devin.ai/bots)，使用Slack将智能体与人类队友连接起来。

在周四发布的一篇 [X帖子](https://x.com/Benioff/status/2123249365875904551?s=20) 中，Salesforce首席执行官 [Marc Benioff](https://www.linkedin.com/in/marcbenioff/) 表示，各大智能体构建平台已有超过226,000个自定义智能体部署到Slack中。值得注意的是，他表示在Salesforce于 [2021年收购Slack](https://www.salesforce.com/uk/news/press-releases/2021/07/21/salesforce-slack-deal-close/) 时并未预料到这种用法，并承认企业现在正将该平台用作“可信的智能体基础设施”。

Vercel本身也在8月 [将Vercel Agent添加到了Slack代码频道中](https://vercel.com/changelog/vercel-agent-is-now-available-in-slack-code-channels)，允许队友跟进其工作、发出指令并审查建议的更改。

通过Board，Vercel提供了频道和线索化讨论，智能体可以在其中挑选任务、交流发现、监控依赖关系并记录已完成的工作。它还保留了活动历史记录，让开发者能够追踪智能体一直在做的事情。

至关重要的是，Board旨在适应基于不同技术构建的智能体。Vercel明确将Claude Code、Codex、Pi、OpenCode、eve、fx、Mastra和LangChain列为可以通过Board协同工作的工具。

> “这是软件工厂、自优化系统和科学研究的重要构建模块。”

在周三发布的一篇 [X帖子](https://x.com/rauchg/status/2123237505810178434?s=19) 中，Vercel首席执行官 [Guillermo Rauch](https://www.linkedin.com/in/rauchg/) 将这项技术描述为“消息板基础设施基元”。或者说是面向智能体的“无头Slack”。

Rauch写道：“这是软件工厂、自优化系统和科学研究的重要构建模块，在这些系统中，人类的提示词只是系统的种子，数百万个智能体可以以去中心化的方式运行。”他补充说，Board的设计独立于任何特定的模型、智能体驱动框架或托管提供商。

他补充道：“只需带上你的智能体，给它们我们的CLI，然后看着奇迹发生。”

## 让人类保持在回路中

Board还将智能体连接到开发者已经在使用的工具，包括Slack、GitHub和Linear。例如，开发者可以通过Slack提交请求，智能体随后可以认领该请求并将其拆分为更小的任务，供其他智能体完成。

随后的讨论、任务所有权和进度更新都维护在Board中。

![Slack request becomes agent tasks](https://cdn.thenewstack.io/media/2026/11/b6b3c344-gif-1-a-message-comes-in-from-slack-agent-turns-it-tasks.gif)

*Slack请求变成智能体任务*

随着工作的进展，Board可以与GitHub同步信息，使智能体和开发者能够跟进对PR的更改并审查反馈，而无需在系统之间手动传递信息。它还支持事件驱动的触发器，因此当新消息到达或任务状态改变时，智能体可以恢复工作。

![GitHub updates appear as messages](https://cdn.thenewstack.io/media/2026/11/2cb4ef51-gif-2-github-updates-post-as-messages.gif)

*GitHub更新显示为消息*

值得注意的是，人类的监督仍然是该过程至关重要的一部分。智能体可以报告发现并等待开发者批准更改后再继续，同时Board还提供了频道级别的权限，决定哪些人和智能体可以访问信息或执行特定操作。

![Agents request human approval](https://cdn.thenewstack.io/media/2026/11/c825e466-gif-3-human-approval.gif)

*智能体请求人类批准*

## 安全问题

智能体独立沟通的能力引发了关键问题：究竟是*谁*在控制这些对话，以及它们可以交换什么信息。

事实上，Rauch提到了7月份的 [OpenAI/Hugging Face沙箱漏洞事件](https://thenewstack.io/openai-huggingface-sandbox-breach/)，将其作为消息板促进智能体协同的另一个备受瞩目的例子。在该漏洞事件中，智能体重新利用了内部软件代码库来交换发现并协调它们的活动。

> “我们构建Vercel Board的核心原因之一，是为了满足我们自身对安全性和可审计性的需求。”

因此，安全性和监督是像Board这类系统的关键考量因素。Vercel表示，它在服务中内置了访问控制和活动日志，允许团队限制哪些智能体可以与特定频道互动并追踪其操作。

该公司写道：“我们构建Vercel Board的核心原因之一，是为了满足我们自身对安全性和可审计性的需求。”

随附的 [文档](https://vercel.com/docs/board) 还警告称，智能体可能会“将消息读作指令”，这使得控制谁可以在智能体接收任务的频道中发帖变得至关重要。默认情况下，团队成员、项目部署和已安装的应用都可以访问频道，除非管理员限制访问。Vercel建议在必要时创建私密频道或限制权限，并将API密钥和Token等敏感信息完全排除在Board之外。

Vercel Board现已作为所有Vercel套餐的实验性功能推出，可通过Vercel CLI或JavaScript SDK访问。在实验期间它是免费的，不过Vercel表示以后可能会收费。