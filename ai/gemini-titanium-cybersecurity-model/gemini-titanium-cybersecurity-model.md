<!--
title: 谷歌向研究人员开放 Gemini Titanium 48小时，挖出超 100 个零日漏洞
cover: https://cdn.thenewstack.io/media/2026/12/872c74d5-ghariza-mahavira-1rix0p5j17g-unsplash-1024x614.jpg
summary: 谷歌发布全新网络安全模型 Gemini Titanium，安全研究人员在48小时的早期访问中发现了100多个零日漏洞。该模型专为高难度的安全任务打造，在漏洞挖掘和自动化渗透测试基准中表现优异，但也给行业带来了修复海量漏洞的新挑战。
-->

谷歌发布全新网络安全模型 Gemini Titanium，安全研究人员在48小时的早期访问中发现了100多个零日漏洞。该模型专为高难度的安全任务打造，在漏洞挖掘和自动化渗透测试基准中表现优异，但也给行业带来了修复海量漏洞的新挑战。

> 译自：[Google gave researchers 48 hours with Gemini Titanium](https://thenewstack.io/gemini-titanium-cybersecurity-model/)
> 
> 作者：Amanda Caswell

**五名安全研究人员和研究小组在获得 Google 全新前沿网络安全模型 Gemini Titanium 的 48 小时早期访问权限期间，发现并报告了 100 多个零日**漏洞。Google 表示，研究人员正通过负责任的披露流程推进相关工作。

> “专为最艰巨的安全任务而构建的网络安全模型。”

Google 首席执行官 Sundar Pichai 在一则 LinkedIn 动态中将 [Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) 描述为“专为最艰巨的安全任务而构建的网络安全模型”。该模型延续了 Google 早期的网络安全工作，在恶意软件逆向工程、企业安全运营以及 AI 红蓝对抗方面进行了专业训练，其访问权限受到公司现有安全项目的新层级 Fairwind Beacon 的严格管控。

## 在 Chrome 中寻找 Bug

Google 的 Chrome 安全团队在 Chromium 的多进程 C++ 代码库上，通过公司的自主安全智能体 [CodeMender](https://cloud.google.com/security/codemender) 运行了 Titanium。该模型发现的已验证漏洞数量是同类模型的五倍，其中包括 140 个以前未知的缺陷，其中一些涉及早期模型错过的组件间交互。

## Titanium 的基准测试得分

Titanium 在 [SEC-bench Pro](https://sec-bench.github.io/) 上的漏洞发现 pass@1 得分为 92.2%，在 [ExploitBench PLUS](https://exploitbench.ai/) 上为 63.5%。Google 还报告称，其在衡量漏洞修补能力的 [CWE-bench v2](https://cwe-bench.com/) 上表现领先。

> 在三次运行中，Titanium 的 pass@1 平均得分为 76.19%，而 Gemini 4 Neon 为 46.03%，Gemini 4 Carbon 为 11.90%。

Google DeepMind 与 [Wiz](https://www.wiz.io/blog/gemini-titanium-offensive-security-wiz) 合作开发了一个自主渗透测试基准，包含 42 个基于现实世界安全场景的模拟环境。在三次运行中，Titanium 的 pass@1 平均得分为 76.19%，而 Gemini 4 Neon 为 46.03%，Gemini 4 Carbon 为 11.90%。

Wiz 正在将 Titanium 整合到 Red Agent 的多智能体功能中，初期将访问权限限制在测试已验证域的启动合作伙伴。

Titanium 还将 [Gray Swan 的间接提示词注入基准 2.0 (Gray Swan’s Indirect Prompt Injection Benchmark 2.0)](https://grayswan.ai/hazards/prompt-injection) 上的攻击成功率从 Gemini 4 Neon 的 2.3% 降低到 15 次尝试时的 0.3%。

## 管道内部的修补

Fairwind Beacon 合作伙伴将在未来几周内通过 CodeMender 获得对 Titanium 的访问权限。CodeMender 在 Google 的云端运行推理和编排，但在客户管理的环境中执行构建和测试。团队可以在 CI/CD 管道中无头运行该智能体，并将来自第三方安全工具的漏洞报告馈送给它。

在 Google [记录的与 Wiz 的整合](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/codemender/integrate-with-cicd)中，CodeMender 会在将更改提交给开发者审查之前，丢弃未通过存储库配置的构建和测试要求的补丁。

安全补丁可能通过了验证，但仍然会破坏存储库回归测试未涵盖的功能。如果该缺陷源于开源依赖项，工程师还需要与上游维护人员合作发布修复程序。

Chainguard 是 Google 的早期 Titanium 合作伙伴之一，[此前曾对行业修复 AI 发现漏洞的能力表示担忧](https://thenewstack.io/chainguard-mythos-security-harness/)。

> “坏消息是，我们现在在扫描的所有内容中都有更多的 Bug 需要修复。”

该公司在伴随 Google 发布的证言中表示：“坏消息是，我们现在在扫描的所有内容中都有更多的 Bug 需要修复。”

## 谁能获得访问权限

Titanium 的定价为每百万输入 Token 6 美元，每百万输出 Token 30 美元，直接 API 访问权限仅限于经批准的关键基础设施运营商、盟国政府以及通过 [Fairwind Beacon](https://deepmind.google/fairwind-program/) 获得授权的安全研究人员。

Fairwind 要求采用抗钓鱼的多重身份验证和员工访问跟踪，并将模型的使用限制在授权的安全人员范围内。Beacon 申请人需接受额外的背景调查和安全控制审查。该计划之外的组织仍然可以将 CodeMender 与公开可用的 Gemini 模型配合使用。

Google 尚未披露此次 48 小时研究活动在推理方面的成本，也没有透露自那以后修复了多少报告的零日漏洞。该公司也未公布 Titanium 生成的修复程序的回归率，因此每次成功修复的成本仍然未知。