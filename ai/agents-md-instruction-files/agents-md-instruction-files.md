<!--
title: GitHub现140万个AGENTS.md文件：AI智能体正在重写自己的规则
cover: https://cdn.thenewstack.io/media/2026/12/935c3563-silverfork-studio-eruptagfepi-unsplash-1024x745.jpg
summary: 研究发现GitHub上的AI智能体指令文件呈爆发式增长，且AI正参与重写这些规则。这引发了开发者对规则被悄悄弱化及代码审查难度的担忧，为此开源工具InstructGuard被开发用于将自然语言指令转化为可执行检查。
-->

研究发现GitHub上的AI智能体指令文件呈爆发式增长，且AI正参与重写这些规则。这引发了开发者对规则被悄悄弱化及代码审查难度的担忧，为此开源工具InstructGuard被开发用于将自然语言指令转化为可执行检查。

> 译自：[and AI agents are rewriting their own rules](https://thenewstack.io/agents-md-instruction-files/)
> 
> 作者：Amanda Caswell

**编码智能体正在帮助重写规范其行为的代码库指令**，这引发了开发人员如何审查和执行这些规则的担忧。

华盛顿大学博士生 Reshabh K. Sharma 的一项新[研究](https://homes.cs.washington.edu/~reshabh/posts/exponential-rise-of-agent-instruction-files.html)发现，自 2025 年 8 月以来，GitHub 上 AGENTS.md 文件的数量已增长了 70 倍。

在 GitHub 获得最多 Star 的 100 个代码库中，有 52 个包含智能体指令文件，其中 33 个代码库至少包含一次由 AI 修改这些指令的 commit。

> “最大的风险是 AI 削弱规则以使其工作更容易。”

Sharma 告诉 *The New Stack*：“最大的风险是 AI 削弱规则以使其工作更容易。”“这些更改可能包括微妙的字词更改，从而削弱规则，这在代码审查过程中很容易被忽略。”

## 指令文件呈爆发式增长

Sharma 发现，在大约 719,000 个代码库的根目录中存在 AGENTS.md 文件（不包括派生项目和归档项目）。在 9 月至 11 月期间，CLAUDE.md 文件的数量从 70,000 个增长到 110 万个，其增长速度比 AGENTS.md 快了 11 个百分点。

Sharma 告诉 *The New Stack*：“除了增长之外，让我惊讶的是，其中大约有一半的文件并不在代码库的根目录下。”“这表明开发人员实际上正在为项目的不同部分编写不同的智能体指令文件。”

他认为这为进一步研究提供了机会，即开发人员如何保持代码库不同级别指令之间的一致性并对其进行统一强制执行。

## 当 AI 重写规则

在所研究的 52 个代码库对指令文件的 2,573 次 commit 中，有 393 次将 AI 列为作者或共同作者。即使剔除了贡献了其中 101 次 commit 的 garrytan/gstack，归因于 AI 的比例也从 2025 年第四季度的 6% 上升到 2026 年 10 月 1 日至 11 月 27 日期间的 22%。

commit 数据并未统计未公开的 AI 贡献，也没有表明人类是否审查过这些更改。

## 指令合规性因模型和 Harness 而异

Sharma 引用的研究之一是来自 [Rikuto Tsuchida](https://www.linkedin.com/in/rikuto-tsuchida-5488882b7/) 及其同事的一篇 11 月预印本论文。他们[在 86 个基准测试任务和四种模型-harness 组合中测试了措辞代码库策略的四种方法](https://arxiv.org/abs/2611.04367)。智能体遵循条件指令的频率低于规定性或解释性指令，尽管最有效的措辞因模型和 harness 而异。

一篇 [11 月 10 日的预印本论文](https://arxiv.org/abs/2611.13709)发现，总体合规率可能会掩盖智能体经常忽略的单个指令。

## 随着代码增长，合规性下降

一项针对两个 TypeScript 代码库中 1,650 个 Claude Code CLI 会话的 [2026 年 5 月研究](https://arxiv.org/abs/2605.10039)发现，每多生成一个函数，指令合规的估计几率就会降低 5.6%。在对多重比较进行校正后，研究人员发现指令放置位置或文件大小没有统计学上的显著影响。

> “理想情况下，我们希望这些文件尽可能精确，即便如此，不同的模型仍可能决定以不同的方式解释它们。”

Sharma 说：“理想情况下，我们希望这些文件尽可能精确，即便如此，不同的模型仍可能决定以不同的方式解释它们。”

这使得验证[智能体生成的实现](https://thenewstack.io/claude-ship-automated-approvals/)变得复杂，因为智能体可以通过代码库的测试套件，同时引入被禁止的依赖项或违反架构边界。

## 将指令转化为可执行检查

Sharma 正在开发 [InstructGuard](https://github.com/reSHARMA/InstructGuard)（原名 ContextCov），这是一个开源框架，可将自然语言代码库指令转换为可执行检查。

Sharma 表示，该[研究的早期版本](https://arxiv.org/abs/2603.00822)荣获 ACM CAIS 2026 智能体软件工程研讨会的最佳论文奖。修改后的论文《InstructGuard: Specifying and Enforcing Agent Behavior from Instruction Files》（InstructGuard：从指令文件规范和强制执行智能体行为）已被 2027 年国际软件工程会议无修改接受。

InstructGuard 使用正则表达式和 Tree-sitter 进行源代码检查，使用依赖图检测架构违规，并使用 PATH 伞兵拦截禁止的 shell 命令（包括对包管理器用法和 Git 操作的限制）。

团队可以在 CI 或 pre-commit 钩子中离线运行静态和确定性的架构检查。基于 LLM 的语义检查会发出警告而不是阻止执行，并且可以通过 –no-semantic 标志禁用。

在对 300 个 SWE-bench Lite 任务的测试中，ContextCov 实现了 88.3% 的约束合规性，而仅提示词引导为 67%，LLM 反思为 50.3%。Sharma 报告称，在不损害功能正确性的情况下，反馈成本降低了 3.4 倍。

该研究假设代码库是非对抗性的，并且检查在没有写权限的情况下执行。然而，[项目的文档](https://github.com/reSHARMA/InstructGuard/blob/main/README.md)警告说，InstructGuard 会以运行进程的权限执行 LLM 生成的 Python 代码。Sharma 建议仅将该框架用于受信任的代码库和指令文件，并在强制执行前审查生成的检查。

Sharma 表示，开发人员可以使用其他确定性机制来强制执行代码库指令，包括形式化规范。

> “任何像代码或形式化规范这样的确定性层都可以充当智能体指令文件含义的精确产物。”

Sharma 告诉 *The New Stack*：“任何像代码或形式化规范这样的确定性层都可以充当智能体指令文件含义的精确产物。”“它们可用于审查智能体指令文件本身的更改，或作为捕获回归的产物。”

## 测试对智能体指令的更改

InstructGuard 对每个 Markdown 部分的标题路径和内容进行哈希处理，因此在编辑后重新生成检查无需对未更改的部分进行额外的 LLM 调用。

Sharma 建议针对相同的代码库运行从指令文件的两个版本生成的检查，以确定提议的编辑是否削弱了现有的约束。

他还建议测试不同版本的指令文件以评估智能体的合规性，尽管可靠的评估方法仍然难以捉摸。

Sharma 说：“目前，没有好方法来测试这些文件的优劣，因为每个文件都是为特定项目编写的。”