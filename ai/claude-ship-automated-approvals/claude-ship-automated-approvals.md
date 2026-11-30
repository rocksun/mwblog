<!--
title: 在没有人工审核的情况下发布代码
cover: https://cdn.thenewstack.io/media/2026/11/a17804b8-getty-images-uy7k_kemuum-unsplash-1024x607.jpg
summary: Anthropic 推出了 Claude Ship，允许在满足特定仓库配置和自动化检查的情况下，让 AI 生成的代码无需人类审核即可直接合并，从而打破 AI 编程带来的审核瓶颈。
-->

Anthropic 推出了 Claude Ship，允许在满足特定仓库配置和自动化检查的情况下，让 AI 生成的代码无需人类审核即可直接合并，从而打破 AI 编程带来的审核瓶颈。

> 译自：[Shipping without human review](https://thenewstack.io/claude-ship-automated-approvals/)
> 
> 作者：Amanda Caswell

**在 Claude Code 创建者 Boris Cherny 开始依靠 AI 编写所有代码的一年后**，他正试图消除等待他人审批所花费的时间。

在周一的一篇 [X 上的帖子](https://x.com/bcherny/status/2124961485801836573)中，[Cherny](https://www.linkedin.com/in/bcherny/) 描述了拉取请求（pull request）工作流是如何未能跟上 AI 辅助开发的速度的。

> 在某些仓库配置下，AI 生成的代码现在可以在没有人工审核的情况下进行合并。

Anthropic 的方法可能会从根本上改变工程团队管理软件交付的方式。在某些仓库配置下，AI 生成的代码现在可以在没有人工审核的情况下进行合并。

## 在没有人工审核的情况下发布代码

Anthropic 面向团队和企业客户推出的 [Claude Ship](https://thenewstack.io/anthropic-claude-ship-approvals/) 背后的机制，揭示了该公司打算如何解决由其自身的编程智能体帮忙制造的瓶颈。Anthropic 不再要求工程师批准每一项更改，而是希望他们提前决定哪些更改需要人工审核。

## 从编写代码到发布代码

几个月来，该公司一直在内部应对审核瓶颈。根据 Anthropic 的技术人员 [Addy Osmani](https://www.linkedin.com/in/addyosmani/)、[Morgan Westlee Lunt](https://www.linkedin.com/in/morganwlunt/) 和 [Qing Wang](https://www.linkedin.com/in/qingwang175/) 在 10 月份发表的一篇[工程博客文章](https://claude.dev/blog/solving-code-review-at-anthropic/)，在 6 月到 9 月期间，Claude Code 代码库中合并的 PR 数量增加了一倍以上，而需要回滚的比例下降了 40% 以上。

工程师们写道：“我们并没有取消审核。”人类审核员以前完成的大部分工作已经转移到了机器上，同时还对基础设施进行了投资，使得撤销有问题的更改变得更加容易。

Claude Ship 将这种方法扩展到了 Anthropic 现有的多智能体[代码审核工具](https://thenewstack.io/anthropic-launches-a-multi-agent-code-review-tool-for-claude-code/)之外。PR Steward 负责解决阻碍拉取请求推进的问题，而 Claude Approvals 则决定建议的更改是否符合仓库的审批策略。这两个新智能体目前都处于测试阶段。

开发人员可以在 Claude Code 中使用 `/ship` 命令启动该流程。如果管理员为某个仓库启用了 Claude Ship，PR Steward 就可以推送提交以响应来自人工或自动化审核员的反馈，而无需等待开发人员启动该流程。现有的仓库规则和权限仍然适用。

## 定义什么需要审批

Claude Approvals 在仓库级策略中支持自然语言分类器和代码审核结果，从而确定哪些更改需要人工审批。

在启用了 GitHub 的自动合并功能且仓库规则允许自动审批的情况下，一旦满足所有必需的检查和其他合并要求，经 Claude 批准的更改就可以在没有人工审核的情况下到达默认分支。

> 更敏感的更改仍然需要一到两次人工审批，智能体无法满足这些审批要求。

在 Anthropic，某些低风险的更改如果通过了自动化审核和安全检查，已经可以在没有人工审核的情况下发布。更敏感的更改仍然需要一到两次人工审批，智能体无法满足这些审批要求。

## 从代码审核的发展中汲取的教训

在 Code Review 内部开发期间、Claude Ship 推出之前，Anthropic 遇到了自动化审核的问题。正如其 10 月份的工程博客文章中所详述的那样，一个内部 CLI 拉取请求在作者介入之前，在一夜之间经历了 50 多轮审核和修复。

“审核必须收敛，”工程团队写道。

随后，工程团队将其内部审核流程限制在三轮以内，然后才要求作者重新考虑实现方式。它还缩小了后续审核的范围，并引入了减少重复发现结果的措施。

> Anthropic 告诉 *The New Stack*，Claude Ship 吸收了这一修复方案，并将自动化审核限制在三轮以内。

Anthropic 告诉 *The New Stack*，Claude Ship 吸收了这一修复方案，并将自动化审核限制在三轮以内。

## 自动化审核的成本

当 Anthropic 在 [3 月份推出 Code Review](https://claude.com/blog/code-review) 时，该公司估计审核费用通常在 15 美元到 25 美元之间，具体取决于拉取请求的大小和复杂性。

当智能体努力解决未完成的拉取请求问题时，Claude Ship 会产生额外的推理成本。管理员可以为相关工具配置审核深度和支出限制。

***更正：*** *本文早期版本错误地将一个运行了 50 多轮的审核循环归咎于 Claude Ship。该事件发生在 Anthropic 内部开发 Code Review 期间，即 Claude Ship 发布之前。*