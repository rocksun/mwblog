<!--
title: Cloudflare的秘密武器
cover: https://cdn.thenewstack.io/media/2026/12/8ee6d2fc-shiuly-suherni-n0u2yg0r3gq-unsplash-1024x698.png
summary: Cloudflare收购了开源配置与凭据管理工具Varlock及其开发团队，将其整合至Cloudflare Secrets Store。这是Cloudflare继Astro、VoidZero和Deno之后，在开源领域和前端生态的又一次重要战略布局，旨在更好地应对AI时代下的安全与开发需求。
-->

Cloudflare收购了开源配置与凭据管理工具Varlock及其开发团队，将其整合至Cloudflare Secrets Store。这是Cloudflare继Astro、VoidZero和Deno之后，在开源领域和前端生态的又一次重要战略布局，旨在更好地应对AI时代下的安全与开发需求。

> 译自：[Cloudflare’s secret sauce](https://thenewstack.io/cloudflare-acquires-varlock-secrets/)
> 
> 作者：Paul Sawers

随着 Cloudflare 宣布收购 [Varlock](https://varlock.dev/) 的团队，其开源开发者工具的收藏夹又添新成员。Varlock 是一个用于管理应用配置和保护敏感凭据安全的工具包。

在周三宣布收购的[博客文章](https://blog.cloudflare.com/varlock-joins-cloudflare/)中，Varlock 开发者 [DMNO](https://dmno.dev/) 的联合创始人 [Theo Ephraim](https://www.linkedin.com/in/theo-ephraim/) 与 Cloudflare 产品高级总监 [Brendan Irvine-Broque](https://www.linkedin.com/in/brendanirvinebroque/) 确认，Varlock 将继续保留在 MIT 开源许可证下，并继续支持其他供应商的平台和工具。与此同时，Ephraim [在 X 上发文确认](https://x.com/theozero/status/2128135117059350631?a=bcncU2k-01HUertEInM&s=20)，他在 Cloudflare 的新职责将超越 Varlock 本身。

他写道：“我将在整个平台上致力于 secrets DX（开发者体验）。”

> “我将在整个平台上致力于 secrets DX。”

## Cloudflare 的秘密武器

DMNO 由 Ephraim 和 [Phil Miller](https://www.linkedin.com/in/themillman/) 于 2024 年创立，最初开发了一个[同名的开源配置引擎](https://dmno.dev/)，允许开发者在 TypeScript 中定义、验证和管理应用设置以及密码凭据。次年，该公司[推出了 Varlock](http://www.linkedin.com/posts/themillman_tldr-weve-launched-something-new-its-share-7344052794229706752-j4oZ/)，这是一个围绕熟悉的 `.env` 文件格式构建的更简单的替代方案，此后将所有活跃开发都转移到了这个新项目上。与此同时，Miller [在 9 月](https://lnkd.in/p/ew4Jiw_Q)离开了公司。

通过 Varlock，开发者可以指定应用程序需要哪些环境变量、什么构成有效值，以及应该从何处检索敏感值。例如，开发者可以配置应用程序直接从 1Password 检索 Stripe API 密钥，而不必将凭据以明文形式存储在其机器上。Varlock 还具有安全保护措施，旨在防止凭据无意中出现在应用程序日志中或暴露给 AI 编码智能体。

Varlock 和 Cloudflare 之间已经有一些历史渊源，早在 3 月份，前者就[推出了](https://varlock.dev/blog/march-2026-recap/)专门的 [Cloudflare Workers 集成](https://varlock.dev/integrations/cloudflare/)。就在两个月前，Ephraim 还在大肆宣扬 Cloudflare 的优点，特别是作为在 AI 时代托管自建软件的经济实惠平台。他甚至整理了一份开源替代商业软件的列表，供开发者托管在他们自己的 Cloudflare 账户上。

> “我极度看好 Cloudflare 是构建和托管内容的最隹去处。”

Ephraim 当时[在 LinkedIn 上写道](https://lnkd.in/p/eeXhdqt3)：“在这个由 AI 驱动的 DIY/个性化/自托管/草率分叉的软件世界里，我极度看好 Cloudflare 是构建和托管内容的最隹去处。”

事实上，虽然 Varlock 尚未推出自己的托管服务，但 Cloudflare 已经很可能是此类服务的归宿。根据周三发布的收购公告，这些开发工作现在将投入到 [Cloudflare Secrets Store](https://developers.cloudflare.com/secrets-store/) 中去，这是一个用于在应用程序之间存储和共享凭据的集中式服务，[于去年 4 月推出](https://blog.cloudflare.com/secrets-store-beta/)。

## **不断壮大的 JavaScript 帝国**

Varlock 早期的大部分开发都围绕 JavaScript 生态系统展开，团队在推出后一个月内[推出了 Vite 和 Astro 的集成](https://varlock.dev/blog/july-2025-recap/)。值得注意的是，这两个开源项目现在都已经找到了归宿，落户 Cloudflare。

1 月份，[该公司收购了 Astro 的开发团队](https://thenewstack.io/cloudflare-acquires-team-behind-open-source-framework-astro/)（这是一个用于构建内容驱动网站的 Web 框架），随后在 [6 月收购了 VoidZero](https://thenewstack.io/cloudflare-voidzero-acquisition-vite/)，将 Vite、Vitest、Rolldown 和 Oxc 背后的开发者招至麾下。10 月份，[Cloudflare 还收购了 Deno](https://thenewstack.io/cloudflare-acquires-deno-ryan-dahl/)，这家由 Node.js 创始人 Ryan Dahl 联合创立的初创公司的工程师目前正致力于让 Cloudflare 的 Workers 编程模型更容易在独立管理的底层基础设施上运行。

已经有迹象表明，这些收购可能会导致各个项目之间更紧密的集成。在回应 X 上[一位开发者](https://x.com/developerzeke/status/2128150295192522962?a=rKFOzXYCMwztZr5PZig&s=20)表达希望将 Varlock 集成到 VoidZero 的统一 JavaScript 开发工具链 Vite+ 中时，Ephraim [确认](https://x.com/theozero/status/2128150430756839580?a=_VebJY2-1Beq9Z7aC5Y&s=20)双方即将展开讨论。

他写道：“很快就会与 Vite+ 团队进行交谈！会努力让它实现。”

房间里那头显而易见的“AI 大象”也是无法避开的。10 月份，[Cloudflare 开源了 Void](https://thenewstack.io/cloudflare-voidzero-void-vibe-coding/)，这是一个用于 Vite 应用的部署平台，VoidZero 最初打算将其商业化，旨在让 IT 部门能够监督员工使用 AI 构建的应用。与 Varlock 一样，Cloudflare 的收购意味着该团队可以放弃其自己的商业产品计划，而 Cloudflare 则可以从其底层基础设施的使用中受益。

收购 Deno 的动机之一是使 Cloudflare 的分布式计算模型更易于访问，Dahl [强调](https://deno.com/blog/cloudflare)它特别适合运行智能体。

与此同时，Varlock 带来了另一个正由智能体催生出新需求的领域的专业知识：应用程序及其构建智能体如何访问敏感凭据。

> “凭据管理是几乎每个应用的基础，然而大多数项目都缺乏单一真实来源，并依赖定制逻辑来加载和验证配置。”

Ephraim 和 Irvine-Broque 写道：“凭据管理是几乎每个应用的基础，然而大多数项目都缺乏单一真实来源，并依赖定制逻辑来加载和验证配置。编码智能体将这种脆弱的琐事变成了一个迫在眉睫的安全风险。”

然而，Cloudflare 不断增长的开源项目集合也引发了人们对其长期发展方向的质疑。Ephraim 和 Irvine-Broque 则指出 Cloudflare 对最近这两起收购的处理方式，以打消 Varlock 用户的顾虑。

他们写道：“Varlock 不会消失。凭借最近对 Astro 和 VoidZero 的收购，Cloudflare 拥有支持开源开发者工具以造福大众并保持中立的良好记录。Varlock 将保持开源（MIT 许可证），并致力于成为一个灵活的开源工具包，为最流行的凭据保管库和框架提供第一方插件。”

不过，这里有一个明显的遗漏。虽然 Cloudflare 已承诺继续开发 Astro 和 Vite，但 Deno 的独立运行时[正在被逐步关闭](https://thenewstack.io/cloudflare-decides-deno-runtime-wind-down/)，任何进一步的工作都将留给社区。Varlock 的用户将拭目以待，看看他们的项目最终会走哪条路。