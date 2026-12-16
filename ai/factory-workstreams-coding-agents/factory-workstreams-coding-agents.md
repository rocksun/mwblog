<!--
title: Factory的移动应用没有人类所有者，由AI智能体舰队全权运营
cover: https://cdn.thenewstack.io/media/2026/12/259425d5-getty-images-0gfedlukaji-unsplash-1-1024x576.jpg
summary: Factory推出了全新Workstreams模型，利用基于目标的编排器协调整个工程团队中的编码智能体舰队。其移动应用已实现100%由智能体自主创建和审查PR，无需人类维护，展现了企业级软件开发的新模式。
-->

Factory推出了全新Workstreams模型，利用基于目标的编排器协调整个工程团队中的编码智能体舰队。其移动应用已实现100%由智能体自主创建和审查PR，无需人类维护，展现了企业级软件开发的新模式。

> 译自：[Factory’s mobile app has no human owner](https://thenewstack.io/factory-workstreams-coding-agents/)
> 
> 作者：Amanda Caswell

**Factory 正在推出 Workstreams，这是其在 1 月份发布的单次任务 (Missions) 模型的继承者。** 这种持久的、与模型无关的框架使用基于目标的编排器来协调整个工程组织中的编码智能体舰队，让他们能够共享内存并在多个服务和后端之间运行。

> “当今的大多数编码智能体都是围绕一个开发者配合一个智能体构建的。这对于个人生产力来说非常棒，但这不是大型企业构建软件的方式。”

“当今的大多数编码智能体都是围绕一个开发者配合一个智能体构建的。这对于个人生产力来说非常棒，但这不是大型企业构建软件的方式，”Factory 的 CTO 兼联合创始人 [Eno Reyes](https://www.linkedin.com/in/enoreyes/) 告诉 *The New Stack*。

一些企业试图通过[自己拥有框架层](https://thenewstack.io/enterprise-ai-agent-harness/)而不是模型来解决这个问题。Factory 已经在使用 Workstreams 来维护自己的软件，包括其移动应用程序和[底层智能体框架](https://thenewstack.io/nvidia-droid-harness-nemotron/)。

Reyes 告诉 *The New Stack*：“我们的移动应用程序没有人类所有者（100% 的 PR 都是由单一 Workstreams 中的智能体舰队创建和审查的），我们的框架完全由 Workstreams 维护，这些 Workstreams 会提出修复建议并在通过团队检查时自动合并它们。”

Workstreams 也正在 T-Mobile 使用，而 Factory 更广泛的客户群包括 Adyen、RBC、Blackstone 和 Nvidia。

## 编排器如何协调智能体

Factory 的编排器没有遵循预定的协调结构，而是决定如何在执行期间分配任务。

> “基于目标的 orchestrator 会在进行过程中设计协调，有点像 CEO，并与各个智能体一起商讨如何拆分和合并工作。”

“基于目标的 orchestrator 会在进行过程中设计协调，有点像 CEO，并与各个智能体一起商讨如何拆分和合并工作，”Reyes 告诉 *The New Stack*。

该架构类似于[竞争对手工具采用的协调者-工作者模式](https://thenewstack.io/cursor-google-multiplayer-swarm/)，其中一个智能体管理更广泛的目标，同时将任务委派给其他智能体。

编排器可以直接在少数智能体之间分配工作，但依靠 Git 来协调更大的舰队。每个智能体在 Workstream 持续期间保留对特定区域的所有权，并解决由其自己的 PR 引起的合并冲突。

“智能体不会继承彼此的对话。他们在工作时压缩自己的上下文，并将计划、笔记和发现写入每个智能体都能读取的共享文件夹，因此当工作转移到新智能体或不同模型时，上下文就已经存在了，”Reyes 告诉 *The New Stack*。

该公司尚未详细说明活动执行状态如何在智能体运行时之间传输，或者智能体如何在共享内存中协调矛盾的信息。

建立在 Workstreams 上的首批应用之一是漏洞修复系统，该系统每小时轮询一次组织现有的安全扫描程序，并指派单独的智能体来调查新发现的漏洞。

智能体评估漏洞是否影响生产软件，提交经过测试的修复程序以供人工批准，如果后续扫描再次检测到漏洞，则恢复修复。

“正常的自动化会盲目触发然后走开，”Reyes 在谈到可能忽略固定版本和下游构建兼容性的依赖项更新机器人时告诉 *The New Stack*。

## 按结果分配 Token

Factory 现在超过 60% 的 Token 是按结果分配的，高于 9 月份的零。管理员可以跨工程团队设置每月使用限制，并根据每个团队的结果调整预算。

Reyes 告诉 *The New Stack*：“一个有趣的数据点是，在推理上花费更多的团队不一定能获得更好的结果。”

该公司最近发布的[企业智能指数](https://factory.com/enterprise-intelligence-index)发现，从低推理工作量开始，仅在测试失败时升级，比在模型的最高评分推理设置下运行两次尝试消耗的积分少 26% 到 47%，这强化了其他评估关于[推理工作量与每个任务成本](https://thenewstack.io/astra-reasoning-effort-cost/)之间关系的发现。

Factory 尚未透露随着舰队规模扩大，编排器会消耗多少额外的推理。

## Git 协调失效的地方

修改单独文件的智能体可能会引入不兼容的更改，而不会触发合并冲突，特别是当它们的任务涉及相互依赖的服务或共享依赖项时。

> “通过 Workstreams，每个修复都会经过与人编写的任何更改相同的必需检查。如果它未通过检查或与另一个修复冲突，它就会返回给打开它的智能体，直到它变绿。”

Reyes 告诉 *The New Stack*：“通过 Workstreams，每个修复都会经过与人编写的任何更改相同的必需检查。如果它未通过检查或与另一个修复冲突，它就会返回给打开它的智能体，直到它变绿。”

随着 Workstreams 的规模扩大，其可靠性将部分取决于组织现有的测试基础设施以及编排器如何有效管理并发分配之间的依赖关系。Factory 尚未发布建立该架构实际限制的性能数据。