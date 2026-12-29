<!--
title: Perplexity的AI智能体每天清晨审计代码
cover: https://cdn.thenewstack.io/media/2026/12/f5e03689-getty-images-gqt9thjodyc-unsplash-1024x559.jpg
summary: Perplexity利用AI智能体每天早晨自动审计代码和性能，成功找出并修复了拖慢Safari浏览器的组件，使Web应用加载速度显著提升，展现了智能体在软件工程中的强大潜力。
-->

Perplexity利用AI智能体每天早晨自动审计代码和性能，成功找出并修复了拖慢Safari浏览器的组件，使Web应用加载速度显著提升，展现了智能体在软件工程中的强大潜力。

> 译自：[Perplexity’s AI agents audit its code every morning](https://thenewstack.io/perplexity-agents-faster-sessions/)
> 
> 作者：Amanda Caswell

**在调查 Perplexity 的网络应用在 Safari 运行缓慢的原因时**，该公司的其中一个编程智能体发现，一个开源滚动组件导致浏览器在整个页面上重新计算样式。

每当有新的回答数据块传入时，这种情况就会发生。该组件在每次渲染时向 React 的 `dangerouslySetInnerHTML` 传递一个新的 JavaScript 对象，导致 React 即使在底层 CSS 没有改变时也会重写内联样式表。

> ……一项修复措施使 WebKit 中帧之间的平均时间缩短了 89%，从 119 毫秒降至 13 毫秒，这是一项涉及 30 轮对话的测试。

Perplexity 对该组件进行了修补以复用同一个对象，连同对其 React 代码的其他几项修改，这一修复使 WebKit 中帧之间的平均时间在涉及 30 轮对话的测试中缩短了 89%，从 119 毫秒降至 13 毫秒。

这项调查是该公司在 [Teammates（其持久化编程智能体）](https://thenewstack.io/perplexity-teammates-agent-orchestration/)的帮助下，为期一个季度旨在改善其网页和移动应用性能的尝试的一部分。该公司于周三在[一篇博客文章](https://www.perplexity.ai/hub/blog/how-perplexity-made-sessions-faster)中披露了这一信息。

## 发布更多，回滚更少

自从内部采用编程智能体以来，该公司发布的代码大幅增加。上周，联合创始人兼首席战略官 Johnny Ho 表示，在过去六个月中，Perplexity 合并的拉取请求（pull request）数量增长了 3.7 倍，正如 [*The New Stack* 报道](https://thenewstack.io/perplexity-engineering-coding-agent/)的那样。与此同时，该公司在过去三个月中的代码回滚率下降了 55% 以上。

## 保留笔记的智能体

在 Perplexity 于一篇关于 Teammates 承担日常工作的文章中详细介绍的[智能体](https://www.perplexity.ai/hub/blog/engineering-teammates-take-on-everyday-work)中，Perplexity 发现了一个致力于调查延迟和内存消耗的智能体，它能够访问组织现有的可观测性工具和源代码仓库。

> 在公司内部，每个编程智能体都有自己的工作空间，用于保留其用来调查以前性能问题的代码和测试环境。

在公司内部，每个编程智能体都有自己的工作空间，用于保留其用来调查以前性能问题的代码和测试环境。

一旦工程师选择了一个性能指标，智能体就会构建一个测试框架来复原卡顿并单独测试修复方案。它会保留该框架和基准测量结果数周，从而允许它随着新代码的发布重新审视先前的实验。

## 每日拉取请求审计

每个工作日的早晨，Perplexity 都会让其其中一个编程智能体根据生产指标审计前一天的拉取请求，以确定最近的合并是否减慢了其网页应用的速度。

> 每个工作日的早晨，Perplexity 都会让其其中一个编程智能体根据生产指标审计前一天的拉取请求……

该智能体使用 Datadog 中的时间戳来隔离客户端的延迟，将当前会话加载时间和浏览器响应速度与一周前同一天的数据进行比较。

一旦识别出可疑的拉取请求，智能体就会尝试在其测试框架中复原回归问题，然后提交补丁以及展示所提议的修复节省了多少时间的基准测试。工程师仍会审查并合并每个补丁。

## 目前的数据

Perplexity 表示，自 9 月初以来，已登录用户在其网页应用中切换会话所需的平均时间下降了 37%，从 860 毫秒降至 545 毫秒。在已登录用户的所有网页会话中，平均加载时间下降了 15%，从 1.34 秒降至 1.14 秒。