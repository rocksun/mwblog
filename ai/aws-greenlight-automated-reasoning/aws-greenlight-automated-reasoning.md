<!--
title: 智能体为何停滞不前
cover: https://cdn.thenewstack.io/media/2026/04/4a80336a-img_3449-edit-1024x768.jpg
summary: 由于缺乏安全信任，许多企业智能体项目停滞不前。AWS推出了基于自动推理的新服务Greenlight，通过数学方法证明和规范智能体的行为策略，帮助企业解决智能体从试点走向生产的安全信任难题。
-->

由于缺乏安全信任，许多企业智能体项目停滞不前。AWS推出了基于自动推理的新服务Greenlight，通过数学方法证明和规范智能体的行为策略，帮助企业解决智能体从试点走向生产的安全信任难题。

> 译自：[Why agents stall](https://thenewstack.io/aws-greenlight-automated-reasoning/)
> 
> 作者：Frederic Lardinois

AWS于周二[推出了 AWS Greenlight](https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents)，这是一项新服务，利用[自动推理](https://aws.amazon.com/what-is/automated-reasoning/)来证明AI智能体能做什么和不能做什么。

由于许多智能体试点项目因企业无法完全信任它们而陷入停滞，这项新服务旨在让这些公司确信其智能体是安全的。

Greenlight是AWS在拉斯维加斯举行的[re:Invent](https://aws.amazon.com/events/reinvent/)会议上宣布的，目前正作为[Kiro](https://thenewstack.io/kiro-is-awss-specs-centric-answer-to-windsurf-and-cursor/)的[power](https://kiro.dev/docs/powers/)以及Claude Code和Codex的插件进行预览。

![](https://cdn.thenewstack.io/media/2026/12/c1e84779-img_6161-1024x768.jpg)

图片来源：The New Stack。

它帮助开发者编写管辖智能体工具调用的策略，但最重要的是，它能通过数学方法证明这些策略确实有效。

AWS表示，Salesforce、ServiceNow、达美航空和埃森哲等公司都在考虑使用它。

![](https://cdn.thenewstack.io/media/2026/12/7d0dfda5-img_6158-1024x768.jpg)

图片来源：The New Stack。

## 智能体为何停滞不前

AWS高级首席应用科学家Jean-Baptiste Tristan告诉 *The New Stack*：“将智能体从试点推进到部署需要很长时间，而且失败率相当高。”

他说：“问题在于，很难获得足够的信心来安全地部署智能体。”

团队希望了解智能体可以访问什么，以及在什么条件下允许其完成交易。沙箱在这方面有所帮助，但Tristan称其只是“拼图的一部分，也是重要的一部分。”

![](https://cdn.thenewstack.io/media/2026/12/87ed1a7f-img_6159-1024x768.jpg)

图片来源：The New Stack。

## Greenlight的工作原理

在Tristan的演示中，一家航空公司的AI智能体试图将团体预订更改为不同的航班。它未能为两位乘客中的一位出新票，但随后仍然取消了该乘客的旧票。该智能体遵循了一条规则，即一旦新票出好就取消旧票，但它却忽略了这是一次团体预订。

他说：“如果我们没有真正用确定性的策略来控制智能体，它可能会对自己的行为盲目自信，最终陷入我们不希望看到的状态。”

Greenlight从智能体的追踪记录（来自评估运行，或者如果客户已经遇到问题，则来自生产环境）开始。它也可以根据文档或与开发者的对话进行工作。

Tristan表示，这个想法是帮助客户“弄清楚他们可以或应该对他们的系统证明什么。”

在演示中，Greenlight建议每个乘客必须始终持有确认的机票。一旦开发者批准了这一点，它就会生成一套新策略，证明这些属性在这些策略下成立，并一键部署智能体。下一次，这些策略将阻止取消操作。

AWS表示，部署后，Greenlight会继续观察智能体的行为，并为团队提出供批准的新规则。

## 自动推理简介

Tristan说，自动推理建立在数学领域的重大成就之一基础之上，即将证明数学陈述的含义形式化。这意味着软件可以自动寻找证明或检查证明是否有效。

他说：“我们不必仅仅依靠对一段代码进行测试（其中测试意味着你有某组输入和期望的输出），而是可以使用数学语言准确指定你想要的属性。然后你可以证明代码满足该属性。”

多年来，AWS一直在[其自己的服务内部依赖这种技术](https://aws.amazon.com/blogs/security/an-unexpected-discovery-automated-reasoning-often-makes-systems-more-efficient-and-easier-to-maintain)，包括[Zelkova](https://link.springer.com/chapter/10.1007/978-3-031-13185-1_1)，它将IAM访问策略翻译成逻辑公式并用求解器进行检查。在五年内，其日求解器调用量从大约一千次激增至十亿次。

2025年，AWS将这项技术引入了生成式AI，通过Bedrock Guardrails中的[自动推理检查](https://aws.amazon.com/about-aws/whats-new/2025/08/automated-reasoning-checks-amazon-bedrock-guardrails)，根据公司的规则验证模型的输出。

## 证明规则，而不是智能体

Tristan说：“智能体是一个黑盒。我们并不确切知道它做了什么。然而，所有这些在智能体外部强制执行并控制其行为的策略都是存在的。”

相反，Greenlight证明了这些策略的属性。拥有数千个策略的团队可以询问其智能体是否能够访问进行交易的工具，并获得一个适用于“智能体可能采取的每一个可能动作，即任何历史记录”的答案，Tristan说。这甚至包括那些积极试图绕过规则的智能体。

这些策略是用[Dogwood](https://thenewstack.io/aws-dogwood-agent-policies/)编写的——这是AWS在8月发布的开源策略语言，它扩展了[Cedar](https://www.cedarpolicy.com/en)，增加了能够考虑智能体已经做过的事情的规则。Greenlight将它们翻译成数理逻辑并交给自动证明器。

[AgentCore Policy](https://thenewstack.io/aws-new-policy-layer-in-bedrock-agentcore-makes-sure-ai-agents-cant-give-away-the-store/)已经能够标记过于宽松或过于严格的规则，但Greenlight更进一步，证明了诸如乘客规则之类的业务属性成立，并根据智能体的追踪记录编写策略。

Greenlight也不会询问第二个模型某个动作是否被允许——这是一种在护栏工具中很常见的LLM即裁判方法（顺便说一句，包括Kiro自己的[“为我批准”](https://kiro.dev/blog/introducing-approve-for-me/)功能）。

Tristan说：“我们所做的是提供存在于智能体外部的确定性控制，使其完全超出智能体的触及范围。”

对于生产环境，他建议分层使用这些控制：在开发期间首先使用AWS的开源[Strands Box](https://aws.amazon.com/blogs/opensource/introducing-strands-box-ai-agent-sandboxes-powered-by-dogwood/)沙箱，然后使用[AgentCore Runtime](https://thenewstack.io/aws-unveils-bedrock-agentcore-to-scale-ai-agents-from-prototype-to-production/)来隔离租户并赋予智能体身份，在其周围建立VPC，并且仅通过[AgentCore Gateway](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)访问工具。Tristan称之为“深度信任栈”。

## 权衡

Tristan表示，检查每一个动作会增加一些延迟，这“并非微不足道”，但与智能体花在自身推理上的时间相比微不足道。

他说：“我认为权衡在于创建策略集。”

Tristan说，构建Greenlight最困难的部分不是形式化方法，而是弄清楚客户在未来6到12个月内需要什么。一旦AWS知道要问什么问题，“数学部分就是有趣的部分。”