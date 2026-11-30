![abstract spiral](https://cdn.thenewstack.io/media/2026/11/5012e819-balaji-krishnamurty-airyna080uy-unsplash-1024x571.jpg)

**Z.ai于周一发布了GLM-5.4**，引入了一种Loop Transformer架构，该架构可多次执行相同的层，从而在不增加参数的情况下提高计算深度。

> 该公司声称，其拥有7500亿参数的模型可以匹敌拥有2万亿至3万亿参数模型的推理性能……

该公司声称，其拥有7500亿参数的模型可以匹敌拥有2万亿至3万亿参数模型的推理性能，尽管该公司尚未发布支持该比较的全尺寸基准测试。

该模型是通过继续训练 [GLM-5](https://arxiv.org/abs/2602.15763) 构建的，在推理过程中会运行两次由28层组成的共享块。Z.ai 开发该架构是为了应对严苛的[编程和智能体工作负载](https://thenewstack.io/5-key-trends-shaping-agentic-development-in-2026/)。

## 在不增加参数的情况下实现深度

Z.ai 选择修改预训练模型，因为先前的实验表明，从头开始训练的循环 Transformer 在给定相同预训练计算量的情况下，性能比传统模型更差。

在此规模下重复层会产生激活稳定性和注意力缓存方面的问题。Z.ai 引入了 per-token 门控来调节对残差流的更新，并防止激活范数在多次迭代中增长。

GLM-5.4 共享第一次迭代的 KV 缓存，并为第二次传递维护一个单独的滑动窗口，避免了在高达一百万个 Token 的上下文长度下复制整个注意力历史记录的内存成本。该模型还重复使用了迭代之间的稀疏注意力索引，Z.ai 表示这在其测试中对性能的影响微乎其微。

> Z.ai 开发了融合推理内核，以减少重复层执行期间的中间内存读写。

Z.ai 开发了融合推理内核，以减少重复层执行期间的中间内存读写。

## 30B 基准测试显示了什么

Z.ai 在 10 亿、40 亿、300 亿和 7500 亿参数规模上对该架构进行了测试，但详细的基准测试结果来自 300 亿参数的模型。

在这些测试中，尽管循环模型需要的训练计算量多出约 10%，但在数学、科学推理和长文本任务上，其表现优于同等大小的传统 Transformer。

在包括 MMLU-Pro 和 GPQA-Diamond 在内的基准测试中，该模型生成的输出 Token 也减少了 10% 到 14%。Z.ai 将较短的响应归因于在重复层内处理的推理，而不是通过额外生成的 Token 来处理。

## 从代码到机械臂

Z.ai 将其方法称为广义编程（Generalized Coding）。其 GLM-5.4 的演示包括构建带有物理和战斗系统的游戏、使用 GLSL 着色器创建 3D 环境，以及在 FreeCAD 中设计六轴机械臂。

在 [X 平台上的帖子](https://x.com/zixuanli_/status/2124900783871189064)中，Z.ai 负责人 [Zixuan Li](https://www.linkedin.com/in/zixuan-li-6bb818152/) 报告称，该模型在测试编写、代码 QA、功能开发、Bug 修复和基于终端的任务方面比 GLM-5.3 有所改进，不过该公司尚未发布底层的评估报告。

自发布以来，性能有所波动。Z.ai 声称在非高峰时段吞吐量高达每秒 200 个 Token，而在高峰流量时段则降至 70 到 80 个。

一位[开发者报告](https://x.com/smlay_ero/status/2124766657126256953)称，最初的速度为每秒 150 到 170 个 Token，随后在当天晚些时候报告速度降至每秒 40 到 50 个 Token 并出现流量错误。目前仍缺乏对推理延迟和成本的受控对比。

> Z.ai 还承认，GLM-5.4 可能会在通过任务进行推理时花费过多的时间。

Z.ai 还承认，GLM-5.4 可能会在通过任务进行推理时花费过多的时间。该公司正在探索自适应计算，以将额外的迭代限制在真正需要的 Token 上。

GLM-5.4 通过 GLM Coding Plan、ZCode 和 Z.ai Chat 提供，支持视觉功能并具有一百万个 Token 的上下文窗口。

这篇文章最初发布在 [The New Stack](https://thenewstack.io)，标题为 [Z.ai ran the same 28 layers twice — and claims its 750B model can rival a 3-trillion-parameter one](https://thenewstack.io/zai-glm54-loop-transformer/)。