<!--
title: Project C2 是如何工作的
cover: https://cdn.thenewstack.io/media/2026/11/ad6fe451-img_5814-1024x768.jpg
summary: AWS发布了Project C2服务，利用大语言模型为代码编写数学证明，以捕捉顶尖模型也难以发现的罕见可靠性漏洞，目前已在开源项目和内部服务中发现800多个Bug。
-->

AWS发布了Project C2服务，利用大语言模型为代码编写数学证明，以捕捉顶尖模型也难以发现的罕见可靠性漏洞，目前已在开源项目和内部服务中发现800多个Bug。

> 译自：[How Project C2 works](https://thenewstack.io/aws-c2-automated-reasoning/)
> 
> 作者：Frederic Lardinois

AWS 于周一宣布推出 Project C2，这是一项使用大语言模型为代码编写数学证明的服务，旨在捕捉公司所说的连当今最好的前沿模型也会漏掉的罕见 Bug。

AWS 表示，它已经使用 C2（Code Confidence 的缩写）在 22 个受欢迎的开源项目中找到了 800 多个 Bug。它也在针对自身的服务（如 Amazon Aurora、Amazon DynamoDB 和 Amazon Elastic Block Store (EBS)）运行该系统。

不过就目前而言，你可能无法用它测试自己的代码。现阶段只有少数客户能够访问。

### 用证明代替测试

在发布会上，AWS 杰出工程师 Marc Brooker 和首席应用科学家 Soonho Kong（曾参与微软研究院 Lean 定理证明器早期版本的研发）指出，运行 Paxos 共识协议的三台机器之间的一轮协商，可能会以 90,000 多种不同的顺序展开。再加上丢包和重试，这个数字会呈指数级增长。他们认为，这远远超出了任何开发者或模型能够推理的范围。

“就像我们无需尝试所有可能的三角形就能知道勾股定理的证明是正确的一样，这种方法编写的证明可以推广到所有排序，而无需一一尝试，”他们写道。

## Project C2 是如何工作的

C2 首先通过阅读项目的代码和文档来弄清楚系统应该做什么。然后，它试图证明代码实际上做到了这一点。

当证明失败时，C2 要么改进对系统的理解，要么如果确实存在不匹配，则标记一个 Bug。

为了完成这个过程，它随后还会编写一个触发该 Bug 的测试、评估其严重性，并起草一个它也证明是正确的修复方案。

AWS 表示，它已经在自身的底层架构上花了大约十年时间使用自动化推理，并且在今年早些时候，例如通过 [Kiro 的需求分析功能](https://thenewstack.io/kiro-requirements-analysis-automated-reasoning/)将该技术带给了开发者。

### 安全扫描器与模拟器

过去一年推出的绝大多数 AI Bug 猎手都专注于安全领域。

Anthropic 的 Claude Security、OpenAI 的 Codex Security（原名 Aardvark）以及 Google DeepMind 的 CodeMender，大都依赖于让模型对代码进行推理，模仿安全研究人员的工作——只是速度更快。

C2 正在尝试不同的方法，值得注意的是，它在解决不同类别的问题。

AWS 明确指出，这些并非攻击者利用的那类漏洞，而是倾向于隐藏在很少运行的错误和失败处理代码中的可靠性 Bug。

一个可能更好的对比工具也许是 [Antithesis](https://antithesis.com/)，这是一家在确定性虚拟机监测程序（hypervisor）中运行整个分布式系统并注入故障直到某些东西崩溃的初创公司。AWS 认为，测试仅涵盖它探索的排序，而证明则涵盖了所有排序。

etcd [已经在 Antithesis 上运行了其稳健性测试](https://thenewstack.io/how-etcd-solved-its-knowledge-drain-with-deterministic-testing/)，AWS 强调的一个 Bug（虽然没有命名该项目）与 Brooker 在 11 月初[向 etcd 提交的一个问题](https://github.com/etcd-io/etcd/issues/22714)相吻合。在批处理中期失去状态的领导者可以继续撤销客户端已经与新领导者续签的租约。

AWS 强调的另一个例子涉及一个内存数据库，它在成功重试后清除了磁盘错误标志，尽管在 Linux 上，该重试并不能保证先前的写入已经到达磁盘。

### 发现 Bug 是最简单的一部分

更大的瓶颈可能在接收端。Anthropic 表示，它已在 680 个开源项目中披露了 5,087 个漏洞，但截至 11 月初，[其中只有 629 个得到了修补](https://red.anthropic.com/2026/cvd/)