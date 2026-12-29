<!--
title: 把隐私承诺付诸实战：OpenRouter如何用金丝雀测试揪出泄密者
cover: https://cdn.thenewstack.io/media/2026/12/94a4146f-naila-conita-_enl-oaqx7u-unsplash-1024x576.png
summary: OpenRouter推出重大安全升级，通过向所有推理端点发送包含可追踪凭证的测试提示词（金丝雀测试）、引入认证零数据保留（ZDR）审核、四级服务商分类及TEE加密推理，全面整顿AI推理供应链，确保用户隐私承诺落到实处。
-->

OpenRouter推出重大安全升级，通过向所有推理端点发送包含可追踪凭证的测试提示词（金丝雀测试）、引入认证零数据保留（ZDR）审核、四级服务商分类及TEE加密推理，全面整顿AI推理供应链，确保用户隐私承诺落到实处。

> 译自：[Putting privacy promises to the test](https://thenewstack.io/openrouter-canary-tokens-zdr/)
> 
> 作者：Paul Sawers

[OpenRouter](https://openrouter.ai/) 透露，目前它正在向平台上所有 1,436 个推理端点发送包含可追踪凭证和链接的测试提示词。这是在经历上个月多家 AI 推理提供商[披露数据泄露事件](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens)后，其更广泛安全大修的一部分。

在一篇[博客文章](https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/)中，OpenRouter 还宣布了认证零数据保留（Verified Zero Data Retention，简称 [ZDR](https://openrouter.ai/docs/guides/features/zdr)），该功能引入了对提供商数据处理实践的独立审计；[全新的四级提供商分类系统](https://openrouter.ai/blog/announcements/provider-security-transparency/)；使用可信执行环境（[TEEs](https://openrouter.ai/blog/announcements/tee-encrypted-inference/)）的加密推理；以及用于检测从未公开的第三方路由到未经授权的模型替换等所有情况的[端点指纹识别](https://openrouter.ai/blog/announcements/provider-canary-testing/)。

## 把隐私承诺付诸实战

OpenRouter 的新安全措施根源于网络安全公司 [Dragos](https://www.dragos.com/) 对 AI 推理供应链长达数月的调查。在 7 月至 11 月期间，其研究人员向 AI 服务发送了大约 200 万个包含可追踪凭证和 URL 的提示词。

Dragos 的首席研究官 [HD Moore](https://www.linkedin.com/in/hdmoore/) 上个月在一篇[博客文章](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens)中详细介绍了这些发现。

Moore 当时写道：“我们想要了解推理数据在离开客户环境后会发生什么。”

研究人员在三个未具名的推理提供商处发现了安全漏洞，在 Dragos 联系他们之前，这三家公司对这些事件毫不知情。他们还发现了处理推理请求的未公开中间商的证据，以及提供商未能遵守客户数据保留设置的情况。

正如 *The New Stack* [当时报道的那样](https://thenewstack.io/vercel-audited-zdr-inference/)，Vercel 随后为其 AI Gateway [宣布](https://vercel.com/blog/introducing-audited-zdr-on-ai-gateway)了一个经过审计的 ZDR 层，要求提供商发布支持其数据 retention 声明的独立安全审计。

与此同时，OpenRouter [当时表示](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/)，它已从其平台上删除了三个提供商，撤销了 125 个端点的 ZDR 资格，并通知了可能受影响的客户。该公司还承诺采用 Dragos 的测试方法对其推理提供商进行持续监控——这一承诺现已成为现实。

## 超越隐私政策

OpenRouter 的[金丝雀测试程序](https://openrouter.ai/blog/announcements/provider-canary-testing/)横跨 88 个推理提供商，无论它们是否提供 ZDR。该公司定期发送自己的测试请求，其中包含不具有任何访问权限的可追踪链接或凭证。每个测试都包含一个唯一标识符，如果随后有人试图使用这些数据，OpenRouter 就能确定是*哪个*端点接收了这些数据。

OpenRouter 产品营销总监 [Sasha Blumenfeld](https://www.linkedin.com/in/alexandrablumenfeld/) 在公司的博客文章中解释说，金丝雀在推理请求完成后仍然处于活动状态，可能会在几天后暴露从日志或备份中检索到的数据。

Blumenfeld 写道：“因为每个陷阱都是为单个探测定制的，所以每一次命中都可以直接映射回接收到提示词的具体端点。”

在推理过程中获取链接可能是合法的，但在请求完成后*再*访问它，则可能表明提示词被保留并随后遭到暴露或滥用。

> “因为每个陷阱都是为单个探测定制的，所以每一次命中都可以直接映射回接收到提示词的具体端点。”

OpenRouter 还在测试端点的行为差异，检查网络连接、响应时间和缓存模式等因素。这有助于识别将推理提供商的请求转发给未公开的第三方、提供与宣传不符的模型或不准确报告 Token 消耗的提供商。

Blumenfeld 补充道：“你不需要听信提供商的一面之词。一个保留并接触提示词的提供商会被它自己的行为抓包，并将被移除。”

> “一个保留并接触提示词的提供商会被它自己的行为抓包，并将被移除。”

在 ZDR 下，提供商承诺在请求处理完毕后丢弃提示词和响应。然而，金丝雀无法检测到被存储但从未被访问的数据。这就是 OpenRouter 新的认证 ZDR 层发挥作用的地方，独立的安全性公司对提供商的源代码和基础设施进行季度审计，以确定提示词和响应是否被保留。

云基础设施公司 [Modal](https://openrouter.ai/provider/modal) 是第一家通过独立审计获得资格的此类提供商。然而，主要的云公司和模型开发商可以通过单独的第三方风险评估流程获得资格，Google Vertex AI、Amazon Bedrock 和 OpenAI 已经走通了这条路。

虽然 Vercel 要求提供商发布其完整的独立审计报告，但 OpenRouter 直接接收这些报告，并发布方法论和发现的摘要，以及签名的通过/失败证明。开发人员还可以查看每个经过审计的提供商最近一次接受审计的时间。

认证 ZDR 无需额外付费，客户可以通过其账户设置将推理请求限制在符合条件的端点上。

![OpenRouter’s privacy settings allow customers to restrict inference to Verified ZDR endpoints. ](https://cdn.thenewstack.io/media/2026/12/6ffb4984-securing-the-inference-supply-chain-zdr-settings-1024x328.png)

*OpenRouter 的隐私设置允许客户将推理限制在认证 ZDR 端点上。（图片来源：OpenRouter。）*

从周四开始，OpenRouter 还将引入四种提供商分类：临时（Provisional）、安全保留（Safety Retention）、标准 ZDR（Standard ZDR）和认证 ZDR（Verified ZDR）。新提供商或未经验证的提供商将被排除在默认路由之外，需要客户明确选择加入，而安全保留类别的提供商可以为滥用预防目的保留数据，但不能将其用于训练。

OpenRouter 的[提供商目录](https://openrouter.ai/providers)还为开发人员提供了有关处理其请求的公司的附加信息，包括其数据中心所在地、最近一次接受渗透测试的时间以及是否持有相关的安全认证。

![OpenRouter displays data retention policies alongside individual inference providers.](https://cdn.thenewstack.io/media/2026/12/0c44ec90-securing-the-inference-supply-chain-provider-shields-1024x596.png)

*OpenRouter 在各个推理提供商旁显示数据保留策略。（图片来源：OpenRouter。）*

对于特别敏感的应用，OpenRouter 还正式[宣布](https://openrouter.ai/blog/announcements/tee-encrypted-inference/)支持基于 TEE 的加密推理，目前已在来自四家提供商（NEAR AI、Cohere、Tinfoil 和 Chutes）的 16 个模型中可用。

第一个 TEE 端点于 12 月 2 日悄然上线，OpenRouter 报告称，在周一的公告发布之前，已处理了超过 110 万个请求和大约 760 亿个 Token。

> “你可以充满信心地在更多工作中使用 AI，同时仍然跨提供商进行路由以获取价格和速度优势。”

开发人员可以在模型标识符后附加 `:tee`，以确保他们的请求被路由到旨在防止推理提供商访问提示词和响应的硬件隔离环境中。不过，OpenRouter 自身仍然以纯文本形式处理数据。

Blumenfeld 补充道：“结果是：你可以充满信心地在更多工作中使用 AI，同时仍然跨提供商进行路由以获取价格和速度优势。”

这次安全大修大约发生在支付基础设施巨头 Stripe 宣布[计划以 70 多亿美元收购 OpenRouter](https://thenewstack.io/stripe-acquires-openrouter-tokens/) 四个月后，Stripe 于 11 月 10 日[确认](https://x.com/stripe/status/2120240651778355306)了该交易的完成。