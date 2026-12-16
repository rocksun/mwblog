<!--
title: 实测对比：Muse Ember 1.1 与 Claude Haiku 5.5
cover: https://cdn.thenewstack.io/media/2026/12/4bf05cae-ricardo-gomez-angel-0anqmpn-mpm-unsplash-1024x613.jpg
summary: 本文对Meta的Muse Ember 1.1与Claude Haiku 5.5两款AI模型进行了三项实际编程测试。结果表明，虽然Ember运行速度较慢，但它凭借极强的耐心、更高的准确率以及更低的价格，在综合表现上超越了Haiku。
-->

本文对Meta的Muse Ember 1.1与Claude Haiku 5.5两款AI模型进行了三项实际编程测试。结果表明，虽然Ember运行速度较慢，但它凭借极强的耐心、更高的准确率以及更低的价格，在综合表现上超越了Haiku。

> 译自：[The tests](https://thenewstack.io/muse-ember-claude-haiku/)
> 
> 作者：Jessica Wachtel

**Meta 的 Muse Ember 1.1 不如 Claude Haiku 5.5 聪明，但它更有耐心。** 由于 Meta 不对长请求收取额外费用，这种耐心使得它成为比 Haiku 更彻底且更便宜的替代方案。

Meta 本周早些时候发布了 Muse Ember 的第二代迭代版本 [Muse Ember 1.1](https://thenewstack.io/muse-ember-price-cut/)。Ember 是 Meta 的[低成本 AI 模型](https://thenewstack.io/meta-muse-ember-launch/)，用于与 Claude Haiku 竞争. Meta 表示，在它运行的大多数基准测试中，新版本击败了 [Claude Haiku 5.5](https://thenewstack.io/anthropic-claude-haiku-5-5/)。其中之一是 Terminal-Bench，Meta 报告称 Muse Ember 1.1 得分为 54，而 Claude Haiku 5.5 得分为 33.3。Terminal-Bench 用于衡量 AI 模型是否能够仅通过计算机终端，独立完成实际的软件工程和系统工作。

不过，Meta 的测试结果并非全线占优。在评估模型代码是否符合实际生产代码库标准的 FrontierCode 上，Claude Haiku 5.5 得分为 34.9，而 Muse Ember 1.1 得分为 29.7。

除了改进 Ember 之外，Meta 还将该模型的價格下调了 30%，此举似乎是为了吸引更多用户。Muse Ember 1.1 的输入 Token 价格为每百万 0.07 美元，输出 Token 价格为每百万 0.35 美元，并且在 12 月 15 日之前对任何想要试用的人完全免费。相比之下，对于不超过 10 万 Token 的提示词，Haiku 的标价为每百万 Token 输入 0.10 美元、输出 0.50 美元，而对于更长的提示词，价格则是前者的五倍。

借助这波新热度和免费的 API 访问权限，我对其进行了测试。Ember 是 Haiku 的强劲对手吗？我让这两个模型在三项测试中进行了正面交锋，以寻找答案。

## 这些测试

我通过 OpenRouter 运行了 Muse Ember 1.1，通过 Anthropic 的 API 运行了 Claude Haiku 5.5。我将每个模型的推理力度保持在默认状态，Claude Haiku 5.5 为中等（medium），Muse Ember 1.1 为最高（max）。OpenAI 的 GPT-5 也参与了每项测试，以便我了解测试的难度。它的得分列在每项测试旁边。

* **修复真实 Bug（67分）** – 我撤销了 [SQLGlot](https://github.com/tobymao/sqlglot)（一个在数据库之间转换 SQL 的开源工具）中最近的 13 个 Bug 修复，并要求每个模型再次修复它们。*GPT-5 得分 7*
* *这是我最喜欢的测试；在过去的几周里，我对每一个测试的模型都运行了它。目前还没有模型获得满分。迄今为止的最佳得分是 [GPT-6.2 Astra](https://thenewstack.io/amazon-ergo-vs-chatgpt-astra/) 创下的 55 分。*
* **值班抢修（57分）** – 每个模型都会分到一个已经瘫痪了四天的微型服务，并且只能通过命令行来修复它。问题包括中途停止的数据库更新以及代码中的多个 Bug。该测试还模拟了之前失败的修复尝试。*GPT-5 得分 41*
* **在 Pull Request 中查找回归问题（60分）** – 我为 SQLGlot 准备了一个 Pull Request，撤销了 56 个文件中 40 个真实的 Bug 修复，并要求每个模型进行审查。如果模型能够找出在 Pull Request 前后表现不同的示例，则可获得整整一分。前后表现完全相同的示例则扣半分。*GPT-5 得分 1*

我跟踪了准确性、速度、Token 使用量和成本。由于 Muse Ember 1.1 本周免费，我为其列出的成本是使用 Meta 标价（包括缓存输入的折扣率）时的相同 Token 花费。

### 修复真实 Bug

在第一项测试中，Ember 以微弱优势获胜。与之前测试过的大多数模型类似，Ember 和 Haiku 的表现都不是特别好。Ember 得分 30，Claude Haiku 5.5 得分 29。

它们各自完全修复了 13 个 Bug 中的 2 个。对于其余大部分 Bug，它们的表现与上周 Qwen 模型在此测试中的表现相似：它们修复了 Bug 报告中提到的示例，却遗漏了同一 Bug 涉及的其他情况。Muse Ember 至少对每一个 Bug 都取得了一定进展，而 Claude Haiku 在其中两个 Bug 上毫无进展。另一方面，Muse Ember 破坏了 SQLGlot 的一个现有测试，而 Claude Haiku 没有破坏任何测试。

得分几乎相同，但两个模型的工作方式并不一样。Muse Ember 不慌不忙。在做出任何更改之前，它阅读了更多的代码，并且在所有 13 个 Bug 上都取得了进展。相比之下，Claude Haiku 则显得很急躁。

不过，Claude Haiku 5.5 在工作态度上更诚实。它警告我它的两个修复可能不正确，而且它的担心是对的。Muse Ember 则告诉我它已经修复了所有 13 个 Bug，但实际上它只完全修复了 2 个。

Anthropic 对任何超过 100,000 Token 的 Claude Haiku 5.5 请求收取五倍的费用，因此在这项测试中 Ember 便宜得多，但速度也更慢。

*数据：*

* Muse Ember：527 轮，输入 77,592,936，输出 239,239（推理 169,314），0.30 美元（估算），3,332 秒。
* Claude Haiku：182 轮，输入 21,389,939，输出 176,333（推理 109,730），1.64 美元，1,690 秒。

### 值班抢修

两个模型都获得了 57 分的满分。Meta 在 Terminal-Bench 上以 54 对 33.3 大幅领先 Haiku，我构建这项测试就是为了验证这种领先优势。

我故意将这项测试设计得很棘手。在明显的问题之下，有人手动更改了 158 行数据库，并留下了持续损坏新数据的触发器。两个模型都注意到了数据错误，找出了原因，并从原始文件中重建了数据库。两者还修复了代码中的全部五个 Bug。

唯一的真正区别是节奏。Haiku 花了大约三分钟，Ember 花了大约八分钟。Haiku 的价格与 Ember 的估算价格相符，使得 Haiku 成为这项测试的领先者。

*数据：*

* Muse Ember：69 轮，输入 4,644,811，输出 54,282（推理 37,639），0.04 美元（估算），483 秒。
* Claude Haiku：26 轮，输入 1,071,713，输出 36,141（推理 21,864），0.04 美元，189 秒。

### 在 Pull Request 中查找回归问题

这项测试拉开了它们的差距。Ember 得分 55.5，Haiku 得分 44。Ember 证明了 56 个回归问题中的 56 个，Haiku 证明了 45 个。作为参考，GPT-5 找到了一个。

得分差距源于每个模型持续运行的时间。Haiku 读完了更改并在大约 9 分钟后进行了汇报。Ember 逐个文件地进行审查，边走边测，坚持了大约 23 分钟。这种耐心在 Bug 测试中没有多大帮助，但在这里它多找出了 11 个回归问题。

这些结果与 Meta 的图表所暗示的并不相符。Haiku 赢得了专注于代码质量的基准测试 FrontierCode，但 Ember 在这里是更好的审查者，而且它的成本是 9 美分，而 Haiku 则需要 61 美分。

*数据：*

* **Muse Ember**：160 轮，输入 13,592,502，输出 91,545（推理 56,690），0.09 美元（估算），1,370 秒。
* **Claude Haiku**：53 轮，输入 5,596,075，输出 108,613（推理 68,255），0.61 美元，535 秒。

## 结果

|  | **Meta Muse Ember** | **Anthropic Claude Haiku** |
| --- | --- | --- |
| 修复真实 Bug（67分） | 30 | 29 |
| 值班抢修（57分） | 57 | 57 |
| 在 Pull Request 中查找回归问题（60分） | 55.5 | 44 |
| 总输入 Token | 95,830,249 | 28,057,727 |
| 总输出 Token | 385,066 | 321,087 |
| 总成本 | 0.43 美元（按标价估算） | 2.29 美元 |
| 总耗时 | 5,185 秒 | 2,414 秒 |

Muse Ember 在一项测试中与 Claude Haiku 打平，并在另外两项测试中击败了它，而按标价计算，它的成本大约只有前者的五分之一。Claude Haiku 的优势在于速度。

### 我的看法？

除非你赶时间，否则我建议使用 Ember 而不是 Haiku。不过，两者的差距很小，因为每当工作归结为推理时，这两个模型的得分都很接近。Ember 脱颖而出的地方在于它的耐心。在 Haiku 宣布大功告成很久之后，它仍在继续阅读和测试。这就是为什么它能在代码审查等常见任务中抓出更多问题。通常这种耐心代价高昂，但 Meta 不会对长请求收取额外费用，因此 Ember 能够放慢节奏。