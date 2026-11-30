<!--
title: Confluent 借助 AI 花费 3 个月将 Kafka Java 客户端用 Rust 重写，中途不得不推倒重来
cover: https://cdn.thenewstack.io/media/2026/11/028e7f98-getty-images-7ag-cmu7_fw-unsplash-1024x682.jpg
summary: Confluent 团队利用 AI 智能体花费近三个月时间，将 Apache Kafka 的 Java 客户端翻译成了 Rust 版本。尽管中途曾推倒重来并解决了隐藏的性能问题，但该团队最终成功建立了多智能体工作流，并计划实现非 Java 客户端的持续自动翻译与更新。
-->

Confluent 团队利用 AI 智能体花费近三个月时间，将 Apache Kafka 的 Java 客户端翻译成了 Rust 版本。尽管中途曾推倒重来并解决了隐藏的性能问题，但该团队最终成功建立了多智能体工作流，并计划实现非 Java 客户端的持续自动翻译与更新。

> 译自：[Confluent spent 3 months rewriting Kafka’s Java client in Rust with AI](https://thenewstack.io/confluent-kafka-rust-agents/)
> 
> 作者：Amanda Caswell

**Confluent 花费了近三个月的时间，使用 AI 编码智能体将 Apache Kafka 的 Java 客户端翻译成了 Rust。** 工程师们抛弃了他们的第一个实现版本，发现了那些在自动化测试中漏掉的性能问题，最终确定了一个多智能体工作流，他们相信该工作流可以在 Kafka 演进的同时，保持非 Java 客户端与 Kafka 的同步。

这项工作于周二在 Confluent 首席工程师兼 Apache Kafka 提交者 [Andrew Schofield](https://www.linkedin.com/in/andrewjschofield/) 撰写的[技术博客文章](https://developer.confluent.io/blog/using-agentic-ai-to-create-non-java-clients)中进行了详细介绍，它始于 Anthropic 的 Claude Opus 4.6，并经历了多次模型升级。此后，Confluent 发布了其首个从 Apache Kafka 4.4.0 翻译而来的正式版 [Rust 客户端](https://docs.confluent.io/kafka-clients/rust/current/overview.html)，并同时预览了新的 Python 客户端。

> 工程师们将代表数月开发的 191 个上游 Kafka 提交应用到翻译后的代码库中，耗时不到两个工作日。

工程师们将代表数月开发的 191 个上游 Kafka 提交应用到翻译后的代码库中，耗时不到两个工作日。Confluent 计划构建一个持续翻译流水线，使其非 Java 客户端与未来的 Kafka 版本保持一致。

## Kafka 的 Java 客户端问题

Apache Kafka 仅提供一个 Java 客户端，然而 Confluent Cloud 处理的来自非 Java 客户端的连接几乎同样多。Confluent 现有的非 Java 客户端依赖于 librdkafka，其线程和内存管理与 Java 实现不同。

拥有 100 多名活跃的 Kafka 贡献者，且每个版本通常有 20 多个 Kafka 改进提案，Confluent 希望通过 AI 辅助翻译直接从 Java 源代码派生出非 Java 客户端，并通过共享的 Rust 核心保持功能一致。

## 三个智能体，一次翻译

两名工程师各自将大约 75% 的时间投入到这项实验中。在两周内，他们拥有了一个没有安全连接的可运行的 Rust 生产者。TLS 和身份验证紧随其后，在第四周完成，而一个基本的消费者在第六周开始运行。

> 经过几周后，团队废弃了最初的翻译，并带着更具体的指令重新开始。

智能体经常向工程师寻求关于 Kafka 架构的指导。经过几周后，团队废弃了最初的翻译，并带着更具体的指令重新开始。

在 Confluent 的翻译工作流中，项目经理智能体协调行动者（Actor）和批评者（Critic）。工程师批准里程碑和阶段计划，并在架构决策上发表意见，例如将 Java 线程映射到 Tokio 任务。

行动者和批评者通过 Git 进行通信。行动者提交翻译后的代码，并处理批评者的发现，直到不再提出其他问题为止。Schofield 表示，审查周期通常需要大约五次迭代。

## 当测试无论如何都能通过时

尽管生成的代码通过了翻译后的 Kafka 测试，但性能测试揭示了网络循环每次迭代时都有一个 sleep 操作。

随后，Confluent 精简了其翻译指令，以指定预期的行为，而不是仅仅依赖原始源代码和翻译后的测试。仅靠通过测试并不足以[验证智能体生成代码的质量](https://thenewstack.io/ship-code-without-verification/)。

在智能体翻译代码的同时，工程师们与 Rust 专家合作设计接口，在不将 Java 约定强加给 Rust 开发者的情况下保持 Kafka 的兼容性。团队经历了六个候选设计，以确保 Rust 核心能够处理超时，而不会干扰其他语言运行时中的信号处理。

## 迈向持续的 Kafka 翻译

当 Apache Kafka 4.4.0 发布时，团队选择将其现有的 Rust 实现更新到最新版本，而不是从头开始。合并 191 个上游提交花费不到两个工作日。

Confluent 尚未证明随着 Kafka 的演进，它是否能够保持多个客户端实现的同步，或者工程师在这过程中需要做多少工作。Schofield 预计持续翻译流水线将在 2027 年年中开始承担这项工作。

源代码在 [Apache License 2.0](https://github.com/confluentinc/kafka-clients/tree/master/rust) 下可用。虽然 Confluent 加入了[更广泛的智能体驱动的 Rust 重写浪潮](https://thenewstack.io/github-copilot-anthropic-rust-migration/)，但其目标是在后续的 Kafka 版本中维护翻译后的代码。

> “快速获取代码只是开始；使其在不同语言中都有用才是真正的工程工作。”

Schofield 写道：“快速获取代码只是开始；使其在不同语言中都有用才是真正的工程工作。”