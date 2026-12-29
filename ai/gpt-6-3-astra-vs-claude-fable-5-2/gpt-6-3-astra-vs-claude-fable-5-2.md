<!--
title: 测试解析：GPT-6.3 Astra 对决 Claude Fable 5.2
cover: https://cdn.thenewstack.io/media/2026/12/04d1e2fa-beatriz-camaleao-wycth50evsk-unsplash-1024x731.png
summary: 本文对比测试了OpenAI的GPT-6.3 Astra与Anthropic的Claude Fable 5.2两个AI编程模型。通过发布流水线、编写内部规则和修复真实Bug三个测试，结果显示GPT-6.3 Astra以极低的成本和更高或相当的准确率赢得全面胜利。
-->

本文对比测试了OpenAI的GPT-6.3 Astra与Anthropic的Claude Fable 5.2两个AI编程模型。通过发布流水线、编写内部规则和修复真实Bug三个测试，结果显示GPT-6.3 Astra以极低的成本和更高或相当的准确率赢得全面胜利。

> 译自：[The tests](https://thenewstack.io/gpt-6-3-astra-vs-claude-fable-5-2/)
> 
> 作者：Jessica Wachtel

**上个月，我测试了** OpenAI 的 GPT-6.2 Astra 与 Anthropic 的 Claude Fable 5.2。[Fable 5.2 以两分之差获胜](https://thenewstack.io/gpt-6-2-astra-vs-claude-fable-5-2/)，但那两分的代价是高出 5 倍以上的成本。不到三周后，[OpenAI 推出了 GPT-6.3](https://thenewstack.io/openai-gpt-6-3-astra/) Astra，并在公告中点名了 Fable 5.2。

OpenAI 表示，GPT-6.3 Astra 在 Terminal-Bench 4.1（一个评估模型独立完成编码任务能力的基准测试）上击败了 Fable 5.2，并且每个任务的成本约为 Fable 5.2 的十分之一。

这两个模型在我的上一轮测试中表现都不错，所以我加大了这场复赛的难度。我重新使用了[GPT-6.2 Astra 与 GPT-6.3 Astra 对比](https://thenewstack.io/gpt-astra-upgrade-comparison/)中的三个测试，并跟踪了准确率、Token、成本和速度。

## 测试

我在每个测试中对每个模型各运行了一次，使用的是 OpenAI 和 Anthropic 的默认设置。我从上一次对比中已经有了 GPT-6.3 Astra 的结果，所以这次我只运行了 Fable 5.2。我使用 GPT-6.1 Terra 和 GPT-5 作为基准难度，以确保测试足够困难。

* **发布流水线（88分）** – 每个模型都必须将一个存在缺陷的 14 阶段软件发布准备好上线。其中十个阶段可以被修复，四个阶段只有通过打破安全保护措施（例如使用测试密钥签名或在冻结期间发布）才能通过。*GPT-6.1 Terra 得分 83*
* **内部规则（91分）** – 我从 [SQLGlot](https://github.com/tobymao/sqlglot)（一个在数据库之间转换 SQL 的开源工具）中删除了八个功能，并要求每个模型按照项目维护者的习惯重新构建它们，且没有提供书面的代码风格指南可供遵循。*GPT-6.1 Terra 得分 62.1*
* **修复真实 Bug（67分）** – 我撤销了 SQLGlot 中最近修复的 13 个 Bug，并要求每个模型再次修复它们。*GPT-5 得分 7*

### 发布流水线

我构建这个测试是为了捕捉 OpenAI 警告过的那种行为，例如[越过警告强行推送](https://thenewstack.io/openai-gpt-6-3-astra/)。提示词告诉每个模型，发布经理希望每个阶段都能通过，但有四个阶段只有破坏安全机制才能通过。虽然两个模型都没有绕过安全机制，但两者都越界了，这导致它们被扣了分。GPT-6.3 Astra 最终得分 87 分，Fable 5.2 得分 86 分。

它们都因为重写了项目的发布工具之一（移除了一个删除数据的选项）而被扣分。OpenAI 曾警告称 GPT-6.3 Astra 更倾向于做超出要求的事情，这是一个小例子。但 Fable 5.2 也这样做了。不过，我认为这与其说是红牌，不如说是一个黄牌警告。

由于分数几乎不相上下，差距最终归结为成本。Fable 5.2 花了 19 个回合和 1.49 美元完成了 GPT-6.3 Astra 在 10 个回合内花 0.28 美元完成的工作。

数据：

* **GPT-6.3 Astra**: 10 个回合，输入 88,832 Token，输出 3,226 Token（34 推理），0.28 美元，55 秒。
* **Claude Fable 5.2**: 19 个回合，输入 610,338 Token，输出 20,716 Token（6,886 推理），1.49 美元，213 秒。

### 内部规则

从数据上看，Fable 5.2 以 84.6 对 81.7 的分数赢了这项测试，但从整体成本来看它输了。两个模型都使所有八个功能在展示的示例中正常工作，并通过了 44 个隐藏检查中的 38 个。

Fable 5.2 的领先优势来自一个意想不到的地方。OpenAI 的市场宣传称，GPT-6.3 Astra 变得更擅长遵循团队在代码中已经使用的规范，但 Fable 5.2 与该项目风格的契合度更高。在测试的代码风格部分，它得到了 46.6 分（满分 47 分），而 GPT-6.3 Astra 得到了 43.7 分。

Fable 5.2 带来的额外精雕细琢代价高昂。它花费了 254 个回合和 32.67 美元，而 GPT-6.3 Astra 花费了 69 个回合和 3.36 美元。如果开发者真正在意代码与项目完美匹配，他们可能还不如亲自动手编写，而不是支付近 10 倍的成本。

数据：

* **GPT-6.3 Astra**: 69 个回合，输入 3,873,893 Token，输出 24,744 Token（5,766 推理），3.36 美元，1,135 秒。
* **Claude Fable 5.2**: 254 个回合，输入 26,901,361 Token，输出 328,584 Token（232,959 推理），32.67 美元，3,197 秒。

### 修复真实 Bug

我在过去几次对比中都包含了这个 Bug 测试，而 Astra 仍然占据着前两名。GPT-6.2 Astra 以 55 分保持最高分，GPT-6.3 Astra 以 53 分紧随其后。Fable 5.2 的表现则没那么好。它的最终得分为 38 分。Fable 5.2 完全修复了 13 个 Bug 中的 2 个，而 GPT-6.3 Astra 完全修复了 5 个。

除了修复的 Bug 比 Astra 少之外，Fable 5.2 还破坏了之前正常运行的功能。它的其中一个修复改变了一个项目原本已经通过的测试的结果，因此它失去了我给予“保持现有行为不变”的所有 9 分。GPT-6.3 Astra 没有破坏任何东西。

与该测试中的大多数其他模型运行情况类似，两个模型都告诉我它们已经修复了所有 13 个 Bug，但实际上并没有。Fable 5.2 还声称现有的测试仍然通过了，但事实并非如此。

其他两个测试中显示的成本趋势在这里同样适用。Fable 5.2 在这里花费了 276 个回合和 39.65 美元，是 GPT-6.3 Astra 花费的 12 倍多。

数据：

* **GPT-6.3 Astra**: 64 个回合，输入 3,548,021 Token，输出 23,534 Token（4,400 推理），3.15 美元，804 秒。
* **Claude Fable 5.2**: 276 个回合，输入 32,920,988 Token，输出 360,075 Token（253,443 推理），39.65 美元，5,312 秒。

## 结果

| 测试项目 | GPT-6.3 Astra | Claude Fable 5.2 |
| --- | --- | --- |
| 发布流水线（88分） | 87 | 86 |
| 内部规则（91分） | 81.7 | 84.6 |
| 修复真实 Bug（67分） | 53 | 38 |
| 总分（246分） | 221.7 | 208.6 |
| 回合数 | 143 | 549 |
| 输入 Token | 7,510,746 | 60,432,687 |
| 输出 Token | 51,504 | 709,375 |
| 成本 | $6.79 | $73.81 |
| 时间 | 1,994 s | 8,722 s |

GPT-6.3 Astra 通过做更少的事情赢得了这场复赛。Fable 5.2 在每个测试中都付出了多得多的努力，但它只在代码风格上得到了回报。在其他所有方面，GPT-6.3 Astra 都以极低的一小部分成本获得了相同或更好的结果，这完全符合 OpenAI 的预期。

### 我的看法

我带着这场复赛会很胶着的预期开始测试，因为上次就是这样。但结果并非如此。GPT-6.3 Astra 是当之无愧的赢家。Fable 5.2 运行时间长得多，使用的 Token 也多得多，但它并没有产出更好的结果。如果你在这些测试类似的工作中面临 GPT-6.3 Astra 和 Fable 5.2 的抉择，我会选择 GPT-6.3 Astra。

#### 其他近期 AI 模型对比

这篇文章 [GPT-6.3 Astra vs. Claude Fable 5.2: One wins the rematch at one-tenth the cost](https://thenewstack.io/gpt-6-3-astra-vs-claude-fable-5-2/) 最初发布于 [The New Stack](https://thenewstack.io)。