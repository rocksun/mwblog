<!--
title: Claude Code 将会把会话总结的 Token 阈值从 100 万降至 40 万
cover: https://cdn.thenewstack.io/media/2026/12/93baf8e0-screenshot-tool-20261204201039-scaled.png
summary: Anthropic 将 Claude Code 的自动压缩功能默认阈值从 100 万 Token 降至 40 万 Token，旨在降低成本并缓解上下文腐烂问题，但引发了部分开发者的争议。
-->

Anthropic 将 Claude Code 的自动压缩功能默认阈值从 100 万 Token 降至 40 万 Token，旨在降低成本并缓解上下文腐烂问题，但引发了部分开发者的争议。

> 译自：[Claude Code will now summarize your session at 400K tokens instead of 1M](https://thenewstack.io/claude-code-400k-autocompact/)
> 
> 作者：Ritoban Mukherjee

**Anthropic 正在对 Claude Code 的自动压缩（autocompact）功能进行更改，以避免在每个 Prompt 中拖入冗长编码会话的全部负担。** 周二，该公司发布了 Claude Code 2.1.334 版本，该版本将在大多数当前拥有 100 万 Token 上下文窗口的模型上，将自动压缩触发点从通常的 967,000 Token 更改为大约 400,000 Token。

尽管许多开发者认为较短的上下文窗口是以降低 Token 成本和更好利用系统内存为代价的可接受权衡，但其他人则在进行抵制。Anthropic 还重申，虽然 400,000 Token 的上下文窗口截断现在是默认设置，但用户可以调整他们的自动压缩设置，如果他们愿意，可以回滚到之前的截断窗口。

## 2.1.334 版本中的自动压缩更改

根据 [Anthropic 的文档](https://code.claude.com/docs/en/model-config#set-the-auto-compact-window)，自动压缩默认更新适用于所有具有原生 1M 上下文窗口的当前一代大语言模型，包括所有 Fable 模型、Sonnet 5、Haiku 5.5 和 Opus 4.7。

简而言之，Claude Code 现在将在其达到 367,000 Token 的截断长度（而不是之前的 967,000 Token 限制）时立即总结您的会话上下文。这不仅涵盖交互式会话，还涵盖使用带有 -p 标志的脚本运行的任何 Claude Code 运行以及 Claude 智能体 SDK 运行。

Anthropic 正在逐步推出该功能，但对于通过第三方提供商运行 Claude Code 的用户或通过 Telemetry 功能禁用追踪的用户来说，该更新已经上线。如果您受到影响，您将看到一条一次性消息，内容为“Autocompact now defaults to 400k tokens”。如果您在 CLI 中运行 `/config` 命令或导航到 Claude Code 桌面应用程序中的 Config 选项卡，您还应该看到一行新内容，显示“Auto-compact window”。

## 这对长编码会话的影响

Claude Code 技术团队的软件工程师 Lydia Hallie [周三在 X 上发文](https://x.com/lydiahallie/status/2127937350835806672)称，新的默认设置“应该有助于你在运行更长会话时的使用体验”。Anthropic 的文档解释说，这是因为更早地运行压缩有助于保持会话总体更小，从而降低 Token 成本。

但这不仅仅关乎性能提升。[上下文腐烂（Context rot）](https://thenewstack.io/beating-the-rot-and-getting-stuff-done/)是一种模型难以回忆起与您当前请求相关的细节的现象，随着上下文窗口大小的增加，这种现象会变得更糟。Fin（前身为 Intercom）的高级首席工程师 Brian Scanlan 已经对该公司超过 700 名 Claude Code 用户进行了 A/B 测试。[他在 X 上写道](https://x.com/brian_scanlan/status/2128059784196997587)，将自动压缩触发器从 320K 提高到 500K 会使成本增加约 10%，同时将压缩次数减半，并补充说在 400K 处的压缩似乎是 Claude Code 的“最佳甜点区间”。

“较低的默认值是一个非常合理的权衡，”Scanlan 在他 12 月 2 日的帖子中写道。他说，虽然一些用户纯粹因为不喜欢压缩的概念而抱怨，但他们无法指出响应质量有任何实际下降，他在审查他们的会话记录时也没有发现。

## 并非所有开发者都感到高兴

虽然许多用户欢迎这一改变，但一些从事复杂项目开发的开发者仍然持怀疑态度。“我宁愿它等待长期的重构，”腾讯的一位高级后端开发者[在 X 上写道](https://x.com/DeaglePc/status/2127973239892971897)。同时[另一位用户质疑](https://x.com/har27il/status/2127938262748577933) Claude Code 是否设法在较短的上下文窗口中保持推理链完整。

这并非空穴来风，因为 Anthropic 自己的[上下文工程指南](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)指出，如果进行得过于激进，压缩会抹去“微妙但关键的上下文”。但正如 Scanlan 的测试所显示的那样，减少压缩频率会增加 Token 成本并在长期运行的会话期间降低质量。Chroma 2025 年的[上下文腐烂研究](https://www.trychroma.com/research/context-rot)也得出了相同的结论，指出在测试的 18 个模型中，“随着输入长度的增加，性能变得越来越不可靠”。

一旦更新完全推出并且更多开发者分享他们的体验，我们可能会对现实世界的性能影响有更多了解。同时，用户可以通过在终端 CLI 上运行 `/autocompact 1m` 轻松回滚到 967,000 Token 的上下文窗口。开发者还可以运行带有特定指令的 `/compact` 来指定在会话中保留什么，例如 `/compact focus on the auth migration`。如果您在云环境中运行 Claude Code，您可以设置 `CLAUDE_CODE_AUTO_COMPACT_WINDOW=1000000` 来达到相同的效果。

如果您不确定自己在逐步推出期间是否受到更新的影响，您可以单独输入 `/autocompact` 以查看当前的默认设置。

The New Stack 就此联系了 Anthropic 以获取更多信息。截至发稿时，该公司未予回应。