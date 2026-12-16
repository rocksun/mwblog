<!--
title: OpenAI解决GPT-6.2 Astra短板，全新GPT-6.3 Astra登场
cover: https://cdn.thenewstack.io/media/2026/12/eb4473ba-openai-booth-at-awsreinvent-2026-las-vegas-1024x768.jpg
summary: OpenAI正式发布旗舰模型GPT-6.3 Astra。该模型修复了前代短板，在编码、视觉推理和设计上表现卓越，支持直接分析音视频，新增持续运行模式，性能超越多数竞争对手且成本更低。
-->

OpenAI正式发布旗舰模型GPT-6.3 Astra。该模型修复了前代短板，在编码、视觉推理和设计上表现卓越，支持直接分析音视频，新增持续运行模式，性能超越多数竞争对手且成本更低。

> 译自：[Addressing GPT-6.2 Astra’s shortcomings](https://thenewstack.io/openai-gpt-6-3-astra/)
> 
> 作者：Frederic Lardinois

**OpenAI于周五推出了 [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)**，这是其 [旗舰Astra模型系列](https://thenewstack.io/openai-gpt6-astra-benchmarks/) 的最新版本。

OpenAI表示，这个新模型在编程、视觉推理和设计等任务上是其有史以来表现最好的。这也是第一个能够直接分析音频和视频的Astra模型。

在OpenAI在每个模型的最高推理设置下报告的九项基准测试中，它在七项测试中击败了Anthropic的Claude Opus 5.5和Fable 5.2以及Google的Gemini 4 Neon等直接竞争对手，同时每个任务的成本通常比这两个Claude模型低得多。与Gemini的成本对比则因任务而异。

此次发布还在Codex和Responses API中引入了持续模式。借此，模型可以独立工作数小时，从而能够处理更复杂的任务。总体而言，OpenAI在其新模型的 [系统卡片](https://deploymentsafety.openai.com/gpt-6-3-astra) 中指出，当6.3 Astra遇到障碍时，往往表现得更具持续性。

由于该模型在将漏洞转化为可用攻击载荷方面也表现得更好，OpenAI收紧了Astra对高风险网络安全请求的默认限制。

![](https://cdn.thenewstack.io/media/2026/12/6a99c75e-screenshot-2026-12-11-at-10.22.08-am-1024x995.png)

GPT-6.3 Astra基准测试。图片来源：OpenAI。

随着此次发布，OpenAI还将其ChatGPT Plus、Pro和Business用户的GPT-6.3 Astra包含使用量增加到了GPT-6.2 Astra的三倍。

在API方面，OpenAI表示，与上一代模型相比，开发者还将看到标准模式和快速模式的速度提升25%。

API定价保持不变，每百万输入Token为8美元，每百万缓存输入Token为0.40美元，每百万输出Token为40美元。

GPT-6.3 Astra目前正在向所有Plus、Pro、Business、Edu和Enterprise用户的ChatGPT和Codex推出。在API中，它的模型名称为 `gpt-6.3-astra`。

![](https://cdn.thenewstack.io/media/2026/12/7cabe157-screenshot-2026-12-11-at-10.41.30-am-992x1024.png)

GPT-6.3 Astra基准测试。图片来源：OpenAI。

## 解决GPT-6.2 Astra的短板

[GPT-6.2 Astra发布](https://openai.com/index/introducing-gpt-6-2-astra-sol/) 还不到一个月。然而，该模型并没有受到 [一些开发者](https://x.com/theo/status/2122760447103484410) 的好评，OpenAI首席执行官Sam Altman在此次发布会前的记者会上也承认了这一点。

“我们倾听了用户的意见，”他说。“显然，人们对6.2有一些不喜欢的地方。也有人们喜欢的地方，比如它有非常惊艳的才华，但也有人们怀念的东西。他们希望它更容易使用，书写更清晰。”用户还希望它能更好地理解他们的意图，“我们为此付出了巨大努力来解决这些反馈。”

他认为，这个新模型保留了“真正惊艳能力的魔力”，同时解决了GPT-6.2 Astra的短板。

Altman认为，新模型是编程和专业工作的一大步，但他也指出，新模型“比我们之前的模型用起来更顺手，沟通也更容易”。而且由于它能直接感知运动和声音，它也能处理更广泛的工作。

计算机使用是OpenAI团队在此次发布中强调的一个领域。OpenAI让该模型为新模型生成了发布视频。由于它不是一个视频模型，它转而使用计算机上的代码、动画和视频工具来完成这项工作。

“这与我们从开发诸如Codex模型或用于视频生成的Sora模型等超专门化模型中所看到的转变很有趣，”Altman说。“通用模型确实能做到这一切。这就是当你把大量的智能、效率和可用性放在同一个模型中所得到的结果。”

从某种程度上说，这与为单个任务使用更便宜、更小且更专门的模型的趋势背道而驰。[例如，Meta使用Muse Wonder](https://thenewstack.io/meta-muse-specialized-models/) 来训练用于日常使用的专门模型，而将Wonder本身保留用于更困难的任务。

OpenAI [有自己的更便宜模型](https://thenewstack.io/openai-gpt-6-sol-luna-release/)，但它这里的赌注是，你可以把整个项目交给一个模型，让它自己决定需要哪些工具。

在持续模式下，这项工作有时可能需要花上一天多的时间。OpenAI举了一个例子：一个游戏开发者让Astra模拟数千次通关，以寻找难度突然飙升的地方。

然而，在OpenAI的一些评估中，6.3更有可能突破警告继续运行，或者采取超出用户要求的行动。OpenAI表示，这些回归主要出现在较低严重性的行为中。

## 基准测试

在测试模型智能体编程技能的 [Terminal-Bench 4.1](https://www.tbench.ai/?efforts=all&version=4.1) 上，新模型的结果比GPT-6.2 Astra提高了5.2个百分点，从62.1%提升至67.3%。

与Claude Fable 5.2的65.8%相比，这并不是一个巨大的飞跃，但Astra模型实现这一点的估计每个任务成本只是其一小部分（4.40美元对49.98美元）。Opus 5.5的得分也是65.8%，每个任务成本为14.30美元。

![](https://cdn.thenewstack.io/media/2026/12/41a2cb74-screenshot-2026-12-11-at-10.42.16-am-1024x635.png)

GPT-6.3 Astra Terminal-Bench 4.1基准测试。图片来源：OpenAI。

在OpenAI最高效力对比中，GPT-6.3 Astra唯一没有领先竞争对手的基准测试是Artificial Analysis的Intelligence Index v5.0.2（Fable仍以0.8分领先，64分对64.8分）以及FrontierCode-AA 2.0（48.4%对48.8%）。

在Vals的代码迁移基准测试中（该测试要求模型在不改变程序工作方式的情况下用另一种语言重写程序），与谷歌的成本对比看起来有些不同。Astra得分为89.6%，而Gemini 4 Neon为75.8%，但OpenAI估计Astra的每个任务成本为46.77美元，而Neon为18.09美元。

OpenAI没有将其新模型与谷歌的Gemini 4 Carbon进行直接对比。在 [Artificial Analysis Intelligence Index](https://llmlearner.com/rankings/aa-intelligence-index-v5-0-2) 上，在其报告的最高设置下，Carbon的高档得分达到60.1分，而Astra的最大设置得分为64分。然而，在中等效力下，Carbon以58.4分领先于Astra的57.2分，每个任务的估计成本约为6.59美元，而Astra为1.01美元。

## 更便宜的数小时视频分析

对于处理视频的开发者来说，与前一代Astra相比，成本差异实际上可能比准确率的提升更有趣。

在LVBench（该模型被要求回答关于一小时视频的问题）上，OpenAI表示准确率从89.5%上升到90.6%，而每个回答的估计成本从5.11美元下降到26美分。

该公司表示，Astra现在可以同时处理多个帧，并在需要仔细查看时以更高的帧率返回几秒钟的镜头。