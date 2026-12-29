<!--
title: 无需重新训练，Claude大幅提升开源AI智能体成功率
cover: https://cdn.thenewstack.io/media/2026/12/c826d2a4-bhautik-patel-cfsjuub_q-y-unsplash-1024x576.jpg
summary: Letta的FrontierMemory基准测试显示，通过使用Claude或Gemini生成的记忆，开源AI智能体Kimi在无需重新训练的情况下，任务通过率从原先的6.7%大幅跃升至最高77.8%。
-->

Letta的FrontierMemory基准测试显示，通过使用Claude或Gemini生成的记忆，开源AI智能体Kimi在无需重新训练的情况下，任务通过率从原先的6.7%大幅跃升至最高77.8%。

> 译自：[without retraining it](https://thenewstack.io/letta-frontiermemory-kimi-benchmark/)
> 
> 作者：Amanda Caswell

**月之暗面的 [Kimi K3.1 Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro) 在 [Letta 的 FrontierMemory 基准测试](https://frontiermemory.com/) 的 45 次试验中仅通过了 3 次，无论是否访问此前 800 个智能体对话的文本记录皆是如此。**

> 当 Letta 让 Kimi 负责生成自己的记忆时，该模型的表现实际上更差，在 45 次试验中仅通过了 2 次。

当 Letta 使用 Anthropic 的 Claude Opus 5.6 从相同的文本记录中生成记忆时，这个数字跃升到了 35。有趣的是，当 Letta 让 Kimi 负责生成自己的记忆时，该模型的表现实际上更差，在 45 次试验中仅通过了 2 次。

## “做梦”胜过“挖掘”

该公司于 [10 月推出了 FrontierMemory](https://thenewstack.io/letta-frontiermemory-agent-harness-benchmark/)，用于比较不同模型和框架从经验中学习的效果。该公司于 [周三更新了基准测试](https://frontiermemory.com/changelog/)，使月之暗面的开源权重模型成为其所有 15 项编程和知识工作任务的下游求解器。

> 对于每一个模型，Letta 都进行了三次测试——Kimi 在处理这 15 项任务时，每次都会获得一套全新的记忆。

全部 28 个模型都被给予长达六小时的时间，用于梳理文本记录以及使用 Letta Dream 分配给它们的成败结果。这家初创公司将这一过程称为 [“做梦”](https://thenewstack.io/anthropic-agent-memory-dreaming/)。对于每一个模型，Letta 都进行了三次测试——Kimi 在处理这 15 项任务时，每次都会获得一套全新的记忆。

为了给出官方的 FrontierMemory v1.2 排名，Letta 将 Kimi 的推理工作量设置为低，这使得结果对每个模型生成的记忆质量格外敏感。

## Awilix 版本之谜

例如，在 [Letta 改编自 DeepSWE 的其中一项任务中](https://frontiermemory.com/tasks/awilix-release-tier-implicit/)，智能体必须为 JavaScript 依赖注入库 Awilix 增加对异步初始化的支持。

虽然说明中详细介绍了如果其中一个服务启动失败，应如何以相反的顺序关闭服务，但完全没有提及更新软件包版本这一项，而这是 Letta 添加到测试验证程序中的一个要求。

为了弄清楚应该分配哪个特定的版本号，Kimi 需要在其元数据中查阅该项目的发布层级（release tier），然后需要根据以往版本的处理方式来拼凑出版本控制策略。

在使用由 Opus 5.6 或谷歌的 Gemini 4 Neon 生成的记忆时，Kimi 在三次尝试中成功通过了两次测试。

## 记忆的真实成本

在整个基准测试中，Kimi 借助 Gemini 的笔记通过了 45 次试验中的 26 次（即 57.8%）。[Letta 估计](https://frontiermemory.com/)，使用 Gemini 生成这些记忆平均每运行一次花费 28.70 美元，而使用 Opus 5.6 则高达 249.25 美元——正是这种巨大差异，使得[运行编程智能体的真实成本](https://thenewstack.io/coding-agent-harness-costs/)本身成了一个需要度量的问题。

> 与此同时，运行 Kimi 本身的成本大致相同，使用 Claude 的记忆平均每个任务 50 美分，使用 Gemini 的则为 54 美分。

与此同时，运行 Kimi 本身的成本大致相同，使用 Claude 的记忆平均每个任务 50 美分，使用 Gemini 的则为 54 美分。

本月早些时候，Letta 还发现，当 [Claude 和 Gemini 智能体](https://thenewstack.io/letta-multi-model-swarm/)作为多模型群集的一部分共同处理同一编程任务时，它们可以互补。