
<!--
title: 产出极高但信任极低：11位领袖谈AI智能体信任难题
cover: https://cdn.thenewstack.io/media/2026/12/4f99e311-a-c-ktfjpi2k4cm-unsplash.jpg
summary: 本文汇集了11位行业领袖对AI智能体信任问题的看法。随着智能体产出能力爆发，其带来的非确定性行为、凭据泄露风险以及验证体系的缺失，给软件开发和基础设施带来了前所未有的安全与可观测性挑战。
-->

本文汇集了11位行业领袖对AI智能体信任问题的看法。随着智能体产出能力爆发，其带来的非确定性行为、凭据泄露风险以及验证体系的缺失，给软件开发和基础设施带来了前所未有的安全与可观测性挑战。

> 译自：[We have high output but low confidence: 11 leaders on the AI agent trust problem](https://thenewstack.io/ai-agent-trust-gap/)
> 
> 作者：TNS Staff

# 我们有极高的产出但信任度很低：11位领袖谈AI智能体信任问题

过去一个月里，《The New Stack》在加州圣何塞的 AGNTCon + MCPCon 以及盐湖城的 KubeCon + CloudNativeCon 北美峰会期间录制了播客访谈。我们与构建 AI 智能体运行基础设施的创始人、基金会领导者以及工程师进行了交流。几乎在每一次对话中都会出现一个核心张力：智能体现在能够做的事情，远超其周围系统构建的验证能力。

这种差距正是目前许多最具吸引力的工程工作正在发生的地方。以下是其中11位从事该工作的专家用他们自己的话对这一现象的描述。

## Angie Jones，智能体 AI 基金会（Agentic AI Foundation）副总裁

“这是一场过山车般的旅程。开发者们不知道该感到兴奋还是恐惧。许多开发者为构建软件的工艺而自豪。而现在我们有了这样一个精灵（正如 Kent Beck 喜欢称呼的那样），它几乎能够在几秒钟内完成这一切。”

*观看完整访谈：* [*“这是一场过山车之旅”：智能体 AI 基金会的 Angie Jones 谈如何跟上 AI 智能体的步伐*](https://www.youtube.com/watch?v=N4JL7flTJpU)

## Jeu George，Orkes 联合创始人兼 CEO

“在旧世界里，如果你想让应用程序做某事，你可以给它一个凭据，把它放在密钥存储中，并且你可以相信该系统会完全按照你告诉它的去做。在智能体世界里，情况不再如此，这意味着你需要拥有[护栏的概念。](https://thenewstack.io/aws-greenlight-automated-reasoning/)”

*观看完整访谈：* [*Orkes ParticleDB 如何将令人印象深刻的演示转化为卓越的应用程序*](https://www.youtube.com/watch?v=JLpOzs1zFjE)

## Boris Kurktchiev，Teleport 现场首席技术官

“我不在乎你的模型有多小或多大，如果沙盒中存在某种凭据材料，它就会找到它。它会找到使用它的理由。它肯定会使用它。所以仅仅[拥有一个沙盒](https://thenewstack.io/ai-agent-runtime-observability/)是不够的。”

> “我不在乎你的模型有多小或多大，如果沙盒中存在某种凭据材料，它就会找到它。所以仅仅拥有一个沙盒是不够的。” — Boris Kurktchiev, Teleport

*观看完整访谈：* [*“沙盒化AI智能体是不够的”：Teleport 的 Boris Kurktchiev 谈保护自主 AI 的安全*](https://www.youtube.com/watch?v=kBrNFSAWmKE)

## Mike Chambers，AWS 高级 AI 开发者体验工程师

“你可不想让智能体自己批改自己的作业。你不会希望智能体自己决定——是的，我决定要做的事，我绝对认为我应该去做。”

*观看完整访谈：* [*你的 AI 智能体需要 LLM 来决定下一步做什么吗？*](https://www.youtube.com/watch?v=AiC47db6eEA)

## Bianca Lewis，OpenSearch 软件基金会执行董事

“智能体不会再向我返回 500 错误消息了，因为它可能会错误地调用错误的 API，但这不会是一个错误。它不会显示为错误。因此，这改变了我们需要如何思考我们的应用程序以及如何[观察它们的方式](https://thenewstack.io/ai-observability-through-interoperability/)。”

*观看完整访谈：* [*“我们不再像人类那样进行查询了”：OpenSearch 的 Bianca Lewis 谈 AI 智能体为何失败*](https://www.youtube.com/watch?v=GC58GOJk1Qc)

## Shahar Azulay，groundcover CEO 兼联合创始人

“一个智能体可以带着 5,000 次工具调用和 MCP 连接进行两到三个小时的旅程，以做出决定或经历编码过程。甚至说它是健康的、没问题的，这意味着什么？对它进行采样意味着什么？你如何对这种非确定性行为进行采样？”

*观看完整访谈：* [*为什么 groundcover 的 CEO 说智能体是可观测性的超级用户*](https://www.youtube.com/watch?v=HiJVR8n1CYE)

## Sajjan Gundapunnedi，AWS 亚马逊 EKS 高级工程经理

“智能体工作负载基本上是不可信的、可能不受信任的 LLM 生成的代码。……你会希望每个智能体都有自己的身份，这样当它与其他智能体交谈时，它可以说，‘嘿，我是这个。我被允许与你交谈吗？’”

*观看完整访谈：* [*获得 GPU 只是开始。咨询 AWS EKS。*](https://www.youtube.com/watch?v=9_P9h3iI3yM)

## Dan Garfield，Octopus Deploy 开源副总裁

“我们有很高的产出，但我们对产出的信任度不高。”

> “我们有很高的产出，但我们对产出的信任度不高。” — Dan Garfield, Octopus Deploy

*观看完整访谈：* [*AI 正在淹没软件流水线。Octopus Deploy 称 CD 是下一个瓶颈*](https://www.youtube.com/watch?v=qc94J4nL4qE)

## Sean O’Dell，Dynatrace 开发者体验

“困难的部分在于让我们拥有护栏，但又不会阻碍创新。……我们工程师想要前进，但我们已经看到了太多的问题。”

*观看完整访谈：* [*Dynatrace 在 KubeCon 上发布其 AI 可观测性手册*](https://www.youtube.com/watch?v=k_f4tvbZPiM)

## Todd Willey，EDB 首席架构师

“有些事情我会信任我的智能体去生成。我可以整天制作网络应用，但我不会去构建一个新的数据存储。我不会把六年后的 IRS 审计信任给由我的智能体决定如何存储的数据。”

*观看完整访谈：* [*“数据层非常具有粘性”：EDB 谈为什么 AI 智能体仍然需要受信任的数据库*](https://www.youtube.com/watch?v=G0eW8LSplkc)

## Manik Surtani，智能体 AI 基金会联合创始人兼 CTO

当被问及 AI 技术栈是否会最终固定下来时：“老实说，我的猜测是不会。我认为它不会。我认为它将永远处于流动状态。”

*观看完整访谈：* [*“为变化做好准备”：AAIF 的 CTO 谈为什么智能体技术栈不会稳定下来*](https://www.youtube.com/watch?v=KY7oz7qOpXI)

在 *The New Stack* 的 YouTube 频道上观看我们最近的所有访谈，并订阅以免错过接下来的内容。

[网络安全专家
2006年成为网络安全专家的分步指南

基础 IT 技术
CTF（夺旗赛）
操作系统
网络知识
认证
安全技能与知识
云技能与知识
编程技能](https://roadmap.sh/cyber-security?utm_source=the+new+stack&utm_medium=referral&utm_campaign=roadmap-card&utm_content=ai-agent-trust-gap)