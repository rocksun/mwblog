<!--
title: 从会话到智能体：AWS Kiro Crew 如何实现团队化升级
cover: https://cdn.thenewstack.io/media/2026/11/acd32442-aws_reinvent_2026_005-1024x683.jpg
summary: AWS 在 re:Invent 大会上推出共享 Kiro Crew，打破了以往单人使用的局限，让整个团队能够共享 AI 智能体、统一记忆和权限管理，标志着 AI 编程从个人会话走向了高效的团队协作。
-->

AWS 在 re:Invent 大会上推出共享 Kiro Crew，打破了以往单人使用的局限，让整个团队能够共享 AI 智能体、统一记忆和权限管理，标志着 AI 编程从个人会话走向了高效的团队协作。

> 译自：[From sessions to bots](https://thenewstack.io/aws-kiro-crew-shared-teams/)
> 
> 作者：Frederic Lardinois

AWS 的 [Kiro Crew](https://kiro.dev/crew/) 已经允许开发者将工作分配给一组 AI 编码智能体。但直到现在，它还一直是一个单人工具——并且单个开发者的 crew 所学到的知识也仅限于该开发者个人。

周一，在拉斯维加斯举行的 AWS 年度 [re:Invent](https://aws.amazon.com/events/reinvent/) 大会的首日，AWS 推出了共享版 Kiro Crew（shared Kiro Crew），允许整个团队（人类）与同一组智能体共同工作。

每个共享 crew 都拥有自己的身份、权限以及推理预算。当某个开发者对其进行纠正时，该知识就会成为共享记忆和技能集的一部分，团队中的所有人都可以随后使用。

除了推出共享 crew 之外，AWS 还在周一正式推出了两个相关功能。Kiro 的记忆现在可以在其所有应用程序之间同步，并且一套新的企业控制功能允许管理员为其组织中的每个智能体创建策略，并将使用数据转发到现有的可观测性工具中。

![](https://cdn.thenewstack.io/media/2026/11/57142490-kiro_crews_shared-1024x513.png)

图片来源：AWS。

AWS 最初于 8 月 4 日[开源了 Kiro Crew](https://github.com/kirodotdev/KiroCrew)，大约在其首次推出其规范驱动的开发环境 [Kiro](https://thenewstack.io/kiro-is-awss-specs-centric-answer-to-windsurf-and-cursor/) 一年后。

Kiro Crew 实际上最初是作为三名亚马逊工程师的业余项目 MeshClaw 启动的，AWS 表示，在公开发布之前，已有超过 3,900 名亚马逊员工采用了它。11 月初，该公司添加了 [Kiro 机器人](https://thenewstack.io/kiro-bots-agent-memory/)，它们是具有自己记忆、能够管理自己的工作进程会话的长效智能体。

最近，它添加了一种[指挥官模式（conductor mode）](https://kiro.dev/changelog/crew/0-13/)，可将一次性请求拆分到并行的智能体会话中。

## 从会话到智能体

AWS 智能体 AI 资深首席工程师 David Yanacek 表示，开发者过去常常像海军舰艇上的执行官（XO），亲手管理每一个智能体会话，通常在一堆 tmux 窗口中进行。

他告诉 *The New Stack*：“现在人们开始更多地扮演指挥官的角色，他们拥有所有这些执行官。这些机器人有点像是执行官，它们在管理子会话。”

## 为什么单人智能体容易陷入停滞

在谈到 Kiro Crew 如何在亚马逊内部传播时，Yanacek 表示：“我们发现，人们在以团队形式这样做，但随后他们可能会踩到彼此的脚。他们并没有利用那些已经在自己的本地实例中自动学到的东西。”

例如，一个通过重试或修补不稳定的集成测试来保持团队 CI/CD 流水线畅通的机器人，只有在设置它的开发者的凭据保持有效的情况下才能运行。

Yanacek 表示，在他的 20 多年职业生涯中，保持流水线的运转“一直是一场挣扎”。有了共享 crew，团队“不必提前商量，‘嘿，我们今晚由谁来让它运行？’”。

## 共享 crew 是如何工作的

在其核心，共享 crew 是一个在机器身份下运行的 Kiro Crew 实例，而不是在单个开发者的帐户下运行。它的合并请求（PR）会显示在 GitHub 中的 crew 名称下，任何团队成员都可以与它聊天并为其分配工作。

Yanacek 表示，它还会记录是谁要求了什么，以便团队能够“追溯它为什么要这样做”。

AWS 表示，新队友无法扩大 crew 的权限，仓库审批规则仍然适用，并且最终合并决策仍由人类做出。

团队可以为 crew 指派长期任务（例如审查所有传入的合并请求或分类客户功能请求），然后这些任务将按照计划运行，或者在任何事件（例如新打开的合并请求）触发它们时运行。

Yanacek 在谈到 crew 的共享记忆时表示：“每当你引导它、告诉它你想让它做什么，或者每当它做任何事情时，它都在那里记忆和发展其技能。”

加入共享 crew 的工作方式与当今连接远程 crew 的方式相同，通过 Kiro Crew 应用左上角的选择器。队友可以看到其他人何时在打字，就像 Google Docs 那样，这样他们就不会最终给 crew 下达两次相同的指令。

Yanacek 说：“从用户体验的角度来看，这实际上是一个相当简单的演变。你不需要学习全新的东西。”

## 记忆与治理

Kiro Crew 过去保持着自己的记忆，而 IDE 和 CLI 则将它们的记忆保存在单台机器上。

AWS 表示，无论开发者是在 IDE、CLI、网页或移动应用还是 Kiro Crew 中工作，记忆现在都会伴随着他们。开发者还可以引入他们现有的 Claude Code 和 Codex 记忆。

值得注意的是，Kiro Crew 中的个人记忆始终与共享 crew 的团队记忆保持分离。

对于企业而言，AWS 正在推出 Kiro 治理语言（Kiro Governance Language）。管理员可以使用它通过代码在组织级别或针对单个团队和用户，在 Kiro 的 IDE、CLI 和 Web 应用以及 Kiro Crew 中定义允许智能体使用哪些模型、工具和[模型上下文协议（MCP）](https://thenewstack.io/one-year-of-mcp-looking-back-and-forward/)服务器。AWS 在本月初[预览了这些控制功能](https://kiro.dev/changelog/general/enterprise-management-preview/)。

使用情况和成本数据可以以 [OpenTelemetry](https://opentelemetry.io/) 格式流式传输（剔除了任何提示词、模型响应或代码），发送到许多团队已经在使用的 Grafana Cloud 和 Jellyfish 等工具中。

曾在 AWS 自己的某个中央平台团队工作过的 Yanacek 表示，这些团队将从这些数据中获益最多。

他说：“作为中央团队，利用这些追踪数据，你可以真正做到深入基层，去了解智能体在使用这个工具时在哪里遇到了绊脚石，因为这样我可以抚平那些粗糙的边缘。”

Yanacek 表示，想要采取更保守方法的管理员也可以禁用 Kiro 的 YOLO 模式（该模式完全跳过审批），或者要求开发者使用 Kiro 的[自动审批器（automatic approver）](https://kiro.dev/blog/introducing-approve-for-me/)。

## 工作区，而非聊天室

值得注意的是，许多供应商已经将他们的智能体放入团队聊天频道中，而像 [Block 的 Buzz](https://thenewstack.io/block-buzz-agent-workspace) 这样新项目正在研究专门用于智能体与人类沟通的聊天工具会是什么样子。

Yanacek 认同智能体需要在开发者身处的所有地方（包括移动应用、Slack 和 GitHub 合并请求）都触手可及，但他认为生产力的提升并非来源于此。

他说：“但我发现我获得的真正生产力提升来自于拥有一个工作区，一个能让我可视化并与智能体输出进行交互的界面。”

他说，现在 IDE“如果确实需要放大查看某些内容时，可能就像是一个视图”。

## 代码审查仍然是瓶颈

个别开发者通过并行运行智能体可以获得极大的速度提升，但 Yanacek 表示，“为了让团队也能获得这种提速，他们必须退后一步，真正思考他们作为一个团队是如何运作的。”

例如，通过共享 crew，团队可以通过设置一个审查机器人来标准化其智能体的工作方式，该机器人检查每个开发者由智能体编写的代码，并将反馈发送回编码智能体，后者不断迭代直到审查员满意为止。Yanacek 表示，审查机器人刻意作为具有自身上下文和记忆的独立智能体运行，以保持其公正性。

AWS 将这种做法称之为[“前沿工程”（frontier engineering）](https://kiro.dev/topics/frontier-engineering/)，并发表了一份关于它的 10 项原则宣言。人类代码审查仍然是大多数团队的瓶颈，Yanacek 表示，最成功的团队会深思熟虑地规划人类实际需要介入查看的位置。

当他最终自己审查某些东西时，他说，除非他在偷懒，否则他还会更新团队的技能、引导文件或审查机器人的配置。

他说：“你将给予智能体的每一条反馈和引导都视为一个缺陷，不是智能体的缺陷，而是我们喂给智能体的配置的缺陷。”

对于最重要的架构规则（例如代码库的哪些层允许互相通信），他建议将其转换为 linting 规则。

他说：“这是一个确定性的检查，它不会让其继续下去，并伴随着引导，说明除非获得人类批准，否则绝不更改这些确定性的规则。”

他警告说，如果没有这种纪律，团队将面临产出“无法维护的垃圾代码（slop）”的风险。