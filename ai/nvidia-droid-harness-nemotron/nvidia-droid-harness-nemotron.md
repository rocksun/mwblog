<!--
title: 捕获可复现的智能体故障
cover: https://cdn.thenewstack.io/media/2026/11/896468a0-getty-images-4oky858elvi-unsplash-1024x576.jpg
summary: 英伟达利用Factory的Droid编码智能体工具生成了约2万行训练数据，用于优化Nemotron模型。通过结合PivotRL强化学习方法和多样化的环境配置，英伟达成功捕捉并修复了智能体故障，显著提升了模型在Terminal-Bench上的得分。
-->

英伟达利用Factory的Droid编码智能体工具生成了约2万行训练数据，用于优化Nemotron模型。通过结合PivotRL强化学习方法和多样化的环境配置，英伟达成功捕捉并修复了智能体故障，显著提升了模型在Terminal-Bench上的得分。

> 译自：[Capturing reproducible agent failures](https://thenewstack.io/nvidia-droid-harness-nemotron/)
> 
> 作者：Amanda Caswell

**英伟达利用 Factory 的 Droid 编码智能体工具生成了大约 20,000 行**训练后数据，用于其在 6 月发布拥有 5500 亿参数的开源模型 [Nemotron 3 Ultra](https://thenewstack.io/nvidias-best-model-is-now-live/)。

## 捕获可复现的智能体故障

在周三的一份[案例研究](https://factory.com/case-studies/nvidia)中，Factory 详细介绍了英伟达如何在隔离网络（air-gapped network）内部署 Droid，并通过检测工具来捕获模型在训练后阶段中指令遵循、工具调用和错误恢复方面的可复现故障。

Droid 依赖 Nemotron 在整个执行过程中维护结构化的任务计划。Factory 发现工具调用和参数格式化方面存在问题，并且模型在未[从错误中恢复](https://thenewstack.io/harness-engineering-coding-agents/)的情况下继续工作。

Factory 还对照包括 Legacy Bench 在内的专有数据集评估了 Nemotron，以隔离不成功任务执行背后的各个决策。

> “Factory 与我们合作分析了这些轨迹，以改进模型的规划、工具使用和错误恢复。”

英伟达 Nemotron 训练后应用研究总监 [Jian Zhang](https://www.linkedin.com/in/jian-zhang-10383a98/) 在案例研究中表示：“Factory 与我们合作分析了这些轨迹，以改进模型的规划、工具使用和错误恢复。”

## PivotRL 带来了什么改变

英伟达转向了 [PivotRL](https://arxiv.org/abs/2603.21383?)，这是一种在 3 月份引入的强化学习方法，它根据现有监督微调轨迹中的关键决策来训练模型，而无需付出完整多轮 rollout 的高昂代价。其奖励机制评估的是操作是否达到了预期的结果，而不是它是否与参考示例相匹配。

> 在智能体编码任务上，PivotRL 实现了与端到端强化学习相当的准确率，且 rollout 轮数仅为其四分之一。

在智能体编码任务上，PivotRL 实现了与端到端强化学习相当的准确率，且 rollout 轮数仅为其四分之一。

在四个智能体领域中，PivotRL 在相同数据集上的表现平均比标准监督微调高出 4.17%，在域外非智能体任务上高出 10.04%。英伟达此前已将 PivotRL 整合到 Nemotron 3 Super 的生产级训练后阶段。对于 Ultra，该公司将更新后的检查点返回给 Factory 以进行进一步评估。

## 防范工具套件过拟合

英伟达改变了 Droid 的配置，并结合了来自多个智能体环境的数据，以降低工具套件特定过拟合（harness-specific overfitting）的风险。

该公司的 [NeMo RL 文档](https://github.com/NVIDIA-NeMo/RL/blob/main/docs/guides/nemotron-3-ultra.md)详细介绍了一个多阶段管道，该管道将强化学习与可验证奖励、人类反馈和多教师在线蒸馏（multi-teacher on-policy distillation）结合起来。终端使用训练配置包括 OpenCode、Codex 以及与 Droid 特定的 PivotRL 数据一起被识别为 `agent006` 的环境。

蒸馏过程将跨不同技术领域训练的教师模型的能力转移到学生模型中。英伟达已经发布了其[强化学习混合数据集](https://huggingface.co/datasets/nvidia/Nemotron-RL-Ultra-Training-Blends?)以及在 GB200 NVL72 硬件上重现该管道的说明。

> Nemotron 3 Ultra 的 Terminal-Bench 2.0 得分从 38.5% 提高到 49%……

据 Factory 称，Nemotron 3 Ultra 的 Terminal-Bench 2.0 得分从 38.5% 提高到了 49%，而 Nemotron 3.5 Super VL 的初步检查点在 Terminal-Bench 2.1 上从 52.11% 提高到了 60.4%。

Factory 尚未发布消融研究来隔离其对任一基准测试提升的贡献，也没有公开单个工具使用故障的前后错误率。

在对谷歌 Gemini 4 Neon 的评估中也浮现出了依赖工具套件的性能提升，该模型[在谷歌的 Antigravity 工具套件内部表现明显更好](https://thenewstack.io/gemini-neon-antigravity-harness/)。

## 训练针对特定工具套件的适配器

Hugging Face 的 Harness Hub 团队在 11 月 6 日的[技术文章](https://huggingface.co/blog/harness-hub/harness-adapters)中采取了不同的方法。该团队使用强化学习为 Pi、OpenCode 和 Hermes 训练了单独的 LoRA 适配器，而无需修改工具套件或基础模型权重。

周二，Hugging Face 首席执行官 [Clem Delangue](https://www.linkedin.com/in/clementdelangue/) [在 X 上发文](https://x.com/ClementDelangue/status/2122784279604383914)称，针对 Pi 优化的 Qwen 3.8 27B 版本将其 Terminal-Bench 2.1 得分从 39.5% 提高到 55.8%，并将每个任务的工具调用次数减少了 55% 到 62%。

该团队还开发了 safeagents，这是一个基于规则的代理，用于检查工具调用以防止训练期间的奖励攻击（reward hacking）。

英伟达和 Hugging Face 均未发布可比评估来量化特定工具套件适配与多工具套件训练后阶段之间的性能和计算权衡。