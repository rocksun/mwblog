<!--
title: 一套开发者可赖以构建的技术基准
cover: https://cdn.thenewstack.io/media/2026/11/86d487dd-thumbnail-21-1024x576.png
summary: Angie Jones结合Block与Goose项目实践，探讨了开发者如何依托MCP等标准构建智能体，以及新老工程师在AI时代的协作与代码审查之道。
-->

Angie Jones结合Block与Goose项目实践，探讨了开发者如何依托MCP等标准构建智能体，以及新老工程师在AI时代的协作与代码审查之道。

> 译自：[A baseline developers can use to build](https://thenewstack.io/junior-developers-ai-agents-block/)
> 
> 作者：Chris J. Preimesberger

**就在几年前，这样的场景还令人难以想象**：在 [Block](https://block.xyz/)，一位首席开发者曾交给 10 名新员工一个他们从未见过的代码库，并赋予他们使用 AI 智能体的权限，要求他们在一天半内解决客户亲自提出的问题。那天是他们入职的第一天，但他们全部交付了成果。

对于那些想知道初级开发者该如何定位的团队来说，这个实验引出了一个问题：经验丰富的工程师能从他们身上学到什么？

视频

“这就像坐过山车一样，”曾任首席开发者、现任[智能体 AI 基金会](https://aaif.io/)副总裁的 [Angie Jones](https://linkedin.com/in/angiejones) 上个月在圣何塞举办的 [AGNTCon + MCPCon 北美大会](https://events.linuxfoundation.org/agntcon-mcpcon-north-america/)上向 *The New Stack* 的 Frederic Lardinois 说道。他们的对话揭示了一种许多人都熟悉的紧张感：刚学会一种新的编程工作流，等到下一个模型发布时，它就已经过时了。

Jones 曾在 Block 主导 AI 赋能工作，并协助维护[开源编程智能体 Goose](https://goose-docs.ai/)。基于这两段经历，她区分了“学会与智能体协作”和“学会构建他人可以信赖的智能体”。

## 开发者可赖以构建的技术基准

Jones 教授如何使用[模型上下文协议 (MCP)](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) 将智能体连接到应用程序，并以 [Agent2Agent (A2A)](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/) 作为智能体之间协同标准的示例。当多家公司就如何解决常见难题达成一致时，随着工具的不断演进，开发者便拥有了可以围绕其进行构建的接口。

“你可以押注于此，然后说：‘我现在就可以在此基础上进行构建了。’”Jones 对 *TNS* 说道。

但这依然留下了大量的工程工作要做。构建智能体的开发者需要理解让智能体选择行动、检查结果并决定下一步操作的循环机制。必须有人来决定在何处限制这一循环，以及智能体对客户数据应拥有何种访问权限。

该基金会的 [MCP 助理认证](https://training.linuxfoundation.org/certification/model-context-protocol-associate-mcpa/)让开发者能够证明自己对 MCP 的理解。与此同时，其工作组致力于解决智能体进入日常使用后浮现出的问题，包括身份认证、可靠性、安全性和治理。

在 Block，Jones 推动 AI 落地的方式是让一小群工程师改进开发环境，使其更便于智能体使用。将这些工作融入系统意味着，开发者只需将智能体指向一个代码仓库，就能受益于该团队积累的经验——哪怕他们错过了上周的提示词课程。

## 谁来决定发布什么？

Goose 提供了一个维护者的视角。编程智能体让人们更容易提出修复方案或新功能，但每一个拉取请求仍然需要有人花时间去审查。该项目转向了“议题优先”（issue-first）的流程，以便贡献者和维护者在任何人生成补丁之前，先就问题和设计达成一致。“让我们先与维护者讨论问题和想要推进的方向，然后再在设计上展开协作，”Jones 说。

> “让我们先与维护者讨论问题和想要推进的方向，然后再在设计上展开协作。”——Angie Jones

Goose 的维护者还使用智能体来分类处理议题、审查传入的代码以及运行安全扫描。那些让发起拉取请求变得容易的工具，同样能帮助维护者管理队列，而议题讨论则为贡献者提供了一个平台，用来解释为什么某项更改属于该项目。

> “新员工可能知道如何让智能体快速运转起来。而经验丰富的审查者则能帮助他们看出哪些更改值得发布。”——Angie Jones

Jones 在工作中看到了初级和高级工程师之间类似的交流。“新员工可能知道如何让智能体快速运转起来。而经验丰富的审查者则能帮助他们看出哪些更改值得发布，”Jones 说。

请前往 [*The New Stack* 的 YouTube 频道](https://www.youtube.com/@TheNewStack)观看[完整采访](https://www.youtube.com/watch?v=N4JL7flTJpU)，了解 Jones 讲述在 Block 的第一天、Goose 从大量 AI 辅助贡献中获得的经验教训，以及为什么构建智能体很快会成为全栈开发者工作的一部分。