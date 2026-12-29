<!--
title: 你可以离开 Claude Code，但保留 Anthropic 模型
cover: https://cdn.thenewstack.io/media/2026/12/970aaec5-torn-paper-collage-with-a-cline-logo-1024x576.png
summary: 本文探讨了开发者在面对不断上涨的费用时，如何放弃 Claude Code 却依然保留 Anthropic 模型。文章分析了代码智能体的底层架构，并盘点、对比了 Codex、Antigravity、OpenCode、Pi 等七大热门替代方案。
-->

本文探讨了开发者在面对不断上涨的费用时，如何放弃 Claude Code 却依然保留 Anthropic 模型。文章分析了代码智能体的底层架构，并盘点、对比了 Codex、Antigravity、OpenCode、Pi 等七大热门替代方案。

> 译自：[You can leave Claude Code and keep Anthropic models](https://thenewstack.io/claude-code-antigravity-codex-open-source/)
> 
> 作者：Matthew Burns

去年的这个时候，许多人把假期花在了折腾 Claude Code 上。《华尔街日报》在 1 月[报道](https://www.wsj.com/tech/ai/anthropic-claude-code-ai-7a46460e)称，许多程序员开启了一场“Claude 狂欢”。前 OpenAI 董事会成员 Helen Toner[告诉 Axios](https://www.axios.com/2026/01/07/anthropics-claude-code-vibe-coding)，Claude Code 爆发的真正催化剂是人们在假期里有空闲时间去配置和体验它。

随后他们回到工作岗位并继续使用它。今年夏天，当我[采访 Temporal 首席执行官 Samar Abbas](https://thenewstack.io/temporal-ai-adoption-durable-execution/) 时，我听到了这个故事的一个版本。他的 CTO Maxim Fateev 在假期里研究了编程智能体，据该公司称，他意识到自己可以在不到 30 天的时间内完成原本需要六个月的项目。Abbas 表示，这比任何公司指令都更有说服力。

在过去 12 个月里通过 Ramp 购买编程智能体的企业中，[87% 为 Claude Code 付过费](https://amplifying.ai/research/coding-agents-2026)。一年前的 2025 年底，这一比例为 43%。

在经历了长达一年的账单增长之后，许多用户正在寻找替代方案。本月，加州大学伯克利分校和 Arena 的研究人员[发表了一项研究](https://arxiv.org/pdf/2612.05657)，展示了用户四处物色替代品的原因。研究人员让 Claude Fable 5 完成了 63 个困难的终端任务。在 Claude Code 中运行平均每次花费 26.26 美元，而在 Pi 中则为 12.24 美元。他们发现模型成功率在统计学上没有可检测到的差异。

在 2026 年的最后几周，Claude Code 的替代品比比皆是。许多替代品更便宜，或者允许你选择自己的模型。

OpenAI 有 Codex。Google 有 Antigravity。SpaceX 有 Grok Build（原名 Cursor）。此外，还有一份不断增加的开源智能体名单，如 Pi、OpenCode、Oh My Pi 和 Cline。

尝试不同的编程智能体并不意味着放弃 Claude。大多数这些智能体都可以运行 Anthropic 的模型，伯克利的研究人员在两个工具中都使用了相同的 Anthropic 模型，结果发现 Pi 运行该模型的成本不到一半。

## **你可以离开 Claude Code，但保留 Anthropic 模型**

一个编程智能体包含两个部分。模型负责思考。外壳（Harness）是模型周围的软件，用于读取文件、运行命令并决定发送给模型的内容。Claude Code 是一个外壳，还有许多其他外壳可以与 Opus 和 Fable 配合使用。

8 月份，Janakiram MSV[在 The New Stack 上考察了其他三个基准测试](https://thenewstack.io/agent-harness-token-costs/)。其中一个测试显示，运行相同模型的不同外壳之间的 Token 消耗量相差了 70 倍。

但这里有个问题。只有当你按 Token 付费时，这些节省才会显现出来。Anthropic 在 2026 年[采取了打击措施](https://www.theregister.com/software/2026/02/20/anthropic-clarifies-ban-on-third-party-tool-access-to-claude/5014546)，限制在其他公司的工具中使用统一费率的 Claude 订阅。例如，在 OpenCode 中，[你的 Claude 计划](https://opencode.ai/docs/providers)只有在 OpenCode 底层运行 Claude Code 时才有效。否则，你需要一个 API 密钥并按实际使用量付费（这可能会变得很昂贵）。

## **7 大 Claude Code 替代方案**

今年 6 月，Janakiram[对比了 Claude Code、Cursor、Codex 和 Antigravity](https://thenewstack.io/claude-code-vs-cursor-vs-codex-vs-antigravity-2026/)，发现它们采用了大致相同的开发方法。它们在行动前进行规划、请求批准、连接外部工具并并行运行智能体。如果你对 Claude Code 略知一二，那么你已经掌握了开始使用其他工具所需的大部分知识。

七个可以替代 Claude Code 的编程智能体。

它们分别最适合谁，以及入门成本是多少。

| 替代方案 | 建议尝试的情况 | 入门成本 |
| --- | --- | --- |
| [Codex](https://openai.com/codex/) | 你已经订阅了 ChatGPT | 免费计划受限，完整访问权限每月 20 美元 |
| [Antigravity](https://antigravity.google/) | 你想要 Google 的 Gemini 模型 | 有每周配额的免费版，之后每月 19.99 美元 |
| [Grok Build](https://grok.com/product/build) | 你喜欢在编辑器中工作，或者喜欢 Cursor | 有限制的免费版，之后每月 8 美元 |
| [OpenCode](https://opencode.ai/) | 你想要一个感觉像 Claude Code 的开源智能体 | 免费模型，或每月 10 美元 |
| [Pi](https://pi.dev/) | 你想要一个可自定义的轻量级智能体 | 免费，外加模型成本 |
| [Oh My Pi](https://omp.sh/) | 你喜欢 Pi 的理念但希望内置更多功能 | 免费，外加模型成本 |
| [Cline](https://github.com/cline/cline) | 你想要一个在 VS Code 内部运行的开源智能体 | 免费，外加模型成本 |

**Codex** 可能是最容易上手的工具。OpenAI 在 7 月将其放到了 ChatGPT 桌面应用中，所以你可能已经拥有它了。

**Antigravity** 在 Claude Code 那个盛大假期前几周发布，其发布基本上没有引起注意。但现在，在 2026 年 12 月，它已经成为了一个强有力的竞争者，其 19.99 美元的计划包括 Anthropic 的 Opus 和 Sonnet 以及 Google 的最新模型。

**Grok Build** 是 SpaceX 自 11 月 30 日起对 Cursor 的称呼。8 美元的计划只能运行 Grok 模型。你需要 30 美元的计划才能在其中使用 Claude、GPT 或 Gemini。

**OpenCode** 是一个受欢迎的开源选项。它在终端中的工作方式与 Claude Code 非常相似，可连接 75 个以上的模型提供商，并支持在你自己的计算机上运行模型。

**Pi** 为你提供了四个工具来读取、编写、编辑文件以及运行 Shell 命令。如果你在过去的一年中对编程智能体的工作方式形成了强烈的个人观点，那么 Pi 是一个极佳的选择。

**Oh My Pi** 是 Pi 的一个版本，内置了更多功能，包括调试器和辅助智能体。它甚至可以读取你可能在过去一年中精心编写的 CLAUDE.md 指令文件。

**Cline** 在做出更改或运行命令之前会征求批准，并且它在你的编辑器内部运行。[Replit 上周收购了它](https://www.unite.ai/replit-acquires-cline-to-expand-enterprise-ai-deployment-options/)，并表示它将保持开源。

## **对于许多开发者来说，一个编程智能体是不够的**

Claude Code 的用户已经在四处物色。本周，[一位 Hacker News 用户](https://news.ycombinator.com/item?id=51002896)（他已经为 Anthropic 的 Max 计划付费一年）询问大家现在都搬去哪里了。前 30 条评论列出了十几种工具和模型。Google 的 Antigravity 和 Gemini 被提及的次数最多。

Hacker News 帖子中的许多用户都在混合使用产品。一个人[每月花 10 美元](https://news.ycombinator.com/item?id=51003111)购买 OpenCode 的计划。他们表示它不如 Claude 好，但对于简单的工作来说已经够用了，而且不会遇到额度限制。另一个人[将大约一半的工作转移到了](https://news.ycombinator.com/item?id=51003226) OpenAI（我也是这么做的）。第三个人将 OpenCode 与几个提供商进行了配置，并且喜欢他们“[可以随时切换提供商](https://news.ycombinator.com/item?id=51003073)”。

企业也越来越多地混合使用来自不同提供商的产品和模型。研究公司 Amplifying 估计，在过去一年中为 Codex 付费的公司中，至少有三分之二也为 Claude Code 付过费。有些公司可能在半途转换了阵营。但在购买首个编程智能体的企业中，Claude Code 的份额从 4 月份的 88% 下降到了 11 月份的 70%。

今年 10 月，我曾写过[对单一模型的忠诚已经消亡](https://thenewstack.io/musk-claude-model-triage/)一文。我开始觉得，编程智能体也正在发生同样的事情。

随着 Opus 5.6 的发布，Anthropic 将付费用户的使用限制提高了一倍，直至 1 月 3 日。它在去年圣诞节也做过类似的事情，这对于今年再次尝试制造节日魔法来说是一个明智的举动。多花一点时间使用 Claude Code，帮助许多好奇的人变成了它的常客。

我接触得比较晚。今年我开始构建一个二战街机射击游戏来了解 Claude Code 是如何工作的，[它现在已经在 App Store 上架了](https://apps.apple.com/us/app/contrail-air-war/id6818262648)。假期里我还有一些想构建的东西，但这一次，我打算尝试一些开源智能体。