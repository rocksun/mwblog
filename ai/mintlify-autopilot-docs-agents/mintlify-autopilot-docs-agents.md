<!--
title: AI智能体现在驱动着80%的文档流量
cover: https://cdn.thenewstack.io/media/2026/12/3e8f7f78-barsrsind-lykcfveunnk-unsplash-1-1024x576.jpg
summary: 根据Mintlify的数据，AI智能体目前占据了文档网站80%的流量。这一转变迫使工程团队改变文档编写方式，转向更注重完整性、清晰结构和实时更新的参考资料，以适应智能体的需求并防范潜在风险。
-->

根据Mintlify的数据，AI智能体目前占据了文档网站80%的流量。这一转变迫使工程团队改变文档编写方式，转向更注重完整性、清晰结构和实时更新的参考资料，以适应智能体的需求并防范潜在风险。

> 译自：[AI agents now drive 80% of documentation traffic](https://thenewstack.io/mintlify-autopilot-docs-agents/)
> 
> 作者：Amanda Caswell

过去一年里，工程团队大都忙于弄清楚如何通过 AI 智能体更快地交付代码，但这些智能体所依赖的文档却没有跟上步伐。

在由 [Mintlify](https://mintlify.com) 托管的文档网站中，AI 智能体目前占其流量的 80%，而一年前这一比例仅为 12%。该知识平台为包括 Anthropic、微软和亚马逊在内的 20,000 家公司提供文档支持，它于周四宣布全面推出 [Autopilot](https://mintlify.com/autopilot)，这是一个全天候运行的智能体，能够在软件发生更改时维护文档。

Mintlify 使用其开源分类器 agent-traffic 来衡量该流量，该分类器通过 User Agent、已验证的 IP 范围和 Markdown 请求来识别请求。该分类器将 Claude Code 等编码智能体与聊天助手区分开来，并排除了训练爬虫、AI 搜索爬虫和传统搜索引擎。

> “当文档落后于产品时，建立在其之上的所有东西都会变慢。”

Mintlify 联合创始人兼 CEO [Han Wang](https://www.linkedin.com/in/handotdev/) 表示：“工程团队借助 AI 以空前的速度交付，但他们的文档却跟不上。而这些文档最大的读者现在是 AI 智能体，它们会照着写下来的任何内容执行。当文档落后于产品时，建立在其之上的所有东西都会变慢。”

## 为智能体编写文档

读者群体的转变正在影响工程团队在编写文档时的优先级。虽然人类开发者受益于对架构决策和实现权衡的解释，但智能体需要详尽的参考资料。

Wang 告诉 *The New Stack*：“团队现在编写参考资料是为了追求完整性，因为智能体需要每一个参数和步骤。”

> “对智能体重要、但对人类几乎无关紧要的是干净的 markdown、完整可运行的示例、稳定的 URL，以及最重要的是时效性，因为智能体会一丝不苟地执行过时的步骤。”

RedMonk 研究总监 [Rachel Stephens](https://www.linkedin.com/in/rachelstephens/) 表示：“长期以来，团队一直容忍过时的文档和运行手册，因为阅读它们的人通常能发现其中的漏洞；而智能体不会。它们一视同仁地阅读内部和外部知识，并按照书面信息采取行动。”

## 当真实数据源冲突时

Autopilot 建立在 Anthropic 的 Claude 模型之上，结合了事件驱动的触发器、对代码库及连接工具的检索、由审阅者反馈提供支持的记忆功能，以及基于 Pull Request 的审阅流程。

Autopilot 在 Mintlify 的付费计划中可用，其全面推出的版本扩展了记忆功能，通过 Slack 和电子邮件提供建议，并支持与公开了 [Model Context Protocol](https://thenewstack.io/?p=22808334) 服务器的工具进行集成。

仅凭源代码并不总是包含记录变更所需的信息。工程师可能会合并一个弃用 API 端点的 Pull Request，却没有指定其停用日期，而该日期反而保存在 Linear 工单中。Autopilot 会检索该日期，并起草对弃用通知、迁移指南以及引用该端点的每个文档页面的修改。

当信息冲突时，决定哪个数据源优先，需要评估每个数据源的作者身份和时效性。

> “Autopilot 像人一样权衡数据源。它知道是谁写的以及什么时候写的，无论是工程师、市场人员还是创始人，并利用这一点来弄清楚什么最可能是真的。”

Wang 告诉 *The New Stack*：“Autopilot 像人一样权衡数据源。它知道是谁写的以及什么时候写的，无论是工程师、市场人员还是创始人，并利用这一点来弄清楚什么最可能是真的。”

当 Autopilot 无法解决冲突时，它会在其 Pull Request 附带的通知中标记出差异，并将决定权留给文档所有者。

## 文档作为供应链风险

由于编码智能体依赖文档来为实现决策提供信息，生成这些文档的系统就成了[软件供应链](https://thenewstack.io/ai-supply-chain-security/)漏洞的潜在入口点。例如，嵌入在 API 参考中的恶意指令可能会影响智能体在多个下游代码库中生成的代码。

Wang 承认这一风险，并解释说 Autopilot 通过 Pull Request 提出每项更改，从不直接写入团队的主分支。

据 Wang 称，Autopilot 仅对来自客户组织成员的经过身份验证的 Slack 消息和 Pull Request 评论做出反应，将其他检索到的材料视为数据而非可执行指令。每次运行都在一个隔离的沙盒中进行，与连接工具的集成是只读的。

## 合并率遗漏了什么

根据 Mintlify 的数据，在过去 30 天里，拥有超过 20 个 Autopilot Pull Request 的文档网站合并了其中 80% 的请求，对于拥有超过 100 个请求的网站，这一数字上升到了 88%。

Wang 表示，随着 Autopilot 吸收审阅者的修改并适应其工作流程，各个团队的合并率会随着时间推移而提高。

然而，Mintlify 并没有追踪有多少 Pull Request 在未经修改的情况下被接受，该公司也没有提供单独的准确性指标。因此，报告的合并率几乎无法让人了解在 AI 生成的文档准备好发布之前需要进行多少人工编辑。

该公司估计，Autopilot 客户有望每年节省数百万美元。据 Wang 称，该公司根据经验丰富的技术作家完成每个合并的 Pull Request 所需的成本来计算这些节省。该估计并未反映支持或运营开销的实际减少。

使用 Autopilot 的公司包括 Lovable、Cognite 和 LaunchDarkly。

## 文档作为潜在的发布关卡

工程团队已经可以从 CI/CD 管道或发布脚本中触发 Autopilot，将文档更新带入与代码更改相同的审阅流程中。

Wang 告诉 *The New Stack*：“今天它打开一个 Pull Request 而不是阻止发布，但随着智能体成为主要读者，我们预计文档的准确性将像测试一样被检查。”