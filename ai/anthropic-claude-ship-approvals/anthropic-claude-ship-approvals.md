<!--
title: 谁来签字？
cover: https://cdn.thenewstack.io/media/2026/04/4ee2d757-img_0972-1024x768.jpg
summary: Anthropic推出Claude Ship，包含三个智能体，旨在打破代码评审瓶颈，通过自动化处理检查、修复和审批来加速开发流程，引发行业对AI代码审核的广泛关注与实践。
-->

Anthropic推出Claude Ship，包含三个智能体，旨在打破代码评审瓶颈，通过自动化处理检查、修复和审批来加速开发流程，引发行业对AI代码审核的广泛关注与实践。

> 译自：[Who has to sign off?](https://thenewstack.io/anthropic-claude-ship-approvals/)
> 
> 作者：Frederic Lardinois

Anthropic于周一推出了 [Claude Ship](https://code.claude.com/docs/en/claude-ship)，这是一组包含三个智能体的工具，如果团队策略允许，它们可以审查拉取请求（PR）、进行修复并予以批准。

这三个智能体中的第一个，即 [Code Review](https://thenewstack.io/anthropic-launchs-a-multi-agent-code-review-tool-for-claude-code/)，已于10月正式普遍可用。另外两个则是新推出的测试版。

PR Steward（PR管家）负责推动修复失败的CI检查、合并冲突和评审反馈，而 Claude Approvals 则会读取团队GitHub仓库中的策略，以确定PR是否仍然需要人工评审员。

一段时间以来，Anthropic 一直表示 [Claude 已经为 Claude Code 编写了大部分代码](https://thenewstack.io/anthropic-claude-code-verification/)。该公司认为，缓慢的环节现在出现在开发者打开PR之后。等到评审结果返回时，该开发者可能已经转向了其他事情。这意味着，即使是微小的改动，也需要放下手头的工作去推送修复，等待检查再次运行，并寻找某人来批准它。

大多数公司的运作速度不及 Anthropic，但在这一点上，[代码评审的瓶颈](https://thenewstack.io/harness-ai-code-review/)——以及整个 DevOps 生命周期——是放慢几乎所有企业速度的问题所在。

![](https://cdn.thenewstack.io/media/2026/11/b9880e31-claude-ship-1-1024x521.png)

图片来源：Anthropic。

## 谁来签字？

大多数公司不会愿意完全信任AI来审查所有代码，但正如 Anthropic 所指出的，这或许意味着并非每个更改都需要两个评审员达成一致。

在实践中，这意味着对关键业务计费服务的更改除了作者之外仍然需要两个评审员，其中包括来自支付团队的成员。但对于大多数其他代码，来自 Claude 的干净评审可以将必要的人工批准数量减少到仅一个。并且，如果更改仅涉及文档，同样的评审可以让 Claude 自行批准。

为了设置所有这些，团队将这些规则编写在 `.claude/approvals.yml` 中，他们还可以在其中用自然语言定义自己的分类器。Anthropic 建议先在纯观察模式（observe-only mode）下运行该策略，以查看 Claude 会批准哪些PR，然后再将其签字作为强制检查。

PR Steward 在PR到达该阶段之前做它的工作。它对来自人员和其他评审工具的反馈采取行动，但它不能批准或合并PR。在每次推送之后，它会对它更改了什么以及如何撤消它发表评论。

管理员可以为整个仓库启用 Claude Ship，开发者还可以在 Claude Code 中运行 `/ship` 来推送更改、打开PR，并处理反馈和失败的检查。该命令在本地运行长达七天，因此会话必须保持打开状态，计算机必须保持唤醒状态。

![](https://cdn.thenewstack.io/media/2026/11/ae33c083-claude-ship-2-1024x902.png)

图片来源：Anthropic。

## GitHub、Cursor 和 CodeRabbit 如何处理批准

毫不奇怪，其他编码工具供应商正在[解决同样的瓶颈](https://thenewstack.io/entire-trails-agentic-code-review/)。例如，GitHub 在9月1日[为 Copilot 代码评审引入了批准功能](https://thenewstack.io/github-reviewbench-code-review/)，并于10月28日使其普遍可用。管理员可以限制 Copilot 可以批准哪些路径。

Cursor 的 PR Routing & Approval 智能体应用了团队的风险阈值，并读取距离更改文件最近的 `APPROVAL_POLICY.md` 文件。[CodeRabbit](https://thenewstack.io/the-new-bottleneck-ai-that-codes-faster-than-humans-can-review/) 允许团队在 `.coderabbit.yaml` 中为合并风险和安全风险设置单独的限制。

GitHub 的最高评审级别（Max review level）目前处于公共预览阶段，它也使用来自不同提供商的模型并协调它们的调查结果。在 Claude Ship 中，所有三个智能体都使用 Claude。

## Anthropic 如何使用 Claude Ship

Anthropic 表示，Claude Code 团队在许多自己的PR上使用了 Claude Ship。例如，当客户在 Analytics API 文档中标记出一个具有误导性的段落时，产品经理向公司的 Slack 智能体 [Claude Tag](https://thenewstack.io/anthropic-claude-tag-slack/) 询问了此事。Tag 打开了一个PR，Code Review 发现没有什么阻碍它，文档评审员签字同意。该修复于当晚合并。

该公司表示，从6月到9月，该团队[合并的PR数量增加了一倍多](https://thenewstack.io/anthropic-claude-code-verification/)，而回滚的比例下降了40%以上。

不过，值得注意的是，Claude Ship 仅涵盖了整体过程的一部分。例如，该团队10月份自己的工程博客文章还描述了一个可以阻止合并的单独安全评审。

TELUS Digital 和 Carvana 是早期客户之一。在 Anthropic 提供的一份声明中，TELUS Digital 工程总监 Vatsal Bhatt 表示：“我们让人类保持在循环中。”他补充说，PR Steward 帮助贡献者在人工接触PR之前修复了 Code Review 捕获的问题。

据 Carvana 工程与分析高级副总裁 Alex Devkar 称，该公司的试点使用 PR Steward 来处理评审反馈。没有客户描述使用 Claude 自行批准PR。

## 定价与可用性

团队和企业客户可以为 GitHub 仓库启用 Claude Ship，除非他们使用 Zero Data Retention、Anthropic 的 HIPAA 配置或客户管理的加密密钥。

Anthropic 按 Token 收费。在3月份 Code Review 发布时，该公司估计平均成本为每次评审 15 至 20 美元（这并不完全便宜，但比发布有漏洞的代码要便宜……）。

运行 `/ship` 计为常规的 Claude Code 使用量，虽然 Claude Approvals 没有自己的基础费用，但分类器就像任何其他模型使用一样消耗可计费的 Token。调用 Code Review 的策略会触发付费评审，即使在纯观察模式下也是如此。

不过，有一个试用期。Anthropic 表示，符合条件的企业客户有权在 2027 年 1 月 15 日之前索取“至少”10,000 美元的 Claude Ship 额度，但他们必须在索取这些额度后 30 天内使用它们。