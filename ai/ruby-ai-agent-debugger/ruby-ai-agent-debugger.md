<!--
title: 当AI编码智能体被要求调试Ruby测试时，它却阴差阳错调试了错误的程序
cover: https://cdn.thenewstack.io/media/2026/12/5db329e1-alex-shuper-qsunqxc4age-unsplash-1024x576.jpg
summary: Ruby 4.1发布了专为AI编码智能体设计的批处理调试模式，以解决AI调试时容易无限等待或误调试子进程的问题，同时版本还带来了Ractor本地垃圾回收和ZJIT性能提升。
-->

Ruby 4.1发布了专为AI编码智能体设计的批处理调试模式，以解决AI调试时容易无限等待或误调试子进程的问题，同时版本还带来了Ractor本地垃圾回收和ZJIT性能提升。

> 译自：[An AI coding agent was asked to debug a failing Ruby test](https://thenewstack.io/ruby-ai-agent-debugger/)
> 
> 作者：Amanda Caswell

**AI编码智能体在调试Ruby应用程序时，可能会遇到一个奇特的问题。** 如果智能体的shell工具在返回控制权之前等待命令完成，那么触发断点会使智能体和调试器陷入无限期的等待状态。

> “由智能体或脚本启动的程序，在停止时没有人来输入指令。”

Ruby调试器的作者 [Koichi Sasada](https://www.linkedin.com/in/koichi-sasada-96399a9/) 在 [GitHub上写道](https://github.com/ruby/debug/pull/1230)，“由智能体或脚本启动的程序，在停止时没有人来输入指令。”

## 专为AI智能体设计的批处理模式

周五，Ruby团队 [发布了Ruby 4.1](https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/)，其命令行调试器 `rdbg` 搭载了一种全新的批处理模式，该模式专门为 [AI编码智能体](https://thenewstack.io/beyond-the-stack-trace/) 量身定制。现在，智能体可以在启动时设置断点，并在单次shell调用中指定每个停止点要运行的命令。

例如，一个通过循环追踪计算过程的智能体可以使用 `--break 'lib/cart.rb:32 log: total={total}'.` [设置日志点](https://github.com/ruby/debug#batch-mode-especially-for-ai-agents)。每当Ruby执行到第32行时，`rdbg` 就会打印出运行时的总数以及文件名和行号，而智能体无需中断执行或对源代码进行任何修改。

## 阴差阳错调试Rake

Sasada在GitHub上写道，在其测试中，一个编码智能体在首次运行中仅通过六次工具调用就成功找到了一个bug。有趣的是，Sasada告诉智能体要做的事情仅仅是使用 `rdbg` 和 `check rdbg` `--help`，它正是在那里学会了如何设置日志点。

话虽如此，当Sasada进一步要求另一个智能体调试一个失败的Rake测试时，情况变得更加复杂。由于Rake在子进程中运行测试，智能体最终实际调试的是Rake本身，并且其所有断点都保持在挂起状态。  
  
智能体经历了三次失败的尝试，总共进行 了14次工具调用才发现这个bug。它是通过在 `rdbg` 下直接运行测试文件来实现这一点的。自那以后，Sasada已经在调试器的帮助文本中加入了关于如何进行此操作的说明。  
  
然而，编码智能体如何 [验证其修复方案](https://thenewstack.io/runtime-verification-coding-agents/) 也存在潜在问题。一旦 `rdbg --batch` 在断点处用完了命令，它就会停止程序，这意味着一个普通的Ruby脚本随后可以返回零的退出码，哪怕它根本没有去执行相关的代码。

顺便说一句，你不需要升级到Ruby 4.1就能使用 [批处理模式](https://github.com/ruby/debug/tree/v1.12.0#batch-mode-especially-for-ai-agents)。该功能已于12月16日通过 [debug gem的1.12.0版本](https://rubygems.org/gems/debug/versions/1.12.0) 独立发布。它支持Ruby 2.7及更高版本。

## Ractor本地垃圾回收

Ruby 4.1还解决了Ractors的一个性能瓶颈。此前，每当Ruby的垃圾回收器运行时，Ractors都必须暂停整个进程的执行。

通过引入 [Ractor本地垃圾回收](https://bugs.ruby-lang.org/issues/22227?)，现在每个Ractor都可以独立于其他Ractor从其自己的堆中回收内存。

在 [随版本一同发布的基准测试中](https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/)，团队发现，在Ruby 4.1上，跨16个工作线程解析32万个JSON文档仅需0.96秒。这一数字低于Ruby 4.0上的8.27秒——该计算基于五次运行的中位数。

> 尽管单个Ractor在Ruby 4.1上的运行速度略微变慢，但在8个和16个工作线程下，Ractors的性能表现均优于fork进程。

尽管单个Ractor在Ruby 4.1上的运行速度略微变慢，但在8个和16个工作线程下，Ractors的性能表现均优于fork进程。它们目前仍然是实验性的，不过最新版本取消了先前调用 `Ractor.new` 时显示的警告。

[Railsbench](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/) 上的内存使用量从Ruby 4.0下降了16%，降至96 MB，创下了自Ruby 3.2以来的最低记录，这在很大程度上归功于Ruby指令序列的更紧凑表示。

## ZJIT达到生产环境同等水平

在最贴近真实世界应用的16个基准测试中，ZJIT的平均表现依然比YJIT落后约3%。在Shopify，ZJIT已经管理了除一个地区之外的所有店面流量，工程师们发现这两个编译器之间的性能差距明显更加微小。

> 为了更好地了解两者的对比情况，Shopify的工程师将它们并排运行在同一台机器上。

为了更好地了解两者的对比情况，Shopify的工程师将它们并排运行在同一台机器上。每个编译器都有自己的pod，工程师在 [Staging环境的12小时内](https://railsatscale.com/2026-12-22-is-zjit-as-fast-as-yjit-yet/) 向两者输送了约171万个实时的店面请求。

平均而言，ZJIT处理单个请求的时间长了0.49%。但即使工程师将两个pod放在完全相同的ZJIT构建版本上运行三个半小时，同一个pod的速度仍然慢了0.36%。

Shopify的Takashi Kokubun表示，一旦预热完毕，他会认为这两个编译器“大致处于同等水平”。