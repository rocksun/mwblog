<!--
title: 从一个通用Source智能体开始
cover: https://cdn.thenewstack.io/media/2026/12/1dfe79c9-allison-saeng-jkwhdrel5yo-unsplash-1024x717.jpg
summary: 本文介绍了Webflow如何在Source平台中从单一通用智能体演进为多智能体系统。文章重点探讨了专用智能体（如View Builder）的设计、工作任务交接的挑战、工具调用模式、以及如何通过指令优化和测试提升智能体的执行效率和准确性。
-->

本文介绍了Webflow如何在Source平台中从单一通用智能体演进为多智能体系统。文章重点探讨了专用智能体（如View Builder）的设计、工作任务交接的挑战、工具调用模式、以及如何通过指令优化和测试提升智能体的执行效率和准确性。

> 译自：[Starting with one general-purpose Source agent](https://thenewstack.io/webflow-multi-agent-system/)
> 
> 作者：Yan Xie

当一个智能体将工作交接给另一个智能体时，任务可能会被向下传递，而用户的决定则会被遗漏。这种情况很容易被忽视，因为接收任务的智能体可以完全按照其简报执行，并产生看起来正确的结果。

我们在 [Source by Webflow](https://webflow.com/source) 中遇到了这个问题，这是一个供营销团队和AI智能体共同构建、管理和优化网站的平台。Source使用视图（Views）来展示和处理网站的数据：内置的CMS视图让团队能够浏览和编辑网站内容，团队还可以创建自定义视图，例如营销活动仪表板或审批队列。

![Screenshot of the CMS View in Source.](https://cdn.thenewstack.io/media/2026/12/e60bf2aa-image-1024x671.png)

*图 1. CMS 视图内置于 Source 中。*

假设你要求Source创建一个自定义视图：“按页面展示我们的资产，并将该视图保持为草稿。” 与你对话的 *Source Lead 智能体* *将任务交接给了 View Builder（一个专门的智能体）。它将 View Builder 作为工具调用并传递了一份简报。如果简报中写着“按页面展示资产”，但漏掉了“将视图保持为草稿”，View Builder 就会正确地对所有资产进行分组，并在你准备好之前将视图共享出去。工作是正确的，但结果却不是。*

> “当一个智能体将工作交接给另一个智能体时，任务可能会被向下传递，而用户的决定则会被遗漏。”

这种失败展示了交接的必要条件。一个专门的智能体需要一份包含用户决策的简报、一个能用自身工具完成的任务，以及一个我们可以通过用户相同路径进行验证的结果。在这篇文章中，我们以 View Builder 为例来展示实践中的 [智能体即工具模式](https://developers.openai.com/api/docs/guides/agents/orchestration)。我们将探讨我们是如何构建交接的、什么地方出了问题，以及我们如何决定何时值得添加另一个专门的智能体。

## 从一个通用Source智能体开始

在 Source 的第一个版本中，Source Lead 智能体负责处理对话并构建视图。它必须查找数据、选择布局、生成视图并检查其渲染是否正确。

然而，随着工具目录的增长，上下文也在增加。因此，我们按需让这七个视图构建工具变为可发现的，以便 Source Lead 智能体在单个桌面配置中根据需要加载它们，这使初始上下文大小从大约 28.7k Token 降低到 5.9k Token。

工具发现改变了 Source Lead 智能体加载工具的时间和方式。然而，一旦智能体开始构建视图，它仍然必须做出关于构建的每一个决定。随着工具目录的增长，模型准确率下降了。这促使我们加速 [为自定义视图构建专门的智能体](https://thenewstack.io/in-2026-ai-is-merging-with-platform-engineering-are-you-ready/)。

## Source的专用智能体方法

我们对 Source 的重大押注之一是 [多智能体设计](https://thenewstack.io/the-next-era-of-ai-from-single-user-to-team-collaboration/)。专业化为每个智能体提供了专注的上下文，因此不相关工作的指令和工具不会拖累它。专门的智能体也更容易进行独立测试和评估。它们可以使用比主智能体更适合其用例的不同模型。

在这种设计中，Source Lead 智能体仍然拥有对话的主导权。它向专门的智能体提供简报，专门的智能体使用其自身的上下文和工具完成工作并返回结果。凭借更小的工具集，Source Lead 智能体可以更加准确。

专门的智能体可以在以下四种情况下提供帮助：

* **不同的权限或上下文。** 工作需要 Source Lead 智能体不应具备的访问权限。
* **并行工作。** 独立的研究可以同时运行。
* **更小的模型。** 更便宜的模型可以处理该工作。
* **独立发布。** 团队出于多种原因需要自行发布智能体。

专门的智能体也伴随着成本。单独的运行会增加模型调用，并可能增加延迟。为了让这笔成本物有所值，Source Lead 智能体必须传递用户做出的所有决定。如果它遗漏了“排除已归档页面”，专门的智能体就会做出错误的选择。视图可以在没有错误的情况下渲染，但仍然显示用户不希望看到的信息。

> “如果 Source Lead 智能体在工作过程中必须不断转达用户的决定，交接的成本可能会超过单独上下文所节省的成本。”

在我们将工作拆分之前，我们问两个问题。**专门的智能体能用简报和它的工具完成工作吗？我们能验证返回的内容吗？** 如果 Source Lead 智能体在工作过程中必须不断转达用户的决定，交接的成本可能会超过单独上下文所节省的成本。

## 发布View Builder

当用户要求 Source “按页面展示我们的资产，并将视图保持为草稿”时，Source Lead 智能体阐明“按页面”的含义并传递任何先前的用户上下文。View Builder 检查数据、选择布局、构建草稿视图，并修复验证捕获的任何问题。它作为扩展发布，因此 Webflow 可以更改智能体构建视图的方式，而无需更改 Source Lead 智能体。

不幸的是，当我们把 View Builder 添加到 Source 中时，有两件事坏了。

* **Source Lead 智能体继续自己构建视图。** View Builder 对 Source Lead 智能体是可用的，但 Source Lead 智能体自身的指令有时仍然试图自己构建视图。更好的指令和护栏有助于解决这个问题 —— 同时确保没有视图构建工具可供 Source Lead 智能体使用也很重要！
* **失败的构建可能会变成网站页面。** 如果 View Builder 失败或被中断，Source Lead 智能体有时会尝试通过在用户的网站上构建一个页面作为后备来完成请求。用户要求的是 Source 内部的视图，而不是网站页面。Source 现在在同一轮对话中阻止该后备。Source Lead 智能体现在可以重试 View Builder 或告诉用户哪里出了问题。

我们用评测（evals）来测试整个流程。每天晚上，我们运行一个评测，向测试工作区中带有夹具数据的 Source Lead 智能体发送请求。该评测遵循通往 View Builder 的交接，检查视图是否渲染，并点击视图的控件以检查它们是否工作。我们添加这个是因为我们之前的评测分别测试了 Source Lead 智能体和 View Builder，它们之间交接的破坏可以通过这两项测试。

我们还想知道委托是否胜过没有专门智能体的单个智能体。我们在相同的请求和夹具上运行这两种设置，尽可能使用相同的模型，并在多次运行中比较质量、延迟和成本。

## 专用智能体需要了解的内容

Source Lead 智能体通过一个工具 `call_agent` 进行委托。每次调用都会命名专门的智能体并为其提供一份简报。Source Lead 智能体还可以通过传递其 `skill://` 地址来分享其自身运行中的技能。专门的智能体直接读取相同的 skills，从而保持简报的小巧。

专门的智能体从其自身的指令、工具、skills、简报以及调用中共享的任何 skills 开始。它无法访问对话历史记录。在单轮对话中的第一次交接之前，Source Lead 智能体读取一个简短的平台 skill，告诉它要向下传递什么：目标、用户的请求和发布意图、在哪里可以找到数据、Source Lead 智能体已经学到的内容、任何约束或假设，以及要报告的内容。

以用户请求为例：“按页面展示我们的资产，并将此视图保持为草稿。” View Builder 必须推断“按页面”的含义。现在给它一份更具体的简报：“在每个使用它们的已发布页面下对资产进行分组，并标记其页面未知的资产。” View Builder 可以在渲染的视图中检查该结果。两次调用使用相同的工具。简报决定了 View Builder 需要推断多少。

在发布扩展时，这种差距更加重要。今天，View Builder 从简报中获取其发布指令。如果用户要求将视图保持为草稿，而简报漏掉了该决定，View Builder 仍然可以发布包含它的扩展，使 Source 中的其他人也能使用该视图。在运行时强制执行用户的发布选择是正在进行的工作。

一些规则支配着什么进入调用以及工作恢复或失败时会发生什么。

* **将机密排除在简报之外。** 提示词随调用一起记录，因此 Source Lead 智能体省去了 API 密钥和其他 Token。
* **通过委托 ID 恢复。** 专门的智能体可以使用它已经收集的上下文从中断的地方继续。每次调用时都会再次检查访问权限。如果工作涉及编辑现有草稿，简报必须对其进行命名。委托 ID 跟踪此上下文。
* **报告部分工作。** 如果运行失败，专门的智能体报告它留下了什么以及是否重试。如果视图已经上线，Source Lead 智能体会跳过重建。

![Animated flow diagram showing how a  request moves between user, Source lead agent, and View Builder.](https://cdn.thenewstack.io/media/2026/12/22d6a6f5-image2.gif)

*图 2. 请求如何在用户、Source Lead 智能体和 View Builder 之间移动。*

运行时调度每次调用并强制执行专门的 [智能体工具权限](https://thenewstack.io/webflow-agent-code-review/)。如果一个专门的智能体需要来自另一个智能体的帮助，请求将通过 Source Lead 智能体返回。每个新的专门智能体通过 Source Lead 智能体获得一条路由，并且 Source Lead 智能体可以在安装在该工作区的专门智能体中进行选择。这很重要，因为扩展是按工作区安装的，因此一个工作区中可用的智能体可能与另一个工作区中的智能体不同。

## Source如何决定专用智能体能做什么

当你安装 View Builder 扩展时，Source 会读取其清单（manifest）。该文件告诉 Source Lead 智能体如何将工作路由到 View Builder 以及该智能体被允许做什么。每个允许的操作（例如编写视图草稿）都是一项 *能力（capability）*。清单单独声明了网络访问权限。View Builder 扩展没有请求它。

以下是 View Builder 清单的缩减摘录。完整的清单列出了其他能力并包括完整的工具描述。

```

{
  "manifestVersion": 2,
  "packageType": "extension",
  "id": "view-builder",
  "network": { "access": "none" },
  "contributes": {
    "agents": [{
      "id": "view-builder",
      "description": "Creates a new in-app Source View from the project's local files. Not for building the site's pages or routes",
      "delegationNotes": "It cannot see this chat: put the whole brief in the prompt. One call builds one View.",
      "capabilities": [
        "viewDraft.scaffold", "viewDraft.writeFiles", "viewDraft.validate",
        "viewDraft.publishNew", "viewDraft.openExisting", "viewDraft.publishUpdate"
      ],
      "tools": ["read", "list", "glob", "grep", "search_skills"],
      "skills": ["skills/build-source-view"]
    }]
  }
}

```

**路由。** 当用户要求 Source 构建或编辑视图时，Source Lead 智能体使用描述来决定是否调用 View Builder。`delegationNotes` 帮助它为该工作编写简报：在哪里找到数据、视图应该是只读的还是可编辑的，以及要更新哪个视图。智能体运行时处理工作的运行方式。

**权限。** 在 View Builder 获得该调用时，Source 已经确定了它可以做什么。在安装时，Source 要求用户或管理员批准扩展声明的能力，并在授予它们之前对照固定的摘要检查扩展。View Builder 被允许使用读取和搜索工具以及用于更改视图的范围权限。其清单声明没有网络访问权限。如果清单、提示词或主 skill 发生更改，Source 需要在更新摘要和准入扩展之前进行另一次审查。

**写入和发布。** 新视图作为当前项目中扩展内部的草稿开始。View Builder 可以写入该草稿，而诸如依赖项锁定文件和网站路由之类的项目文件则保留在其写入范围之外。Source 处理扩展的发布，这使得使用 Source 的其他人可以使用该视图。如果项目的信任策略需要批准，Source 会保留草稿直到有人批准它。

## 智能体如何并行编辑同一个项目

View Builder 的两次运行可以编辑不同的草稿，但仍然必须互相等待。我们的工具在整个项目中一次发出一次写入，即使运行触及不同的文件。

我们将该限制移动到了正在更改的文件或草稿上。两次运行现在可以并行编辑单独的草稿。如果它们都需要写入同一个文件，其中一个会等待另一个完成。更改项目文件的每个工具都必须保护它写入的资源。Source 的运行时检查它暴露给智能体的每个写入工具是否具有用于保留其更改的资源的规则。当我们添加新的写入工具时，测试会捕获缺失的规则。

![Infographic showing how two View Builder agent instances share a project.](https://cdn.thenewstack.io/media/2026/12/8ff25874-image-1024x627.png)

*Figure 3. 两个 View Builder 智能体实例如何共享一个项目。*

假设两次 View Builder 运行在单独的草稿上开始，后来需要编辑同一个视图文件。第一次运行写入其更改，而第二次运行等待文件预留。当第二次运行轮到它时，它可能仍然在使用第一次写入之前读取的副本。如果它用那个较旧的副本替换整个文件，它可能会擦除第一次运行的更改。预留控制着谁可以写入以及何时写入。每次运行正在使用的版本是一个单独的问题。

我们尝试在每次整文件替换之前要求重新读取。这阻止了合法的写入，所以我们移除了该要求。通过有针对性的编辑，第二次运行仅更改它期望找到的文本。不相关的更改保持在原地，如果期望的文本发生了变化，编辑就会失败。Source 还可以在需要发布时拒绝陈旧的草稿。

## 我们如何让View Builder变得更快

单独运行 View Builder 为我们提供了构建的跟踪。在一次缓慢的按页面资产运行中，它重复了搜索，一次阅读构建指南的几个部分，检查它已经拥有的组件名称，并生成了一个长的视图文件。

> “在切换到更快的模型或添加并行性之前，我们查看智能体在每一轮中所做的工作以及它可以优化或跳过哪些轮次。”

我们更新了它的指令，要求它一遍读完指南，限制创建草稿前的搜索，重用来自早期工具调用的组件信息，并保持实现的小巧。两次运行都使用了相同的验证和发布步骤。

| **相同的请求和项目** | **之前** | **之后** |
| --- | --- | --- |
| 构建时间 | 大约 14 分钟 | 5.1 分钟 |
| 模型轮次 | 48 | 16 |
| 输出 Token | 59,670 | 19,284 |

在我们探索专门的智能体设计时，跟踪和评测至关重要。它们为我们提供了一个起点并提供了可重复的测量。在切换到更快的模型或添加并行性之前，我们查看智能体在每一轮中所做的工作以及它可以优化或跳过哪些轮次。

## 下一步

View Builder 现在是 Source 中的几个专门智能体之一，我们开始时提出的问题适用于每一个智能体。这个智能体可以拥有什么工作，它需要什么来完成该工作，以及我们如何验证结果？

我们的夜间评测已经涵盖了整个 View Builder 流程。单独对交接进行评分将帮助我们找出失败是来自路由、简报中缺少用户决策还是构建本身。

我们从一个智能体转向多个专门智能体的过程还没有结束，但各个部分已经到位。我们的测试、跟踪和评测指导着每一项更改，它们现在为用户提供了一种更快、更可靠的方式来驱动 Source。我们期望用户向 Source 提示需要多个智能体并跨越多个会话的请求。我们还希望用户能够看到发生了什么变化、决定什么上线并在需要时撤消它。

注册 [Source Research Preview](https://webflow.com/source#join) 以试用 Source 并帮助塑造我们接下来要构建的内容。关注 [Source Notes](https://webflow.com/blog/source-notes)（我们持续的产品更新系列），或者在 [View Source](https://webflow.com/source/livestreams) 上观看我们的现场构建。