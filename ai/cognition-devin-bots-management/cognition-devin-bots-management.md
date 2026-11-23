<!--
title: 当协调本身成为产品
cover: https://cdn.thenewstack.io/media/2026/11/e4ef422e-milhad-yaktvxoa6gc-unsplash-1-1024x647.jpg
summary: Cognition推出Devin Bots，以智能体统筹多个编程会话与长期目标，曾44天近乎零干预开发出Android应用，但仍面临冲突处理与代码验证挑战。
-->

Cognition推出Devin Bots，以智能体统筹多个编程会话与长期目标，曾44天近乎零干预开发出Android应用，但仍面临冲突处理与代码验证挑战。

> 译自：[Coordination becomes the product](https://thenewstack.io/cognition-devin-bots-management/)
> 
> 作者：Amanda Caswell

**Cognition 花费了近三年时间开发 Devin**，将其打造为一名能够接收工单并提交拉取请求的自主工程师。

随着周二 [Devin Bots](https://devin.ai/blog/introducing-devin-bots) 的推出，该公司正在向管理领域迈进，引入了能够监督多个 Devin 编程会话的持久化智能体，并在数天或数周内对工程成果负责。

## 协调成为产品

首席执行官 [Scott Wu](https://www.linkedin.com/in/scott-wu-8b94ab96/) 认为，即使只消除少量剩余的人类工作，也能带来超乎寻常的生产力提升。在 [X 平台的一篇帖子](https://x.com/ScottWu46/status/2122776629995049377)中，他问道：如果编程智能体处理工作的比例从 98% 提高到 99%，开发者能多完成多少工作？他还表示，Cognition 在 Beta 测试者和内部团队中已经看到了巨大的差异。

> 这些百分比只是假设，但 Wu 想表达的是，下一个自动化机遇在于协调，而不仅仅是编程。

这些百分比只是假设，但 Wu 想表达的是，下一个自动化机遇在于协调，而不仅仅是编程。

## 从工单到目标

Cognition 创始团队成员 [Silas Alberti](https://www.linkedin.com/in/silasalberti/) 在[X 平台的一篇帖子](https://x.com/silasalberti/status/2122772443274330590)中将这一变化描述为从分配单个任务转向为智能体设定持续性目标。他表示，团队已经利用 Devin Bots 将数周的研究压缩到了几天之内。

该公司分享了一个让 Android 应用与 iOS 版本保持同步的例子。随着新功能不断添加到 iOS 端，Devin Bot 可以自动分配相应的 Android 开发工作，而无需工程师为每次更新手动创建工单。

这一理念建立在[充当团队成员的编程智能体](https://thenewstack.io/ai-coding-agents-level-up-from-helpers-to-team-players/)的趋势之上。而 Devin Bots 更进一步，让智能体负责协调各项工作。

## 一款几乎无人监督的 Android 应用

当该公司着手开发 Devin 的 Android 版本时，手头并没有专门的 Android 工程师。相反，公司在 9 月 28 日将该项目分配给了一个 Devin Bot，并由它来协调编程工作。

Cognition 表示，在接下来的 44 天里，该 Bot 合并了 1,134 个拉取请求，编写了 344,651 行 Kotlin 代码，并关闭了 1,217 个工单。它还运行了 2,841 次截图测试。在此期间，负责监督该项目的工程师共发送了 183 条消息，其中有 22 天一条消息都没有发。

在其[文章](https://devin.ai/blog/introducing-devin-bots#1-building-devins-android-app)中，Cognition 解释说，该 Bot 会创建工单并将其分配给单个 Devin 会话，一旦变更通过持续集成和 Devin Review，便将其合并。团队可以通过每日包含录屏的 Slack 更新来跟进进度。这款 Android 应用目前已在 Google Play 上开启公开测试，不过在功能赶上 iOS 版本之前仍需完善。

Cognition 的 [Layout Bot](https://devin.ai/blog/introducing-devin-bots#2-keeping-the-devin-app-from-jumping) 每三小时检查一次公司网页应用的视觉错误，重新构建最新的生产代码，并在不同的加载条件下测试界面。据 Cognition 称，工程师在三周内合并了它提交的 159 项修复，使布局延迟降低了 70%。

> Cognition 表示，该工作室的每周拉取请求产出从约 50 个跃升至 1,900 个。

一家[手机游戏工作室](https://devin.ai/blog/introducing-devin-bots#3-running-a-game-studio-247)也拥有大约 20 个向另一个名为 Super Jenny 的智能体汇报的机器人。Super Jenny 每天四次将决策事项提交给人类操作员。Cognition 表示，该工作室的每周拉取请求产出从约 50 个跃升至 1,900 个。

## 监督薄弱之处

多个编程智能体在同一个项目上工作时，可能会引入相互冲突的依赖项或影响其他智能体工作的错误。Cognition 尚未解释 Devin Bots 如何处理这些冲突。

> 需要审批的任务会进入“Needs You”收件箱，等待工程师审核。

开发者可以在将项目分配给 Bot 之前，保护特定的 CI 检查并设置计算支出上限。需要审批的任务会进入“Needs You”收件箱，等待工程师审核。该公司尚未披露负责监督的 Bot 如何决定代码何时可以合并，或者在反复失败时何时需要人类介入。

当智能体为自己的实现编写测试时，代码验证仍然是另一个令人担忧的问题。智能体生成的拉取请求已经给[传统代码审查流程](https://thenewstack.io/ai-code-review-pipelines/)带来了压力，一些团队正在开发[独立验证循环](https://thenewstack.io/ai-coding-verification-loops/)，以捕捉原编程智能体可能遗漏的错误。

*The New Stack 已向 Cognition 询问更多关于 Devin Bots 如何协调并行智能体、评估已完成工作以及决定何时需要人类介入的信息。*

Cognition 尚未披露工程师花了多少时间来审查这些 Bot 的拉取请求或修复失败的实现。

本文[《工程师 44 天里有 22 天没给 AI 发消息，它照样做出了一款 Android 应用》](https://thenewstack.io/cognition-devin-bots-management/)首发于 [The New Stack](https://thenewstack.io)。