<!--
title: Anthropic砍掉Claude Code超80%系统提示词，编程测试成绩却未受影响
cover: https://cdn.thenewstack.io/media/2026/12/78383946-anthropic-claude-booth-at-awsreinvent-2026-las-vegas-scaled.jpg
summary: Anthropic在不降低代码测试成绩的前提下，将Claude Code的系统提示词削减了80%以上。研究表明，随着模型能力的提升，传统的复杂外壳和多余约束已不再必要，精简后的代理能以更低成本实现更高效的表现。
-->

Anthropic在不降低代码测试成绩的前提下，将Claude Code的系统提示词削减了80%以上。研究表明，随着模型能力的提升，传统的复杂外壳和多余约束已不再必要，精简后的代理能以更低成本实现更高效的表现。

> 译自：[Anthropic cut over 80% of Claude Code’s system prompt without a measurable drop on coding tests](https://thenewstack.io/anthropic-claude-harness-audit/)
> 
> 作者：Luke James

**Anthropic希望开发者重新审视围绕Claude构建的代码**，并测试哪些变通方案依然具有实际价值。它已经开始精简其自身的编码智能体所使用的指令。

在上周的 [Claude Code 2.1.335 更新](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md#21335)中，Anthropic 添加了一个新命令 `/claude-api harness-audit`。根据更新日志，该命令可在开发者的智能体中查找“为旧模型编写的智能体外壳代码（循环限制、子智能体、上下文管理、注入式提醒、会话启动代码）”，并以 diff 的形式提出修复建议。

Claude Code 也经历了同样的清理。在发布前分享给 *The New Stack* 的一篇博客文章中，Anthropic 技术员工 [Lance Martin](http://linkedin.com/in/lance-martin-64a33b5) 写道，对于 Opus 5 和 Fable 5 等模型，Claude Code “移除了其系统提示词中超过 80% 的内容，其中包括许多固定的规则，而编码评估的分数并没有出现可测量的下降。”

即使纯属巧合，这个时机也不容忽视。微软通过另一条路径达到了类似的目标。[Freehand](https://microsoft.github.io/FreeHand/) 是一个几乎不包含此类复杂外壳的框架，它在 Claude Code 更新的前一天发布。它通过一个简单的 bash 工具在约 200 个字的提示词下运行，正如微软研究人员所说，“没有工作流、行为规则或运行时提醒。”

同一批微软研究人员还表示，在他们运行的 5 个基准测试和 3 个模型系列的全部 11 种设置中，Freehand 击败了 Claude Code、Codex 和 Gemini CLI 的第一方外壳，平均高出 5.1 个百分点，且成本降低了 49%。

## 更少的决策，更高的分数

[Freehand 论文](https://arxiv.org/abs/2612.02442)（一篇未经同行评议的预印本）本质上指出，外壳代替模型做出了太多决策，比如如何处理任务或何时压缩其内存。然而，Freehand 的理念是“给模型一个 shell、它自己的内存和一个计量器”（计量器即每轮结束时的一行使用情况页脚），“然后让它自己决定其他一切。”

相比之下，Claude Code 则几乎完全相反。在研究人员测试的默认配置中，Claude Code 以约 8,500 个 Token 的前缀开始，启用了 22 个内置工具（而 Freehand 只有 1 个）。它还在“执行过程中沿工具输出注入重复的 `<system-reminder>` 块”，这意味着随着工作的进行，它不断用提醒来推动模型。

人们可能会期望所有这些额外的帮助能带来回报，但事实并非如此——至少在纸面上没有。在 Terminal-Bench 4 上运行 [Opus 5.5](https://thenewstack.io/claude-opus-5-5-release/) 时，Freehand 的得分为 61.9%，每个任务成本 3.38 美元。Claude Code 的得分为 54.9%，每个任务成本 4.91 美元。OSWorld 2.1 是一个用于测试使用多应用工作流的 AI 智能体的基准测试，它突显出了更悬殊的成本差距：Freehand 得分为 80.1%，Claude Code 为 74.9%，每个任务成本为 2.09 美元，而后者为 7.49 美元。

## 摆脱对 Claude 的过度干预

将 harness-audit 的目标与微软的论文放在一起看，它本质上就是微软在 Freehand 中剔除的所有内容的清单。Anthropic 的博客解释了原因：Martin 写道，外壳增加这种结构是为了“弥补模型的局限性”，但随着 Claude 能力的增强，其中大部分内容已不再起作用。

例如，Claude Code 的一条旧规则告诉 Claude 默认避免代码注释，这对于充满文档字符串的代码库来说可能是错误的。相反，其替代规则是让 Claude 匹配周围代码的“注释密度、命名和习惯用法”。

Anthropic 也有自己的数据，尽管这些数据来自其在 Opus 5.5 上运行的所谓“玩具支持桌面基准测试（toy support-desk benchmark）”。每次退款或升级后都让 Claude 重新查找订单，会使每张票的成本增加约 23%，却没有带来任何收益；而让审核员检查每个工具调用则使成本增加了约 89%。

与使专家可选相比，强迫 Claude 将事实查证交由专门的子智能体处理，使每张票的成本增加了约 55%。Anthropic 逐一植入了八种模式，并在每次植入后运行相应的审计。平均而言，每张票的成本下降了约 23%，准确率上升了约 0.8 个百分点，不过 Martin 警告称：“这些模式是我们自己植入的，所以请将其视为说明性的示例。”

> “问题不在于手头是否有子智能体；而在于强迫 Claude 使用它们。”

关于子智能体，更新日志中只提到了“子智能体”，但 Martin 的文章划定了更清晰的界限。他写道，Claude 现在“无需被告知即可委派给子智能体”。在多个企业部署中，使用技能的单个智能体“往往优于预定义的专家子智能体团队”。问题不在于手头是否有子智能体；而在于强迫 Claude 使用它们。

Martin 的一些建议几乎可以从微软的 Freehand 论文中直接抄录。他建议给 Claude“具有简单接口的通用工具（例如 shell 或 SQL）”，并向它展示它有多少时间和多少 Token。这差不多就是 Freehand 正在做的事情。

Freehand 的结果也附带了一个重大的前提条件。在 Terminal-Bench 4 上，研究人员测试的三个较低级别模型中，第一方外壳均取得了胜利。Claude Code 领先 Freehand 6.7 个百分点，Codex 领先 5.7 个百分点，DeepSeek Harness 领先 5.1 个百分点。Anthropic 也表达了类似的观点，描述了一个外壳结构的“黄金区间”，“该区间随模型而异”。

这并不是第一个显示外壳重要性的基准测试。早在 11 月，*The New Stack* 就报道了 [FrontierHarness Eval](https://thenewstack.io/coding-agent-harness-costs/)，该研究发现，根据所搭配的外壳，运行同一个模型的成本最多可以相差五倍。就在几天前，Hugging Face 研究员 Joël Niklaus 的排行榜发现 [DeepSeek Harness 在关闭某些任务需要保持运行的后台进程时显得过于整洁，从而导致 Terminal-Bench 失分](https://thenewstack.io/deepseek-harness-cleanup-benchmark/)。

新的 `/claude-api harness-audit` 用于检查智能体周围的代码。现有的 `/claude-api prompt-audit` 用于检查提示词、工具描述和技能。开发者还可以在 Claude Code 中使用 `/doctor prompt-audit` 检查他们的 [CLAUDE.md](http://claude.md) 文件。

话虽如此，两者都不是绝对的证据。审计会提出修改建议，但这本身并不是它们有效的证据。Anthropic 建议在应用更改之前和之后在您自己的外壳上运行评估，然后比较分数和成本。