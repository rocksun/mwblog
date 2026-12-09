<!--
title: 400万Token仅需40美分：RAG的经济学彻底变了
cover: https://cdn.thenewstack.io/media/2026/12/d9a68eb1-public-domain-vectors-eqb7lo7cpe4-unsplash-1-scaled.jpg
summary: Subquadratic推出拥有400万Token上下文窗口的推理模型Savant，每百万输入Token仅需0.10美元。超低成本和线性扩展特性大幅简化了基础设施，彻底改变了RAG和长文本推理的经济学。
-->

Subquadratic推出拥有400万Token上下文窗口的推理模型Savant，每百万输入Token仅需0.10美元。超低成本和线性扩展特性大幅简化了基础设施，彻底改变了RAG和长文本推理的经济学。

> 译自：[4 million tokens for 40 cents — the economics of RAG just changed](https://thenewstack.io/subquadratic-savant-context-window/)
> 
> 作者：Amanda Caswell

**长上下文推理的经济学塑造了开发者架构AI智能体的方式。** 更便宜的数百万Token推理可以减少模型外部的上下文管理，简化开发者需要维护的基础设施。

周三，Subquadratic宣布正式推出 SubQ Savant，这是一个拥有400万Token上下文窗口的推理模型，填充未缓存输入的成本约为40美分。该公司对每个百万输入Token收费0.10美元，每个百万输出Token收费0.50美元，每个百万已缓存输入Token收费0.01美元，无论提示词长度如何。

> “向取代基于 Transformer 的 LLM 迈出了大步。”

Subquadratic 联合创始人兼首席执行官 [Alex Whedon](https://www.linkedin.com/in/alexander-whedon/) [在 X 上将 Savant 描述为](https://x.com/alex_whedon/status/2128158992551587996)“向取代基于 Transformer 的 LLM 迈出了大步”，并鼓励开发者开始进行“contextmaxxing（上下文最大化）和 tokenmaxxing（Token最大化）”。

## 400万Token上下文窗口

根据 Subquadratic 的数据，Savant 在 400万Token 的 RULER 测试中达到了 92.6% 的准确率，未缓存输入的平均首Token响应时间为 45 秒，而在 100万Token 时则为 10.28 秒。

Subquadratic 在 [5月宣布的 1200万Token上下文窗口](https://thenewstack.io/subquadratic-12-million-context-window/) [目前仍是一项研究成果](https://docs.subq.ai/using-the-api/savant-faq/)。开发者可以通过该公司的 [OpenAI 兼容 API](https://docs.subq.ai/using-the-api/models/) 使用 `subq-savant-1.4` 访问 Savant，并支持函数调用和结构化输出。

## 线性扩展，更低计算量

Savant 建立在该公司的 [Subquadratic Sparse Attention (SSA) 架构](https://thenewstack.io/subquadratic-sparse-attention-no-attention/)之上，该架构根据内容动态选择用于注意力的 Token 位置。

根据 Subquadratic 的说法，Token选择和注意力计算都随序列长度线性扩展。在 400万Token下，稠密分组查询注意力（dense grouped-query attention）在预填充期间每个注意力层需要的浮点运算次数是 SSA 的 575 倍。

Subquadratic 告诉 *The New Stack*，在所有支持的上下文长度中，注意力机制占 Savant 延迟的比例不到 20%。该公司表示，在 100万Token时，即使采用 DeepSeek 的稀疏注意力等架构，注意力机制仍然主导着延迟。

Whedon 在 [7月的采访中](https://thenewstack.io/subquadratic-sparse-attention-no-attention/)告诉 *The New Stack*：“文本的每一个 Token 都被模型看到了。只是它没有与文本的其他每个 Token 进行冗余比较。”

Subquadratic 直接在数百万Token的序列上训练 Savant，而不是依赖于从较短上下文中进行泛化。研究人员使用基于图的合成数据生成器来构建具有程序化可验证答案的文档，这些答案需要模型综合输入中的证据。

根据公司报告的结果，Savant 在 128,000 Token的 RULER 测试中得分为 98%，其性能下降大都发生在 200万Token之后。该模型在 LongBench V2 上的得分为 68%，在 Artificial Analysis 的长上下文推理基准 AA-LCR 上的得分为 84.5%。

> “团队将保留所有内容，只有在有理由时才进行修剪，而不是为了负担得起模型而修剪。”

对于适合 Savant 上下文窗口的工作负载，该公司预计大部分专门用于上下文管理的基础设施将变得不再必要。

Subquadratic 告诉 *The New Stack*：“压缩、摘要和驱逐的存在是因为保留一切的成本太高了，并且每一个操作都在模型知道自己是否需要它之前就丢弃了信息。”

围绕较小上下文窗口设计现有工具链仍需调整。

该公司表示：“团队将保留所有内容，只有在有理由时才进行修剪，而不是为了负担得起模型而修剪。”

## 幻觉的权衡

Subquadratic 的研究人员发现，当 Savant 遇到模糊或不充分的证据时，往往会陷入推理循环。一种 Token 级别的偏好优化技术帮助模型跳出了这些循环，但却增加了幻觉，因为 Savant 有时在获得足够回答的证据之前就停止了搜索。

为了解决这个问题，研究人员开发了一种称为能力锚定校准（competence-anchored calibration）的技术，通过在训练期间进行重复响应采样来估计模型回答问题的能力。他们将其与偏好优化和强化学习结合起来，对错误答案的惩罚力度大于适当的弃权。

该公司的发布材料并未量化幻觉的增加或其校准技术的有效性。

## 缓存改变了计算方式

在每次调用近 400万输入Token的情况下，如果不进行缓存，100次请求的输入费用约为 40 美元；如果在第一次请求后完全命中缓存，则为 4.36 美元。

随着后续轮次扩展上下文，Savant 会自动缓存智能体历史记录中未更改的前缀。

> “更改上下文早期的内容，其后的所有内容都会被重新计算，这也是停止压缩的又一个理由。”

Subquadratic 告诉 *The New Stack*：“更改上下文早期的内容，其后的所有内容都会 be 重新计算，这也是停止压缩的又一个理由。”

该公司尚未确定全上下文推理和 RAG 之间的通用经济交叉点，因为计算取决于语料库大小和查询量。

该公司表示：“当语料库适合 Savant 的 400万Token窗口时，给模型提供所有内容更简单，而且以这些价格计算，它的成本可能比运行检索基础设施还要低。”

根据 Subquadratic 的说法，对于执行简单查找的大型语料库和高容量应用程序，检索仍然是有意义的。该公司尚未公布与传统 RAG 管道的端到端成本比较。

## 前沿模型的上下文层

Subquadratic 告诉 *The New Stack*，开发者已经在 Claude Code 和 OpenCode 等现有工具链中，将 Savant 用作由 Claude Opus 5.5 等模型编排的并行工作线程。

该公司还希望 Savant 承担工程师目前大部分仍需自己管理的上下文密集型工作，特别是跨会话的长期记忆、规划和代码审查。