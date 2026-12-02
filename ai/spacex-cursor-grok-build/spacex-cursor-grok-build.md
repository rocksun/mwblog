<!--
title: SpaceX将Cursor整合进Grok Build：主打速度与多模型，OpenAI去留成谜
cover: https://cdn.thenewstack.io/media/2026/12/41803776-greg-daines-rgax9iqpwmy-unsplash-1024x725.png
summary: SpaceX宣布将Cursor正式整合至Grok Build品牌下，推出全新的桌面端与TUI终端应用。新版本重构了架构，带来显著的性能提升和多模型支持，但OpenAI模型的去留目前仍不明朗。
-->

SpaceX宣布将Cursor正式整合至Grok Build品牌下，推出全新的桌面端与TUI终端应用。新版本重构了架构，带来显著的性能提升和多模型支持，但OpenAI模型的去留目前仍不明朗。

> 译自：[Two products, one company](https://thenewstack.io/spacex-cursor-grok-build/)
> 
> 作者：Paul Sawers

AI编程领域最著名的玩家之一——Cursor，已不复存在——至少在名义上是这样。

在最近几周有[大量猜测](https://x.com/GrokInsider/status/2123867274058584472)称 Cursor 将被并入 Grok 品牌之后，SpaceX 于周一证实了这一举动，宣布将其两款 AI 编程产品整合到 Grok Build 旗帜下。

Cursor 将成为 Grok Build 桌面应用，而现有的 Grok Build 终端用户界面 (TUI) 将作为其配套产品，结合了 Cursor 的智能体框架和对第三方 AI 模型支持。

对于现有的 Cursor 用户，该公司表示核心体验将保持基本不变，包括集成开发环境 (IDE)、现有的智能体对话以及模型选择。不过，在伴随该消息发布的[博客文章](https://grok.com/news/cursor-is-now-grok-build)中，该公司表示已经从头重写了其[智能体窗口](https://docs.grok.com/build/agents-window/agent/agents-window)，承诺智能体对话之间的切换速度提高十倍，渲染速度提高三倍，并且内存消耗更低。

> “在过去需要几秒钟才能完成的长智能体聊天之间切换，现在感觉就像是瞬间完成。”

“在过去需要几秒钟才能完成的长智能体聊天之间切换，现在感觉就像是瞬间完成，”该公司写道。

SpaceX 还急于向开发者保证，他们*不会*受限于其自己的 Grok 模型，明确宣传对 Anthropic 和 Google 模型以及开源权重替代方案的支持。然而，该公司发布的公告和随附的文档就 Cursor 的长期供应商之一：OpenAI 的模型可用性发出了矛盾的信号。

## 两个产品，一家公司

回顾一下，SpaceX 在 5 月份推出了 [Grok Build](https://github.com/xai-org/grok-build)，随后在 [7 月份将该软件开源](https://thenewstack.io/musk-spacexai-grok-open-source/)，为开发者提供了一个终端编程智能体，足以与 Anthropic 的 Claude Code 和 OpenAI 的 Codex 等产品相媲美。

![Grok Build](https://cdn.thenewstack.io/media/2026/12/da88f27e-grok-build-basic.gif)

*Grok Build*

快进到 8 月份，当时 SpaceX [以 600 亿美元完成了对 Cursor 的收购](https://cursor.com/blog/joining-spacex)，该公司实际上发现自己拥有了两款截然不同的 AI 编程产品——专注于终端的 Grok Build，以及已经从一个 AI 驱动的代码编辑器演变为涵盖桌面、云端和命令行的更广泛开发平台的 Cursor。

事实上，该公司在 10 月份[推出 X 订阅（The X Subscription）](https://thenewstack.io/x-subscription-cursor-pricing/)时，就已经开始在商业上整合其各种产品，该订阅将 Cursor 与 Grok、Grok Bot 和 X Premium 捆绑在一起。此举还改变了使用 Cursor 的经济学，新计划倾向于 Grok 模型，并对来自竞争对手提供商的模型单独收费。

## 引擎盖之下

这两款产品的统一涉及一些重大的架构变更，特别是桌面应用。该公司表示，它已将计算密集型任务转移到专用的工作线程，以保持界面的响应速度，同时消除了智能体窗口对底层 VS Code 架构的依赖。

重新设计的界面最初在公开测试版中提供，它还与浏览器版本的 Grok Build 共享底层架构。

最近几周的其他新增功能包括[多人项目（multiplayer projects）](https://thenewstack.io/cursor-google-multiplayer-swarm/)，使为不同团队成员工作的智能体能够直接协调他们的工作；本地计算机使用，使智能体能够与应用程序交互并测试自己的工作；以及用于围绕相同框架构建智能体的新软件开发工具包 (SDK)。

![Grok Build的终端和桌面界面。](https://cdn.thenewstack.io/media/2026/12/cb6ce408-tui-and-desktop.gif)

*Grok Build的终端和桌面界面。*

在终端方面，Cursor 智能体框架的集成引入了持久化内存、子智能体之间的直接通信以及从 Grok Build 移动应用控制本地运行的编程会话的能力。

该公司还让开发者更容易从竞争对手的终端编程工具切换过来，其中包含导入 Claude Code 配置并在 Grok Build 中恢复先前的 Claude Code 和 OpenAI Codex 会话的命令。

例如，开发者可以使用 `/import-claude` 来传输他们现有的权限、环境变量、MCP 服务器和钩子，而 `/resume-claude` 和 `/resume-codex` 则让他们能够继续在那些工具中开始的编程任务。

## 模型选择：OpenAI 怎么了？

对现有 Cursor 用户而言，也许最重要的是 SpaceX 对模型选择的持续承诺。然而，当该公司在谈论经改进的终端界面中的第三方模型支持时，明确点名了“Anthropic、Google 和开源模型”，但在此上下文中没有具体提及 OpenAI。

OpenAI 的模型也没有出现在伴随公告发布的 Grok Build 模型选择器演示中。

![Grok Build中的第三方模型。](https://cdn.thenewstack.io/media/2026/12/43383b39-modelcoice.gif)

*Grok Build中的第三方模型。*

开发者还可以使用 `/model` 命令直接从改进后的终端界面中选择第三方模型。然而，OpenAI 的模型再次从演示中缺席。

![Grok Build终端界面中的模型选择。](https://cdn.thenewstack.io/media/2026/12/d420f82d-mdoelchoisetui.gif)

*Grok Build终端界面中的模型选择。*

另一方面，[随附的更新日志](https://grok.com/product/build/changelog#v2.0.5)*确实*将 OpenAI 列为支持的模型提供商之一，具体可用性取决于用户的订阅计划。

该公司的文档也发出了一些混合信号。11 月 29 日 Cursor 模型文档的[存档版本](https://web.archive.org/web/20261129072817/https://cursor.com/docs/models-and-pricing)明确将 OpenAI 命名为其支持的模型提供商之一，而[同等的 Grok Build 文档](https://docs.grok.com/build/agents-window/models-and-pricing)使用了几乎相同的措辞，但省略了 OpenAI。

与此同时，尽管 OpenAI 从专用的模型文档中被省略，但它仍然在 [Grok Build](https://grok.com/product/build) 产品页面上被点名。

鉴于自 SpaceX 收购以来 OpenAI 与 Cursor 关系的不确定性，所有这些都特别值得注意。正如 *The New Stack* [在 8 月份报道的那样](https://thenewstack.io/openai-cuts-cursor-spacex/)，OpenAI 在收购 Cursor 不久后宣布打算终止其模型供应协议，理由是担心马斯克旗下的公司此前对服务条款的合规性。

与此同时，Anthropic [一直维持着与 Cursor 的关系](https://thenewstack.io/anthropic-spacex-cursor-compute-openai/)，该公司与 SpaceX 的商业纽带延伸到了价值数十亿美元的计算能力协议。

> Grok Build 对模型选择的承诺，给 AI 领域的巨头之一打上了一个问号。

OpenAI 最初[提议 11 月 12 日](https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/)作为 Cursor 访问其模型的截止日期，不过它随后给予了临时的宽限。一名 Cursor 员工在 [11 月 16 日的论坛帖子](https://forum.cursor.com/t/i-heard-openai-is-about-to-cut-off-gpt-access-for-cursor-is-this-true/169876/58)中指出，访问权限已延长至 11 月 25 日。

随着该截止日期的过去，目前尚不清楚两家公司通过 Grok Build 供应 OpenAI 模型达成什么安排。

在联系 *The New Stack* 时，OpenAI 将我们引导至其先前关于此事的公开声明，没有提供有关该协议状态的最新信息。截至发稿时，SpaceX 尚未回应 The New Stack 的询问。

因此目前看来，Grok Build 对模型选择的承诺，给 AI 领域的巨头之一打上了一个问号。