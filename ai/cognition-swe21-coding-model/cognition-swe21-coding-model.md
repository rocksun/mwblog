<!--
title: Cognition 发布 SWE-2.1 编码模型，Terminal-Bench 得分实现翻倍
cover: https://cdn.thenewstack.io/media/2026/11/bda10133-getty-images-tattxwnyfes-unsplash-1024x512.jpg
summary: Cognition发布最新自研编码模型SWE-2.1，其Terminal-Bench跑分较前代翻倍。该模型采用强化学习训练，推出Cerebras芯片加速的极速版及专注网络安全的Cyber版，并在Devin平台限时免费提供。
-->

Cognition发布最新自研编码模型SWE-2.1，其Terminal-Bench跑分较前代翻倍。该模型采用强化学习训练，推出Cerebras芯片加速的极速版及专注网络安全的Cyber版，并在Devin平台限时免费提供。

> 译自：[SWE-2.1 doubles its predecessor’s Terminal-Bench score](https://thenewstack.io/cognition-swe21-coding-model/)
> 
> 作者：Ritoban Mukherjee

**本周，[Cognition](https://thenewstack.io/cognition-devin-automated-engineering/) 发布了 [SWE-2.1](https://cognition.com/blog/swe-2-1)**，这是其最新推出的自研编码模型，基于 Moonshot AI 的开源权重模型 [Kimi K3](https://thenewstack.io/kimi-k3-open-weights/) 通过强化学习（RL）训练而成。该公司表示，在从 Terminal-Bench 4.1 到 FrontierCode 2.0 等广泛的基准测试中，SWE-2.1 相比前代 SWE-2 模型展现出了巨大的提升。

SWE-2.1 的发布还包含一个 Ultrafast（极速）版本，在 Cerebras 芯片上以 10 倍的速度运行相同的模型，将速度从每秒 60 个 Token 提升至 600 个 Token。Cognition 还发布了 SWE-2.1 Cyber，这是一个专用的网络安全变体，具有更宽松的安全防护机制，作为 Devin Security 常规扫描的模型正在推出。

这是 Cognition 在过去 11 周内发布的第三个模型，紧随 9 月 10 日的 SWE-2 和 11 月 4 日的 [SWE-2 Flash](https://thenewstack.io/cognition-flash-private-weights/) 之后。虽然 SWE-2.1 在所有基准测试中仍然落后于 Claude Opus 5.5，但这些结果表明，相对于前沿模型，其质量有了显着提升。对于所有 Devin Pro、Max 和 Teams 订阅者，它在 12 月 8 日之前也可以在 Devin Desktop 和 Devin CLI 中免费使用。

## SWE-2.1 的 Terminal-Bench 得分较前代翻倍

自上次发布模型以来，Cognition 表示其已扩大了强化学习训练环境，涵盖短期和长期任务，重点关注科学、性能工程和网络安全。该公司声称，它还改进了后训练算法，以控制输出长度并减少曾经导致训练失去平衡的振荡。

Cognition 在公告中表示，这些综合改进显著提高了 SWE-2.1 与 SWE-2 相比的基准测试分数。该公司发布了一张表格，展示了该模型的更新基准测试分数与先前模型和前沿替代模型的对比：

| **Benchmark** | **SWE-2.1** | **SWE-2** | **Kimi K3.1** | **Claude Opus 5.5** |
| --- | --- | --- | --- | --- |
| Terminal-Bench 4.1 | 50.0 | 24.2 | 59.7 | 65.8 |
| FrontierCode 2.0 | 41.3 | 24.1 | 19.9 | 47.3 |
| ProgramBench | 44.0 | 17.0 | 31.5 | 65.0 |
| SWE Marathon v1.2 | 54.9 | 32.5 | 38.8 | 73.1 |

*表格数据由 [*Cognition*](https://cognition.com/blog/swe-2-1) 提供*

尽管作为开源权重模型的焦点微调版本，SWE-2.1 展现出了潜力，但在所有基准测试得分上，它仍然落后于 Claude Opus 5.5。其自身基础模型的更新版本 Kimi K3.1 甚至在 Terminal-Bench 上表现优于它。

## **基准测试的局限性与测试套件差异**

某些怀疑态度也是合理的，因为这些数字来自公司自身的测试，尚未经过独立重复验证。FrontierCode 2.0 是 Cognition 自己的基准测试，而其余则是独立开发的。此外，SWE-2.1 和诸如 Kimi K3.1 等开源权重模型在测试期间运行在 Devin CLI 测试套件上，而前沿模型则是在开发人员首选的测试套件上进行测试的。

## Cognition 宣布推出 SWE-2.1 Ultrafast 和 Cyber 变体

Cognition 的速度图表显示，标准 SWE-2.1 模型的速度为每秒 60 个 Token，其较小的兄弟版本 SWE-2 Flash 的速度为每秒 200 个 Token。

但通过与 AI 芯片制造商 Cerebras 的合作，该公司能够以每秒 600 个 Token 的速度在更快的硬件上运行相同的模型。该公司在 [LinkedIn](https://www.linkedin.com/posts/cognition-ai-labs_today-were-releasing-swe-21-our-latest-activity-7531072291921739776-I6rw) 和 [X](https://x.com/cognition/status/2125305684698804673) 上发帖，将此变体称为 SWE-2.1 Lightning，但在发布公告和 Devin 文档中称其为 Ultrafast。

Cognition 还宣布了一个专用的 Cyber 变体。它是 SWE-2.1 模型的调整版本，对潜在有害活动的防护措施更加宽松，旨在用于防御性安全工作。SWE-2.1 Cyber 正在推出，以为 Devin Security 上的常规扫描提供动力，而深度扫描则依赖于 Claude Mythos 等前沿网络安全模型。

SWE-2.1 在 ExploitBench 上得分为 80%，而 SWE-2 模型的得分为 36.1%。与前沿网络安全模型相比，这是一个重大飞跃，其中 Claude Opus 5.5 得分为 91%，只有 GPT-6.2 Sol 取得了 100% 的完美分数。该模型在 ExploitGym 任务上的成功率也是 SWE-2 的两倍，总成功率为 27.3%，而 Claude Opus 5.5 为 34.5%，Gemini 4 Neon 为 47.9%。

## 如何立即访问 SWE-2.1

SWE-2.1 和 SWE-2.1 Ultrafast 现已在 Devin Cloud、Devin Desktop 和 Devin CLI 上线。该公司还表示，对于 Devin Pro、Max 和 Teams 订阅者，SWE-2.1 在 Devin Desktop 和 CLI 中将保持免费，直到 12 月 8 日；在此之后直到 2027 年 1 月 30 日将保持每百万输入 Token 0.50 美元、每百万输出 Token 2.50 美元的优惠价格，届时将开始执行每百万输入 2 美元、每百万输出 10 美元的标价。

> “……你有两周的免费时间来全面测试 SWE-2.1 是否可以替代前沿编码 LLM 来处理你的日常工单。”

如果你是 Devin Pro、Max 或 Teams 订阅者，你有两周的免费时间来全面测试 SWE-2.1 是否可以替代前沿编码 LLM 来处理你的日常工单。SWE-2.1 Ultrafast 也作为付费选项在各大 Devin 平台上提供，定价为[每百万输入 Token 5 美元](https://docs.devin.ai/desktop/models)，每百万输出 Token 25 美元。同时，SWE-2.1 Cyber 目前仅限于通过 Devin Security 执行的常规扫描。