<!--
title: Vercel要求AI服务商证明未保留提示词，这对开发者意味着什么
cover: https://cdn.thenewstack.io/media/2026/11/366bd3b9-alex-shuper-nacmb7m2rhi-unsplash-1024x576.jpg
summary: 网络安全公司Dragos的研究发现多家AI推理提供商存在提示词与隐私设置泄露问题。为此，Vercel推出了经过独立安全审计的“零数据保留”（ZDR）新层级，要求服务商通过代码与流量审计来证明其真正做到了不保留用户数据。
-->

网络安全公司Dragos的研究发现多家AI推理提供商存在提示词与隐私设置泄露问题。为此，Vercel推出了经过独立安全审计的“零数据保留”（ZDR）新层级，要求服务商通过代码与流量审计来证明其真正做到了不保留用户数据。

> 译自：[Singing like a canary](https://thenewstack.io/vercel-audited-zdr-inference/)
> 
> 作者：Luke James

**自 4 月以来，使用 Vercel AI Gateway 的开发者一直能够请求提供商级别的零数据保留（ZDR）。** Vercel 表示，其现有的提供商级别 ZDR 路由依赖于提供商的政策以及与该公司的协议；而新的层级则增加了发布独立审计的要求。

周一，[Vercel 宣布推出审计版 ZDR](https://vercel.com/blog/introducing-audited-zdr-on-ai-gateway)，该层级仅在独立安全公司根据代码、基础设施和实时流量对其保留声明进行测试并发布报告后，才会接纳提供商。Vercel 表示，计划中的团队级开关将限制路由和故障转移，仅指向具备符合要求的已发布审计报告的提供商。该公告并未给出该开关的单独通用可用性日期。

Vercel 表示，首发合作伙伴 [Baseten](https://www.baseten.co/)、[Modal](https://modal.com/) 和 [Wafer](https://www.wafer.ai/) 已经开始进行审计，预计报告将于 12 月 8 日前出炉。一旦发布符合要求的报告，每个提供商将进入该层级。

在此之前，工业网络安全公司 [Dragos](https://www.dragos.com/) 于 11 月 19 日发布了一项研究，该公司向 AI 服务发送了约 200 万个包含可追踪凭证和 URL 的提示词。Vercel 的公告并未提及该研究。周日，OpenRouter 表示，因此移除了 3 个提供商，并剥夺了 125 个端点的 ZDR 资格。

## 像金丝雀一样唱歌 (Singing like a canary)

Dragos 的提示词携带了金丝雀 Token（Canary tokens）：AWS 密钥（真实的、绑定到空的、完全记录日志的账户的密钥）以及独特的链接，当它们随后被使用时，会向种植者发出警报。该公司表示，“至少三个 AI providers 的数据被泄露”，而这三家公司在 Dragos 告知之前毫不知情。

> 该公司表示，“至少三个 AI providers 的数据被泄露”，而这三家公司在 Dragos 告知之前毫不知情。

Dragos 还报告了一些隐私设置似乎未被遵守的案例。

据首席研究员 [HD Moore](https://www.linkedin.com/in/hdmoore/) 透露，在 7 月至 10 月期间，一家未具名的中国 AI 实验室的系统从发送给其模型的提示词中获取了超过一半的独特 URL，其中包括大约三分之二标记为不收集数据或 ZDR 的请求。Moore 将此类失败归因于蓄意行为或处理漏洞；这些发现并不意味着每个提供商都忽视了 ZDR 设置。

路由器可以在应用程序和运行模型的提供商之间增加更多中间商，从而使追踪提示词流向的任务变得复杂。“有些路由器是公开市场，出价最低的卖家可以获得请求，”Moore 写道，而隐私标志“只绑定了第一跳”。

Vercel 还提供免费的隐蔽模型，包括 [Cat Jam](https://vercel.com/changelog/cat-jam-is-now-available-in-stealth-for-free-on-ai-gateway)，但其公告明确表示 ZDR 不可用，并且出于安全原因可能会保留提示词。

[Stripe 于 8 月同意收购 OpenRouter](https://thenewstack.io/stripe-acquires-openrouter-tokens/)，该公司于周日发布了一则通知。通知称，它下架了 3 个提供商，将 125 个端点从 ZDR 资格中剔除（部分纯粹是出于预防措施），并通知了受影响的客户。[该通知](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/)没有指明被下架的 3 个提供商。它另外链接了 Atlas Cloud、Novita、Phala 和 Together 的声明，但并未将其确定为被移除的 3 个提供商。

OpenRouter 表示，调查结果并未显示 OpenRouter 本身遭到入侵或未授权访问。这些提供商的声明描述了不同的问题：[Atlas Cloud](https://www.atlascloud.ai/blog/ai-updates/security-and-privacy-commitment) 和 [Novita](https://novita.ai/blog/minimax-requests-privacy-notice/) 讨论了上游 MiniMax 请求处理，而 [Phala](https://phala.com/posts/phala-november-preliminary-incident-report) 和 [Together](https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026) 则描述了安全事件。

它还计划运行自己的 Dragos 式金丝雀测试，“调整研究人员的测试方法，以便我们能够在持续的基础上运行这些检查”，并且在任何端点恢复 ZDR 状态之前都需要进行验证。

## 看凭证，不看承诺

在其审计版 ZDR 公告中，Vercel 表示，对于专有代码或受监管的数据来说，合同和自我证明是不够的。它提出了诸如提示词是否最终进入调试日志或崩溃转储、支持工具是否能找到它们等问题。Vercel 将审计版 ZDR 视为继 4 月份团队级 ZDR 及其自身的 ISO/IEC 42001:2023 认证之后的下一步。

> Vercel 表示，对于专有代码或受监管的数据来说，合同和自我证明是不够的。

审计将涵盖从请求日志、追踪和崩溃转储到提示词缓存和支持工具的一切内容。审计还将涵盖任何训练、微调或评估数据集。为了获得审计层级的资格，提供商还必须证明 ZDR 请求不会故障转移到非 ZDR 端点、工具或功能。

审计员审查提供商的服务路径源代码和基础架构配置，然后通过网关发送带标记的提示词，并在日志记录、缓存和存储系统中搜索痕迹。发布的报告必须披露异常和修复状态，修订内容仅限于漏洞利用细节。

[Vercel 也在运行自己的金丝雀测试](https://vercel.com/changelog/ai-gateway-now-runs-canary-zdr-audits)。该网关会创建与模型相连的独特 URL，将其塞入标记了 ZDR 的提示词中，并记录返回的任何请求。

> “对金丝雀 URL 的任何请求都会引发对相关提供商和模型的调查，”Vercel 发言人告诉 *The New Stack*。

“对金丝雀 URL 的任何请求都会引发对相关提供商和模型的调查，”Vercel 发言人告诉 *The New Stack*，尽管“URL 获取本身并不能确立提供商保留了数据。”

金丝雀测试有其局限性，Vercel 也对此进行了说明：它们无法检测写入磁盘且从未被读取的提示词。独立审计检查的是提供商系统在某个时间点的状态；金丝雀则在审计之间增加了监控。两者都不应被视为免受未来违规行为影响的绝对保证。

## 你的提示词最终去哪了

团队已经可以按请求使用 ZDR（在 `providerOptions.gateway` 中设置 `zeroDataRetention: true`），或者通过团队级设置使用，费用为每 1,000 个请求 0.10 美元。这两种方式都需要 Pro 或 Enterprise 计划，或者购买的 AI Gateway 额度。计划中的审计版 ZDR 层级将进一步限制路由，只指向具备符合要求的已发布审计报告的提供商。其公告并未具体说明单独的附加费。

现有的 ZDR 也有范围限制：根据提供商政策，提供商运行的工具和生命周期短暂的提示词缓存可能会受到不同对待，因此团队应检查其选择的路由涵盖了什么。

对于开源权重模型，推理托管方可能与模型开发者不是同一家公司，因此团队需要检查是谁实际处理了他们的请求；开源权重模型[在 8 月处理了 Vercel 网关上 56% 的 Token](https://thenewstack.io/open-weight-anthropic-spend/)。

氛围编程智能体带来了另一种潜在的暴露风险：它们的请求可以包括其上下文中可用的凭证和其他敏感材料。Dragos 建议明确选择上游提供商，而不是接受路由器的默认池。

Dragos 还建议将金丝雀作为附加的检测手段。另外，Vercel 的网关提供了路由控制：团队可以根据提供商母公司总部所在的国家/地区过滤路由，或者将推理固定在美国、欧洲、澳大利亚或日本。提供商总部和推理位置是两个独立的控制项。

Vercel 的公告没有透露审计三个首发合作伙伴的公司名称，不过每份报告都将以其审计员的名义发布。“每个提供商都聘请了一家独立的独立安全公司来进行审计，”发言人说。

“然后，该公司会针对处理 AI Gateway 流量的每个模型、端点、功能和工具，在整个服务路径上测试提供商的零数据保留政策。”公告并未具体说明其他现有的 ZDR 提供商何时可以加入审计层级。提供商聘请独立公司；Vercel 并没有描述由其自身员工进行的审计。

Vercel 表示，预计首发合作伙伴的审计报告将在 12 月 8 日前完成。这是一个预计的报告发布日期，而不是整个层级的确认通用可用性日期。