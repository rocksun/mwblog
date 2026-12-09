<!--
title: 喝杯咖啡可能会推高你的 Claude API 账单——Anthropic 解释了原因
cover: https://cdn.thenewstack.io/media/2026/12/bb6610ae-gustopo-dak95kknony-unsplash-1-scaled.jpg
summary: Anthropic的5分钟默认提示词缓存机制导致开发者在喝咖啡或审查代码时缓存过期，重新构建缓存推高了Claude API的使用成本。本文分析了缓存失效的原因、经济影响以及应对策略。
-->

Anthropic的5分钟默认提示词缓存机制导致开发者在喝咖啡或审查代码时缓存过期，重新构建缓存推高了Claude API的使用成本。本文分析了缓存失效的原因、经济影响以及应对策略。

> 译自：[Your coffee breaks could be driving up your Claude API bill — Anthropic explains why](https://thenewstack.io/claude-prompt-cache-costs/)
> 
> 作者：Amanda Caswell

**在进行携带 210,000 个 Token 上下文的 Claude Opus 5.5 编码会话期间，**AI 网关提供商 Requesty 在周二发布的一项针对 30 天生产流量分析中指出，八分钟的咖啡时间可以将 0.04 美元的缓存读取变成 1.05 美元的缓存写入。

Requesty 分析了 10 月 24 日至 11 月 22 日期间，通过其网关在 Claude Code、OpenCode、Codex、Pi 和 Kilo 之间进行的智能体编码流量。该公司发现，在暂停 5 到 30 分钟后重新构建过期的提示词缓存所产生的额外成本，占所观测到的 Claude API 支出的 15.2%，相比之下，[GPT 模型](https://thenewstack.io/openai-prompt-caching-costs/)这一比例为 0.8%。

Anthropic 告诉 *The New Stack*，其五分钟的默认设置是基于智能体执行期间的请求频率。

> “5 分钟缓存的写入成本更低，因此当请求紧密相连时，它通常具有更高的价值，就像智能体工作时经常出现的情况一样。”

该公司表示：“5 分钟缓存的写入成本更低，因此当请求紧密相连时，它通常具有更高的价值，就像智能体工作时经常出现的情况一样。”

在其对 [Claude Opus 5.5 和 Sonnet 5.5 的测试](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence#pick-the-cache-duration)中，Anthropic 发现，当请求间隔仅为几秒钟时，5 分钟缓存的成本比 1 小时缓存低 15% 到 19%。

## 五分钟的缓存陷阱

Claude Sonnet 5.5 和 [GPT-6.1 Sol](https://thenewstack.io/openai-gpt-6-1-sol/) 的定价相同，输入 Token 为每百万 2 美元，输出 Token 为每百万 10 美元，缓存写入成本是输入费率的 1.25 倍，读取成本是费率的 0.05 倍。

根据 Requesty 的数据，在暂停 5 到 30 分钟后，Sonnet 5.5 错失缓存的比例高达 81.2%，而 GPT-6.1 Sol 仅为 2.3%。

[Anthropic API](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) 上的 5 分钟 TTL（生存时间）包括模型生成响应所花费的时间，如果推理轮次需要四分钟，则开发人员只有大约一分钟的时间来检查输出并在如果需要时提交另一个请求。

Requesty 估计，一个由 20 人组成的工程团队如果使用 Opus 5.5，每个工作日每位开发人员进行四次 5 到 30 分钟的休息（按 20 个工作月的计算），每月可能会额外花费 1,380 美元来重建过期的缓存。

Anthropic 指出，对于超过 30 分钟的暂停（此时两个提供商的默认缓存均会过期），额外成本分别占 Claude 支出的 7.8% 和 GPT 支出的 8.5%。

## 代码审查的代价

对于要求开发人员检查差异（diff）并批准智能体操作的工程团队来说，如果审查时间超过了剩余的 TTL，缓存过期可能会增加人工监督的成本。

> “开发人员应该花他们需要的时间来审查代码。”

Anthropic 告诉 *The New Stack*：“开发人员应该花他们需要的时间来审查代码。”

该公司澄清说，当开发人员在订阅包含的使用额度内操作时，[Claude Code 默认将主对话的缓存设置为一小时](https://code.claude.com/docs/en/prompt-caching)。五分钟的默认设置适用于开发人员使用 API 密钥进行身份验证、使用云提供商或在超出订阅额度后消耗付费使用额度的情况。

Requesty 的计费数据并未透露开发人员在请求之间做了什么。

## 一小时缓存的优势

写入一小时缓存的成本是 Anthropic 标准输入费率的两倍。Requesty 发现，对每个对话都使用更长的 TTL 会增加 87% 到 89% 的单个会话成本。在其数据集中的 Claude 编码对话中，约有 76% 在五分钟内完成，但持续时间超过一小时的对话约占支出的 80%。

> “如果在 5 分钟到 1 小时之间的暂停很常见，请在对话开始时选择 1 小时缓存，因为中途切换意味着需要重新构建缓存。”

Anthropic 表示：“如果在 5 分钟到 1 小时之间的暂停很常见，请在对话开始时选择 1 小时缓存，因为中途切换意味着需要重新构建缓存。”

在对 Anthropic API 和 Google Cloud Vertex AI 进行的测试中，Requesty 发现，将活动缓存的 TTL 从 5 分钟更改为 1 小时，需要重写整个缓存的前缀。在达到至少 10 轮的对话中，等到缓存过期后再切换到 1 小时，在 Requesty 的模拟中，总体 Claude 支出估计减少了 5% 到 7%。

从 Claude Code v2.1.242 开始，开发人员可以将主对话的 [promptCacheTtl 设置为 1h](https://code.claude.com/docs/en/prompt-caching)，并通过 subagentPromptCacheTtl 将子智能体保持在五分钟缓存上。

## 保持缓存活跃

Requesty 还测试了一种保持活跃（keep-alive）机制，在该机制中，当不活动达到 4.5 分钟后，框架会重新发送前一个 API 请求，并将 max_tokens 设置为零、禁用流式传输。通过根据对话深度限制保持活跃的请求，Requesty 估计净节省为 8% 到 9%。

该方法要求保留先前的请求正文，并使用相同的提供商、区域和凭据。它与显式启用的思考、结构化输出、强制工具选择和消息批次（Message Batches）不兼容。

尽管总体上节省了成本，但在 Requesty 的模拟中，保持活跃的请求却使 43% 到 52% 的长会话成本增加。