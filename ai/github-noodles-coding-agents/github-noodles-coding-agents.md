<!--
title: 智能体时代的协作
cover: https://cdn.thenewstack.io/media/2026/12/c1db49b1-oleg-ivanov-w58xev2ji5u-unsplash-1-1024x683.jpg
summary: GitHub推出全新协作工具Noodles，旨在为开发者与AI编程智能体打造一个共享的工作环境，通过整合项目规划、决策记录与原型开发，开启智能体时代的人机协作新范式。
-->

GitHub推出全新协作工具Noodles，旨在为开发者与AI编程智能体打造一个共享的工作环境，通过整合项目规划、决策记录与原型开发，开启智能体时代的人机协作新范式。

> 译自：[Collaboration in the agentic era](https://thenewstack.io/github-noodles-coding-agents/)
> 
> 作者：Paul Sawers

GitHub 发布了一款全新的协作工具，旨在帮助软件开发团队及其 AI 编程智能体在共享环境中规划项目、做出决策并协调工作。

这款名为 [GitHub Noodles](https://docs.github.com/en/github-noodles/about-github-noodles) 的浏览器端产品将软件构建过程中的许多准备工作——从定义需求到开发原型——带入了 GitHub 本身，并可与最终的代码进行关联。

这一发布是周二在线举行的 [GitHub Copilot Day](https://github.com/events/github-copilot-day/2026-12) 活动的一部分。在这场活动中，这家微软子公司发布了一系列产品，包括对 [Copilot Code Review](https://blog.github.com/changelog/2026-12-15-copilot-code-review-max-adaptive-security-scans-and-holiday-discount/)、[Agent Merge](https://blog.github.com/changelog/2026-12-15-agent-merge-in-the-cloud-adds-review-fixes-and-easier-rollout-at-scale/) 以及 [Copilot 计算机使用功能](https://blog.github.com/changelog/2026-12-15-github-copilot-computer-use-available-on-linux-and-in-the-cloud-select-an-option/)的更新。

> “把 Noodles 想象成人类与智能体协作的画布。”

在介绍 Noodles 时，GitHub 首席产品官 [Mario Rodriguez](https://www.linkedin.com/in/mariorodriguez3/) 指出了让开发者及其智能体了解项目需求和决策的挑战，因为大部分信息都分散在文档、聊天线程和会议纪要中。

Rodriguez 在活动中表示：“把 Noodles 想象成人类与智能体协作的画布。”

Noodles 最初作为受邀制的技术预览版推出，GitHub 目前已开放[候补名单](https://github.com/github_noodles_waitlist)。

## 智能体时代的协作

事实上，过去几个月里这一领域活动频繁，因为各大公司都在应对当 AI 智能体成为团队项目积极参与者时所带来的实际挑战。

例如，OpenAI 推出了 [ChatGPT Space](https://chatgpt.com/features/space/)，同事和各自的 AI 智能体可以在其中就共享文档和其他资源进行协作。与此同时，Slack 推出了 [Slack Code](https://thenewstack.io/slack-code-agent-channels/)，为编程智能体及其人类同伴提供了专门的频道来开发软件。

在其他地方，支付巨头 [Block 开发了 Buzz](https://thenewstack.io/block-buzz-agent-workspace/)，这是一个面向人类和智能体的开源、可自托管的协作环境；而 [Vercel 推出了 Board](https://thenewstack.io/vercel-board-agent-swarms/)——一个消息传递和任务管理系统，智能体可以通过它协调活动并认领分配的任务。

> “当你进入这个新循环时，价值的单位实际上是已完成的软件工作。”

在 Noodles 发布之前，Rodriguez 认为编程智能体的激增有必要重新思考工程团队如何衡量生产力，并质疑了 Token 消耗和故事点（story points）等指标的价值。

Rodriguez 说：“当你进入这个新循环时，价值的单位实际上是已完成的软件 work。”

对于 GitHub 来说，完成该软件工作的前提之一是确保编程智能体能够访问团队决策背后的推理过程。

GitHub 在周二发布的一篇配套[博客文章](https://blog.github.com/changelog/2026-12-15-github-noodles-in-technical-preview/)中表示，AI 智能体在软件开发中的日益参与正在改变团队记录和传达计划的方式。

该公司写道：“现在，人类和智能体正以机器的速度并肩构建软件。这种转变需要一种新的协作媒介，让人们和智能体从一开始就共享工作的完整上下文。”

> “现在，人类和智能体正以机器的速度并肩构建软件。”

## 为编程智能体提供宏观视野

GitHub 的这款新产品围绕着单个笔记本（被称为 noodles）组织，团队可以针对特定功能、项目或调查创建这些笔记本。

每个 noodle 可以包含 Markdown 文档、交互式 HTML 页面和数字白板（GitHub 称之为 Doodles）。

在在线演示期间，Rodriguez 展示了如何使用 Noodles 来记录咖啡订购应用程序的架构，其中包含嵌入的 Mermaid 图表以及关于应用程序及其预期行为的决策记录。

例如，一个为视频游戏开发成就系统的团队可以使用 Doodle 来规划玩家如何获得奖励、创建成就通知的交互式原型，并编制链接到 GitHub 拉取请求的实现清单。

> “决策是一等公民（first-class primitive）。”

关于该功能的疑问——例如是否应该在玩家个人资料上显示成就——也可以单独记录，并附带所有者、截止日期和支持理由。

Rodriguez 说：“决策是一等公民。每个决策都与你的计划和原型相邻。当新队友或智能体加入时，它依然保持清晰和明确。”

![Planning and tracking a software feature.](https://cdn.thenewstack.io/media/2026/12/6ee8dcc8-gif1.gif)

*规划和跟踪软件功能。*

用户可以通过 Noodles 网络界面与 Copilot 交互，以完善需求、编辑文档并生成原型。Rodriguez 还演示了用户如何在 Copilot 应用内部直接编辑笔记本，并在两个环境之间同步更改。

Noodles 还通过包含模型上下文协议（MCP）服务器、工具和技能的插件与本地编程智能体集成，使智能体能够访问项目信息、承担任务并报告进度。这延伸到了第三方智能体，例如 Anthropic 的 Claude。

回到游戏开发的例子，开发者可以直接从成就规划页面启动智能体会话，并简单地指示 Copilot “实现下一个任务”。该公司表示，这种交接传递了对相关 noodle 或页面的引用，使智能体能够通过 GitHub 的远程 MCP 服务器检索支持项目上下文。

![Delegating the next task to Copilot.](https://cdn.thenewstack.io/media/2026/12/0c3f8b4d-gif2.gif)

*将下一个任务委托给 Copilot。*

根据 [Noodles 文档](https://docs.github.com/en/github-noodles/about-github-noodles)，即使在自动驾驶（Autopilot）模式下，智能体也被指示将笔记本内容视为参考材料，并在推送代码或打开拉取请求之前寻求人类对目标仓库和分支的确认。

个人和组织 GitHub 账户均有资格参与预览，不过 Noodles 集成的 Copilot 功能需要付费的 Copilot 订阅并消耗 GitHub AI 积分。

GitHub 尚未表明计划何时更广泛地提供 Noodles。