<!--
title: 实时测试AI代码
cover: https://cdn.thenewstack.io/media/2026/11/530f5f7f-dina-gazizova-tvbofummco8-unsplash-1024x652.jpg
summary: Anthropic透露Claude Code团队90%的代码由Claude编写和审查。通过结合确定性检查与大模型验证，并设立防篡改机制，他们在提升合并PR数量的同时大幅降低了代码回滚率。
-->

Anthropic透露Claude Code团队90%的代码由Claude编写和审查。通过结合确定性检查与大模型验证，并设立防篡改机制，他们在提升合并PR数量的同时大幅降低了代码回滚率。

> 译自：[Testing AI code live](https://thenewstack.io/anthropic-claude-code-verification/)
> 
> 作者：Amanda Caswell

**Anthropic 表示，Claude 编写和审查了构建 Claude Code 团队所产出大约 90% 的代码**，并且该公司已经详细说明了它是如何验证这些工作的，而无需工程师去检查每一次变更。

在周一的一篇[工程博客](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)中，Anthropic 技术人员 [Addy Osmani](https://www.linkedin.com/in/addyosmani/) 描述了一个构建用于支持数十甚至数百个并发智能体的验证系统，其中自动化检查提供了工程师评估这些智能体产出所需的证据。

这种方法吸引了[来自开发者的](https://news.ycombinator.com/item?id=50529612)审视，其中大部分集中在模型驱动验证的成本上，以及更便宜的确定性工具是否可以分担部分负载。

为了回应 *The New Stack* 的提问，Anthropic 详细介绍了它如何控制推理成本、阻止智能体操纵测试，以及评估其自动化审查员是否真的有效。

## 实时测试 AI 代码

该公司让 Claude 在运行中的应用程序内部对其更改进行测试，依靠网页应用的浏览器自动化、移动构建的 MCP 连接模拟器以及后端工作的本地服务。

这些指令保存在存储库特定的[验证技能](https://claude.com/blog/building-verification-loops-in-claude-code-with-skills)中，路径为 `.claude/skills/`，因此智能体可以在提交更改之前运行并检查自己的更改。

Osmani 还向开发者推荐了[基于属性的测试](https://www.anthropic.com/research/property-based-testing)来找出边缘情况，以及用于浮现旧实现与新实现之间非预期行为变化的差异测试。

## 降低验证成本

并非所有人都相信这种数学账能算得通。一些[开发者质疑](https://news.ycombinator.com/item?id=50529612)额外的推理成本是否合理，Hacker News 评论员 OtherShrezzing 辩称，可重用的 Playwright 测试可以在不反复调用模型的情况下处理大部分验证工作。

Anthropic 告诉 *The New Stack*，不同更改之间的推理成本波动相当大，它通过在任何模型介入之前运行廉价的确定性检查来保持低成本。

“构建、linter、单元测试和属性测试等确定性检查排在最前面，因为一旦 Claude 编写了它们，它们就会作为普通软件运行，重新运行的成本非常低，”Anthropic 告诉 *The New Stack*。

> “模型审查用于测试无法回答的问题，例如更改是否采取了正确的方法，或者是否遗漏了没有人为其编写测试的用例。”

“模型审查用于测试无法回答的问题，例如更改 is 采取了正确的方法，或者是否遗漏了没有人为其编写测试的用例。”

Anthropic 不愿对基于模型的验证所增加的推理成本给出具体数字。

## 阻止智能体作弊测试

Hacker News 用户 xnorswap 提出了另一个担忧：智能体悄悄重塑代码以使失败的测试通过。

“我担心的不是每次运行的成本，而是变动带来的成本，”xnorswap 写道，并警告说智能体可能会重写测试或附加变通方法，而不是修复根本问题。

Anthropic 为 Claude 如何处理失败的测试设定了规则，同样重要的是，设定了其审查员可以信任存储库的哪些部分。

> “我们的规则是，如果一个更改可以修改评估它的检查，那么该检查就是坏掉的。”

Anthropic 告诉 *The New Stack*：“我们的规则是，如果一个更改可以修改评估它的检查，那么该检查就是坏掉的。”

在实践中，Code Review 读取的是基础分支中的 REVIEW.md，而不是拉取请求中引入的更改，并且任何审查结果只对它所检查的确切提交有效。

Claude 被禁止跳过不稳定的测试、偷偷加入延迟或重新运行测试直到通过；当智能体无法查明根本原因时，它会直接删除测试并记录原因。

该团队还记录了每次提交是如何被验证的，包括完全没有发生验证的情况。

## 将旧 Bug 转化为护栏

在 Claude Code 团队积累的 39 个可靠性检查中，Claude 通常每次更改只运行 3 到 10 个。例如，对于会话存储的更改，Claude 会检查较旧的转录内容是否仍然可以通过 `--resume` 加载。

提交门禁要求开发者通过 `/code-review` 或 `/verify` 验证更改。团队可以在强制执行检查之前监控合规性，并且如果开发者能够解释原因，则可以绕过门禁。

Anthropic 告诉 *The New Stack*，在 6 月到 9 月期间，Claude Code 代码库中合并的拉取请求数量翻了一番多，而必须回滚的更改比例下降了 40% 以上。

该公司并未透露这种改进有多少归功于其验证循环，也没有提供生产缺陷和回归的单独数据。

## 给代码审查员打分

为了检查自己的审查员，Anthropic 根据历史事件和回滚情况对它们进行评分，在审查时重现当时的存储库，并为每个案例编写一句简短的标准答案，只有当审查员的发现确实描述了相关 Bug 时才能获得积分。

先前合并且保持稳定的更改充当了捕获误报的对照组，并且该公司保留了一个与用于调整审查员的示例隔离开来的固定测试集。

Anthropic 在审查管道的几个阶段测量召回率，甚至如果发现结果从未传达到工程师手中，即使是捕获了真正 Bug 的审查员也被评为漏掉（miss）。

该公司表示目前不会公布这些 Code Review 评估中的误报率或漏报率。

## 工程师仍然不可或缺的地方

Anthropic 的方法提供了一个框架，用于决定哪些检查需要模型推理，哪些[确定性工具可以以更低的成本处理](https://thenewstack.io/cli-ide-ai-verification/)。然而，由于没有公布审查员错误率或详细的推理成本，开发者几乎没有数据来对标他们自己的实现。

> “对于出海的每一个更改，无论谁敲的键盘，都有一个人要承担责任”

Anthropic 告诉 *The New Stack*：“对于发布的每一个更改，无论是谁敲击的键盘，都有一个人要承担责任。”

工程师会审查验证证据，包括测试结果和截图。如果检查在三轮后仍然失败，Claude 会将问题交由工程师处理。