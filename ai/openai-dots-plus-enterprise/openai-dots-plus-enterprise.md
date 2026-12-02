<!--
title: 智能体权限与操作范围
cover: https://cdn.thenewstack.io/media/2026/09/7922f74a-screenshot-2026-09-29-at-13.38.46-1024x562.png
summary: OpenAI在ChatGPT企业版和高级版中默认开启了后台智能体功能，本文详细介绍了这些智能体的应用权限、操作范围、支付安全、插件支持以及潜在的提示词注入风险和内存管理机制。
-->

OpenAI在ChatGPT企业版和高级版中默认开启了后台智能体功能，本文详细介绍了这些智能体的应用权限、操作范围、支付安全、插件支持以及潜在的提示词注入风险和内存管理机制。

> 译自：[Agent permissions and scope](https://thenewstack.io/openai-dots-plus-enterprise/)
> 
> 作者：Amanda Caswell

**周三，OpenAI 在 ChatGPT 企业版（ChatGPT Enterprise）中默认启用了 dots功能**，并扩大了对 Plus 订阅用户以及所有商业席位（包括欧洲经济区、英国和瑞士的符合条件的用户）的访问权限。这些后台智能体继承了用户先前授予 ChatGPT 的应用权限。

> 这些后台智能体继承了用户先前授予 ChatGPT 的应用权限。

自从[9月份在 Pro 版本上推出 dots](https://thenewstack.io/openai-dots-gpt6-agents/)以来，OpenAI 扩展了为其提供支持的模型系列。Plus 和 Pro 订阅用户拥有不同的每日使用限制，Pro 获得的额度更高，不过 OpenAI 尚未公布具体数字。

## 智能体权限与操作范围

OpenAI 表示，现在 dots“更擅长辨别何时该跟进以及何时该核实”，并且不太可能对用户已经授权的操作请求批准。用户仍然决定何时需要人工批准。

> “更擅长辨别何时该跟进以及何时该核实。”

## Codex 与错误分类

据 OpenAI 称，工程团队已经在 Bug 排查期间使用 dots 来对报告进行分类、运行测试以及更新 Linear 工单。dot 还可以代表用户在 Codex 和 ChatGPT Work 中启动和管理线程。

该公告并未明确说明这些团队将哪些任务（如果有的话）委派给了 Codex，也没有说明 dot 在什么情况下可以在无需进一步批准的情况下打开 Codex 线程。

## 登录与结账

在得到用户批准的情况下，dot 可以使用保存在个人 1Password 保险库或 ChatGPT 密码管理器中的登录信息，从其云计算机登录网站。一旦登录，dot 在通过 ChatGPT Wallet 进行每笔购买时仍然需要单独的授权。

在结账时，ChatGPT Wallet 要求用户在通过 Face ID 等安全检查授权每笔购买之前，先审查订单和付款详情。据 OpenAI 称，商家和 dot 都不会看到实际的卡片信息。在美国，OpenAI 正在将 Wallet 的访问权限从 Pro 扩大到符合条件的 Plus 订阅者。

## 10,000 多个插件与云浏览器

据 OpenAI 称，ChatGPT 的插件目录现在拥有 10,000 多个条目，但 dots 也可以直接通过其云计算机上的浏览器与受支持的网站进行交互。

使用[OpenAI 基于 MCP 的 Apps SDK](https://thenewstack.io/openais-apps-sdk-a-developers-guide-to-getting-started/)进行 Bug 排查的团队可能会将集成限制为将测试结果附加到 Linear 问题中，但具有浏览器访问权限的 dot 可能会根据帐户的权限重新分配或关闭相同的那些问题。

## 提示词注入风险

禁用浏览器访问也并不能消除[间接提示词注入](https://thenewstack.io/securing-ai-agent-systems)的风险，因为外部 Bug 报告可能包含操纵 dot 通过集成发布的内容的指令。

该公司表示，它已对智能体操作进行了独立检查，并将继续通过人工红队测试和自动化测试，评估其有效性以及模型的安全防护措施。

## dot 记住了什么

OpenAI 告诉 *The New Stack*，“禁用 ChatGPT Memory 可以防止 ChatGPT 和 dot 之间交换新的记忆。”dot 仍然可以利用其积累的上下文，并从后续对话和授权的应用中进行学习。

> 用户可以要求 dot 停止引用某些信息，尽管该信息可能仍保留在其内存中。

该公司没有删除单个 dot 内存的机制，因此用户必须删除 dot 本身才能擦除其保留的上下文，并单独管理任何相关的聊天、文件和 ChatGPT 记忆。OpenAI 告诉 *The New Stack*，“用户可以要求 dot 停止引用某些信息，尽管该信息可能仍保留在其内存中。”

## 企业版的倒计时已经开始

企业团队必须在 2027 年 1 月 13 日之前免费评估 dots，计费将于 1 月 14 日开始。在试用期间，dot 在 Codex 或 ChatGPT Work 中启动的工作计入现有的使用配额，并按组织通常的计费标准产生费用。

OpenAI 尚未说明其计划中的“活动”视图（Activity view，该视图让用户可以监督 dot 在 ChatGPT、Slack 和文本中的工作）是否会在试用期结束前推出。