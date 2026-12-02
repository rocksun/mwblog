<!--
title: 新修订的条款允许了什么
cover: https://cdn.thenewstack.io/media/2026/12/7caa9234-ubaid-e-alyafizi-f1n95dhtrpg-unsplash-1024x768.jpg
summary: 谷歌在开发者强烈反对后修改了Antigravity服务条款，现在允许开发者通过ACP或无头CLI将Antigravity作为子智能体在其他平台中运行，从而支持多智能体协同编排，但仍禁止凭据滥用和代理推理。
-->

谷歌在开发者强烈反对后修改了Antigravity服务条款，现在允许开发者通过ACP或无头CLI将Antigravity作为子智能体在其他平台中运行，从而支持多智能体协同编排，但仍禁止凭据滥用和代理推理。

> 译自：[What the revised terms allow](https://thenewstack.io/google-antigravity-orchestration-terms/)
> 
> 作者：Amanda Caswell

在开发者对第三方智能体编排的限制进行抵制后，谷歌修改了其 Antigravity 的服务条款。

开发者[现在可以将 Antigravity 作为子智能体在另一个 Harness 中运行](https://antigravity.google/terms)，尽管直接在他们自己的智能体循环中使用 Gemini 仍需要单独的 API 访问权限。

在批评谷歌最初政策的人中，Letta 首席执行官 Charles Packer 指出了“元 Harness”的出现，这些 Harness 可以[协调来自多个提供商的编码智能体](https://thenewstack.io/openai-cursor-coordinator-agents/)。

## 新修订的条款允许了什么

谷歌先前的条款让开发者感到不确定，即从另一个 Harness 将任务分派给[其官方编码智能体](https://thenewstack.io/google-io-antigravity-codemender-ai-agentic/)是否违反了条款，即使他们没有绕过身份验证或使用限制也是如此。

在谷歌于 11 月 18 日发布 [Gemini 4 Neon](https://antigravity.google/blog/gemini-4-neon-in-google-antigravity) 不久后，Packer [在 X 上批评了这些限制](https://x.com/charlespacker/status/2127230829655204181)。

> “人类正在向堆栈的更高级别迈进——就在‘元 Harness’概念刚刚起步之际，明令禁止 A2A 简直是个疯狂的选择。”

Packer 写道：“人类正在向堆栈的更高级别迈进——就在‘元 Harness’概念刚刚起步之际，明令禁止 A2A 简直是个疯狂的选择。”

虽然 Packer 指的是 A2A，但有争议的集成包括智能体客户端协议（ACP）以及通过其 CLI 对 Antigravity 的程序化调用。

*The New Stack* 就新修订的条款对新条款的评估联系了 Packer，但未收到回复。

## 谷歌划定新界限

谷歌 Antigravity 负责人 Varun Mohan [表示，该公司修改了条款](https://x.com/_mohansolo/status/2127598572006744189)，以响应开发者的反馈。

> 开发者现在可以通过 ACP 或其无头 CLI 调用 Antigravity，而无需修改谷歌的运行时。

开发者现在可以通过 ACP 或其无头 CLI 调用 Antigravity，而无需修改谷歌的运行时。该公司仍然禁止在其官方运行时之外使用 Antigravity 凭据、推理代理以及跨用户的订阅池化。

谷歌的[更新版常见问题解答](https://antigravity.google/docs/faq?)指导运行自己的由 Gemini 驱动的智能体循环的开发者通过 Google AI Studio 或 Gemini Enterprise 智能体平台获取 API 访问权限。违规行为可能会导致 Antigravity 访问权限被暂停，而不是开发者的整个谷歌账号，并且开发者可以对该决定提出上诉。

谷歌首席执行官 Sundar Pichai [对 Mohan 的公告作出了回应](https://x.com/sundarpichai/status/2127606738878874103)，称他已会见 Antigravity 团队，以优先改善账号安全性、内部流程和客户支持。

## 跨提供商编排智能体

3 月份，Letta 联合创始人兼 CTO Sarah Wooders 描述了她[如何使用 Letta Code 将 Claude Code 和 Codex 作为子智能体进行编排](https://www.letta.com/blog/orchestrating-coding-agents/)。她的主智能体保留了对她的偏好、代码库和先前决策的知识，同时将单个任务委派给在隔离上下文中运行的智能体。

Wooders 将实现计划发送给子智能体进行审查，而不共享生成它们的对话。如果有后续问题，Letta Code 还可以恢复与子智能体的先前对话。

[T3 Code](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-antigravity.md) 将谷歌官方的 Antigravity ACP 智能体与 Claude、Codex 以及其他编码智能体集成在一起，这一修订为其解决了一个具体的难题。11 月 25 日，T3 Code 开发者 Julius [在 X 上表示](https://x.com/jullerino/status/2125728001572921473)，团队被要求删除 Antigravity 使用限制报告，因为它违反了谷歌的条款，并已要求谷歌通过 ACP 公开该信息以恢复该功能。

> “太棒了！T3 Code 的多 Harness 功能现在得到了 Antigravity 服务条款的批准。”

更新后，首席执行官 Theo Browne [写道](https://x.com/theo/status/2127607375725224359)：“太棒了！T3 Code 的多 Harness 功能现在得到了 Antigravity 服务条款的批准”，谷歌 DeepMind 的 Patrick Toulme [确认](https://x.com/PatrickToulme/status/2127604760190857651)其 `delegate_task` 功能现在应该被允许。

## 订阅规则塑造堆栈

当在 X 上被问及从 T3 Code 使用谷歌订阅调用 Antigravity 是会消耗用户的现有配额还是会产生单独的 API 费用时，Browne [回答道](https://x.com/theo/status/2127611661649596471)：“配额！”

谷歌的 [Antigravity 计划](https://antigravity.google/docs/plans?)根据订阅层级提供使用配额。周二，Mohan [宣布为所有 Antigravity 用户重置 Gemini 配额](https://x.com/_mohansolo/status/2127648858826223888)。上周，Mohan [报道称](https://x.com/_mohansolo/status/2125641696377712968)，缓存和 Harness 优化在五天内使订阅下的有效 Neon 使用量增加了近 75%。

Anthropic 对 Claude Code 也有[类似的规则](https://code.claude.com/docs/en/legal-and-compliance?)。在 Anthropic 商业条款下运营的第三方平台可以运行未修改的 Claude Code 二进制文件，并让用户使用自己的订阅进行身份验证，但不能[代表用户处理这些凭据](https://thenewstack.io/anthropic-agent-sdk-confusion/)。