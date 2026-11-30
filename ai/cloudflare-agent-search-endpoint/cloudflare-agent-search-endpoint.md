<!--
title: 智能体检索难题
cover: https://cdn.thenewstack.io/media/2026/11/7ea76efc-growtika-o7uvqahgeos-unsplash-1024x576.jpg
summary: Cloudflare推出了可让网站一键支持智能体搜索的新功能，旨在提高AI代理获取信息的效率。然而，这项技术让网站所有者面临额外的检索基础设施成本，引发了关于AI时代网络经济与成本承担的新讨论。
-->

Cloudflare推出了可让网站一键支持智能体搜索的新功能，旨在提高AI代理获取信息的效率。然而，这项技术让网站所有者面临额外的检索基础设施成本，引发了关于AI时代网络经济与成本承担的新讨论。

> 译自：[The agent retrieval problem](https://thenewstack.io/cloudflare-agent-search-endpoint/)
> 
> 作者：Paul Sawers

Cloudflare 宣布推出一项新功能，使 AI 智能体能够更轻松地从网站中查找并检索相关信息，帮助网站所有者只需轻轻一拨开关，就能让智能体直接搜索其内容。

然而，此举可能会给网站所有者带来成本代价，他们需要承担相关的搜索基础设施费用。

这项名为[面向智能体的搜索](https://developers.cloudflare.com/ai-search/how-to/search-for-agents/)（Search for Agents）的功能，建立在 Cloudflare 的其他旨在让 AI 系统更容易访问网络的倡议基础之上。上个月，该公司[正式推出了 AI 搜索](https://blog.cloudflare.com/ai-search-ga/)（AI Search），这是一项托管服务，使开发人员能够索引自己的数据并将搜索功能集成到应用程序和智能体中。这正是“面向智能体搜索”的底层搜索基础设施。

早在 2 月份，Cloudflare [还推出了面向智能体的 Markdown](https://thenewstack.io/cloudflares-markdown-for-agents-automatically-make-websites-more-aifriendly/)（Markdown for Agents），它能自动将 HTML 页面转换为轻量级的基于文本的格式，供 AI 智能体更高效地消费——这是网络[更广泛演进](http://thenewstack.io/intent-engineering-ai-agents/)的一部分，旨在同时适应人类和机器访问者。

“面向智能体搜索”通过为网站提供自己的、可被智能体发现的搜索 API，将这一进程推向了深入。它允许智能体直接查询网站内容，而不必浏览各个页面来查找所需信息。

## 智能体检索难题

早在 9 月份，开发者文档平台 [Mintlify 就指出了一个问题](https://www.mintlify.com/blog/scaling-llms-txt)，该问题涉及 `llms.txt`，这是一个向 AI 智能体提供网站内容地图的文件。大型文档网站触及了 Mintlify 对这些文件设定的 10,000 字符限制，导致某些页面被省略。该公司通过引入更小的索引文件层级来解决这个问题，使智能体能够发现所有可用页面，而不必加载整个索引。

这个问题对 Mintlify 尤为重要，该公司在 [4 月份报告称](https://www.mintlify.com/blog/state-of-ai)，在其平台驱动的文档网站中，AI 编码智能体占了请求总数的 45.3%，几乎与传统浏览器流量持平。

就 Cloudflare 而言，该公司也[在去年报告称](https://blog.cloudflare.com/radar-2025-year-in-review/)，由用户查询触发的 AI 爬取在 2025 年增长了二十多倍。

即便有了 Mintlify 等引入的改进，智能体仍然必须浏览网站的内容索引才能找到所需的信息。“面向智能体搜索”试图通过允许智能体直接查询网站来绕过这一过程。

在周三发布的一篇[博客文章中](https://blog.cloudflare.com/search-for-agents/)，该公司详细介绍了网站运营商如何通过其域名 Cloudflare 仪表板的*快速操作*（Quick Actions）部分或以编程方式通过 API 来启用目前处于测试阶段的该功能。

![Enabling Search for Agents.](https://cdn.thenewstack.io/media/2026/11/beb455fb-search-for-agents-beta-interface-2-1024x346.png)

*启用面向智能体搜索。*

激活后，Cloudflare 会配置一个专用的 AI 搜索实例，并开始抓取和索引网站内容。随后，网站运营商可以从其 AI 搜索仪表板管理该实例，调整缓存和启用重排（reranking）等设置，以提高搜索结果的相关性。

![A website's AI Search instance](https://cdn.thenewstack.io/media/2026/11/75ecb04e-screenshotexample.webp)

*网站的 AI 搜索实例*

Cloudflare 还将指令插入到每个页面的元数据中，告知访问的智能体搜索 API 的位置以及如何使用它。对于已启用“面向智能体搜索 Markdown”的网站，这些指令也会包含在 Markdown 文档的 YAML 前端信息（front matter）中。

然后，智能体可以将关键词或自然语言问题发送到网站的 `/.well-known/search` 端点，并在 Markdown 中接收来自网站内容的 相关摘录。智能体可以使用这些内容来针对用户的提问生成自己的回答。

## 谁来为智能体搜索付费？

“面向智能体搜索”适用于所有 Cloudflare 计划，包括其免费层级。然而，随着 [AI 搜索计费](https://developers.cloudflare.com/ai-search/platform/limits-pricing/)定于 12 月 1 日开始，希望让 AI 智能体更容易访问其内容的网站所有者需要考虑成本问题。

每个账户每月可获得 500 万个摄取 Token（ingestion tokens）、10 GB-月的存储空间，以及语义搜索和全文搜索各 1,000 次查询的配额。超出这些配额后，Cloudflare 将收取每百万个摄取 Token 0.75 美元、每 GB-月存储空间 2 美元、每 1,000 次语义/向量或混合查询 0.75 美元，以及每 1,000 次全文查询 0.10 美元的费用。

此外，Cloudflare 可以抓取多少内容来填充搜索索引也存在限制。使用 Workers 免费计划的客户每天限制抓取 500 个页面，而付费客户则没有每日抓取限制。两者在单次发现抓取中均受到 100,000 个页面的限制。

在 Cloudflare 为帮助网站所有者从 AI 流量中变现而做出更广泛努力的背景下，这引发了一个有趣的问题。去年 7 月，该公司[推出了按抓取付费](https://blog.cloudflare.com/introducing-pay-per-crawl/)（pay-per-crawl）功能，使网站所有者能够就获取单个页面向 AI 公司收费。今年 7 月，该公司进一步推进这一倡议，转向按使用付费（pay-per-use），即当内容出现在 AI 生成的回答中时，发布商将获得补偿。正如 *The New Stack* [当时报道的那样](https://thenewstack.io/cloudflare-ai-web-economics/)，这是构建 AI 网络经济层更广泛努力的一部分。

随后[在 9 月份](https://blog.cloudflare.com/monetization-gateway-beta/)，Cloudflare [在其封闭测试版中推出了变现网关](https://thenewstack.io/cloudflare-x402-agent-spending/)（Monetization Gateway），使域所有者能够使用 x402 支付协议向访问网站、API、MCP 工具和数据集的 AI 智能体收费。

在此背景下，“面向智能体搜索”的经济学特性尤为引人注目。在过去 18 个月中，Cloudflare 花费了大量时间开发让网站所有者从 AI 流量中产生收入的方法，而现在它却要求这些相同的网站所有者承担让其内容更容易被 AI 智能体访问的成本。

> “我们的数据表明，智能体现在已经超过了使用互联网的人类，并且是任何网站所有者不可忽视的重要受众。”

那么，网站所有者吸收这些成本的动力是什么？Cloudflare 工程副总裁 [Celso Martinho](https://www.linkedin.com/in/celsomartinho/) 表示，这归结于 AI 智能体作为独立受众群体的重要性日益增加。

Martinho 告诉 *The New Stack*：“我们的数据表明，智能体现在已经超过了使用互联网的人类，并且是任何网站所有者不可忽视的重要受众。”

作为背景，Cloudflare 早在 6 月份就报告称，包括 AI 智能体在内的网络机器人[占其网络上](https://searchengineland.com/cloudflare-bots-webpage-requests-479608) HTML 页面请求的 57%。Martinho 还指出了一些现有工具，例如 Cloudflare 的 [AI 爬取控制](https://developers.cloudflare.com/ai-crawl-control/)和 [x402 支付协议](https://x402.org/)，网站运营商可以使用它们来管理和变现对其内容的访问。

此外，该公司还计划将 Cloudflare 的变现网关扩展到覆盖新的搜索端点，这将使网站所有者能够直接向智能体收取搜索查询费用。

Martinho 表示：“我们正致力于为变现网关添加对‘面向智能体搜索’和其他智能体内容 API 的一流支持”，尽管他没有提供具体的时间表。

目前，这些搜索成本仍由网站所有者承担。

## 智能体搜索的共同语言？

虽然公司当然可以构建和公开自己的搜索 API，“面向智能体搜索”本质上为 Cloudflare 客户提供现成的解决方案。据 Martinho 称，具有网页浏览功能的现有智能体应该能够发现并使用这些端点，而开发人员无需构建专用的集成。

Martinho 说，Cloudflare 已经在其自己的博客和开发者文档网站上对该方法进行了广泛的测试，“证明了使用搜索 API 比抓取单个页面来寻找答案对智能体来说更有效率。”

> “使用搜索 API 比抓取单个页面来寻找答案对智能体来说更有效率。”

整个行业一直在做出更广泛的努力，以标准化 AI 智能体与其周围世界交互的方式。去年 12 月，Linux 基金会[宣布](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation)成立智能体 AI 基金会（[AAIF](https://aaif.io/)），Cloudflare 是其创始成员之一。该基金会汇集了诸如模型上下文协议（[MCP](https://thenewstack.io/mcp-skills-tasks-claude/)）、AGENTS.md 和 [Goose 等项目](https://thenewstack.io/block-goose-agentic-foundation/)，将它们置于一个共同的屋檐下。

不过就目前而言，Cloudflare 正在奉行自己的一套搜索端点发现方法。

Martinho 说：“智能体在适应不同的指令和网络协议方面做得非常好，”并补充说，Cloudflare 通过诸如 [Radar 的 AI 洞察](https://radar.cloudflare.com/ai-insights)和[智能体就绪项目](https://isitagentready.com/)等倡议对智能体行为的研究，为其选择“面向智能体搜索”的技术提供了参考。

Cloudflare 的方法借鉴了既定的网络规范，例如[知名 URI](https://www.rfc-editor.org/info/rfc8615/) 和 HTTP GET，以及更新的 [HTTP QUERY 方法](https://www.rfc-editor.org/info/rfc10008/)——这是一项由互联网工程任务组（IETF）提出的标准，由 Cloudflare 工程师 [James Snell](https://www.linkedin.com/in/jasnell/) 共同撰写。

不过，Martinho 承认行业在此领域做出更广泛共同努力的价值。

Martinho 说：“互操作性绝对重要。跨提供商发现搜索端点的通用方法也是合情合理的。”