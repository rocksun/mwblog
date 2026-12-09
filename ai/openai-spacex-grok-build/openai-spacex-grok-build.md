<!--
title: OpenAI与SpaceX打破僵局：GPT模型重回Grok Build，但开发者需额外付费
cover: https://cdn.thenewstack.io/media/2026/12/d0163108-getty-images-g1hetp1j-hw-unsplash-scaled.png
summary: OpenAI与SpaceX经过三个月的僵局后达成协议，OpenAI的最新模型（包括Astra和GPT-6系列）将重新登陆更名后的Grok Build。然而，开发者在使用这些第三方模型时需要按标准API费率额外支付费用，这引发了社区的广泛讨论与部分用户的不满。
-->

OpenAI与SpaceX经过三个月的僵局后达成协议，OpenAI的最新模型（包括Astra和GPT-6系列）将重新登陆更名后的Grok Build。然而，开发者在使用这些第三方模型时需要按标准API费率额外支付费用，这引发了社区的广泛讨论与部分用户的不满。

> 译自：["This is a nothingburger": OpenAI and SpaceX end 3-month standoff, but Grok Build subscribers will pay extra for GPT models](https://thenewstack.io/openai-spacex-grok-build/)
> 
> 作者：Paul Sawers

"这是一个无聊的空洞消息"：OpenAI与SpaceX结束了长达3个月的僵局，但Grok Build订阅用户需要为GPT模型支付额外费用

在OpenAI[宣布撤销](https://thenewstack.io/openai-cuts-cursor-spacex/)对Cursor对其模型的直接访问权限三个多月后——此前这家AI编程公司被埃隆·马斯克的SpaceX以[600亿美元收购](https://cursor.com/blog/joining-spacex)——这两家公司终于达成了一项协议，将通过新更名的Grok Build提供OpenAI的最新模型。

周三晚间，OpenAI在X上[确认](https://x.com/OpenAI/status/2128275305320399293)已与SpaceX达成一项新协议，其中包括提供其最强大的模型[Astra](https://thenewstack.io/astra-hides-coding-failures/)。

> 这一宣布恰逢SpaceX将Cursor并入其Grok Build品牌同一周，此举统一了其桌面端和终端的AI编程产品。

该公司写道：“在一起，我们取得了重要的技术进展，这将使我们能够将模型继续保留在开发者每天使用的工具中。”

这项技术进展具体包含什么尚不清楚。在8月[宣布其决定](https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/)时，OpenAI曾指出马斯克旗下的公司此前存在违约行为，包括xAI使用OpenAI模型进行蒸馏。这两家公司可能已经开发了技术保障措施来解决这些担忧，不过双方均未详细说明新协议的条款。

最初，OpenAI曾表示将从11月12日起撤销对其模型的访问权限，这一截止日期被“临时延长”，直到现在才有进一步更新。最新公告发布于SpaceX将Cursor并入Grok Build品牌同一周，统一了其桌面端和终端的AI编程产品。

正如《The New Stack》在[周二报道的那样](https://thenewstack.io/spacex-cursor-grok-build/)，该公司对其与OpenAI的关系释放了混杂的信号。在大肆宣传对Anthropic和Google模型支持的同时，它在其Grok Build模型选择功能的演示中明显省略了OpenAI，并从其专门的模型文档中删除了对该公司的引用。

![Grok Build 中的第三方模型。](https://cdn.thenewstack.io/media/2026/12/43383b39-modelcoice.gif)

*Grok Build 中的第三方模型 —— 去掉了 GPT。*

然而，在随附的更新日志和Grok Build产品页面上，仍然提到了OpenAI。

在其周三于X上发布的[自己的帖子中](https://x.com/build/status/2128274521883054094)，Grok Build也确认了对整个GPT-6系列模型的支持，并发布了更新的产品演示，在模型选择器中展示了GPT-6.2 SOL和GPT-6.2 Astra。

该公司写道：“我们致力于支持各种第三方模型，以便您可以选择使用什么。”

![GPT 模型现在出现在 Grok Build 中。](https://cdn.thenewstack.io/media/2026/12/c8bf7a3e-gptmodelsingrokbuild.gif)

*GPT 模型现在出现在 Grok Build 中。*

不过，对于开发者而言，重新获得OpenAI模型的支持伴随着一些财务上的考虑。而对于OpenAI本身，该协议引发了人们对与SpaceX建立更紧密的商业关系可能意味着什么的疑问。

## 模型随心选，但需付代价

值得注意的是，SpaceX在[10月份彻底调整了Cursor的定价](https://thenewstack.io/x-subscription-cursor-pricing/)，将该编程工具与其自己的Grok系列模型（Grok Bot）以及X Premium捆绑在单一订阅中。

虽然新计划包括更多使用SpaceX自家模型的使用额度，但选择第三方模型的开发者必须按标准API费率单独付费，即使在每月200美元的高端套餐中也是如此。目前，使用旧版套餐的现有Cursor订阅者暂时被允许保留其包含的第三方模型额度。

[对周三公告作出回应的开发者](https://x.com/attmous/status/2128283697225044426?s=20)也[没有忽视这一区别](https://x.com/ishuagra02/status/2128297264410218967?s=20)，[鉴于涉及的额外成本](https://x.com/ishuagra02/status/2128296888713830563?a=lPr9rWTjMbZSUw5gDO4&s=20)，几位开发者对这笔交易的价值提出了质疑。

[一位用户在X上写道](https://x.com/ishuagra02/status/2128296888713830563?a=lPr9rWTjMbZSUw5gDO4&s=20)：“这本来很棒，直到我意识到Grok Build的付费计划不像以前那样包含第三方模型的使用额度了，所以这是一个无聊的空洞消息。”

知名YouTuber、[T3 Code](https://t3.codes/)创始人[Theo Browne](https://www.linkedin.com/in/t3gg/)也呼应了这种观点，他认为新的定价结构削弱了Grok Build相对于竞争对手AI编程工具的吸引力。

> “当你使用其他工具可以在更好的模型上获得更多使用额度时，这很难推荐。”

Browne[写道](https://x.com/theo/status/2128310795385840058?s=20)：“非Grok模型不再包含在Cursor（又名Grok Build）订阅中。这意味着OpenAI、Claude和Gemini模型需要付费购买额度才能使用。当你使用其他工具可以在更好的模型上获得更多使用额度时，这很难推荐。”

开源DocuSign替代方案Documenso的全栈开发人员[Catalin Pit](https://www.linkedin.com/in/catalinpit/)也分享了他升级订阅后的体验，暗示这些变化可能会赶走一些长期使用Cursor的用户。

Pit[在X上写道](https://x.com/catalinmpit/status/2128179831758344249?a=lCOiiqjHcXAIGSnbEHo&s=20)：“我美丽的Cursor不见了。当我升级到年费计划时，我的使用额度被重置了。仅仅1小时后，我已经用掉了非Grok模型限制的11%。”

他补充道：“是时候向Cursor说再见了。”

早在8月，Cursor联合创始人兼CEO Michael Truell就[透露](https://x.com/mntruell/status/2093532254006063557)，OpenAI模型仅占Cursor用户流量的5%。然而，对于一家以模型多样性建立声誉的编程平台而言，缺少一家领先的AI实验室将是一个显著的竞争劣势。

## 算力问题

鉴于马斯克与OpenAI CEO Sam Altman之间长期的恩怨，这项新协议引发了关于除了OpenAI在维持其在热门AI编程工具中的存在感这一显而易见的需求外，还可能涉及什么内容的猜测。

正如《The New Stack》在[8月报道的那样](https://thenewstack.io/anthropic-spacex-cursor-compute-openai/)，在OpenAI和SpaceX决裂的背景下，Anthropic对Cursor的持续支持尤其令人感兴趣，鉴于其与SpaceX本身的商业关系，[其中包括](https://thenewstack.io/anthropic-spacex-claude-limits/)一项[每月12.5亿美元的计算能力协议](https://www.sec.gov/Archives/edgar/data/1181412/000162828026040364/spaceexplorationtechnologib.htm)。

> 无论他们的分歧如何，马斯克和Altman可能会发现，他们有越来越令人信服的商业理由彼此开展业务。

SpaceX作为主要算力供应商的角色是否同样在其与OpenAI的和解中发挥了作用，目前尚不完全清楚。两家公司都没有披露任何此类安排，不过社交媒体上的[众多观察人士](https://x.com/MiaAI_lab/status/2128277713718849781)已经[提出了这种可能性](https://x.com/zephyr_z9/status/2128281853304188989)。

当然，OpenAI对算力的渴求没有丝毫减弱的迹象，该公司[上个月签署了一项为期六年的协议](https://tensorwave.com/blog/tensorwave-to-provide-openai-with-457-megawatts-of-amd-powered-ai-infrastructure)，从云提供商TensorWave获得457兆瓦的AMD动力基础设施。与此同时，SpaceX正寻求大幅扩展其算力业务，[上周获得监管批准](https://www.bbc.co.uk/news/articles/cwp836l8n1jgo)，可部署多达100万颗用于轨道数据中心的卫星。

马斯克[周六还表示](https://www.reuters.com/business/media-telecom/musk-says-google-is-interested-renting-more-computing-capacity-spacex-2026-11-28/)，Google有兴趣从SpaceX租赁更多的计算能力，此前两家公司已于6月[签署了一项每月9.2亿美元的算力能力协议](https://www.sec.gov/Archives/edgar/data/1181412/000162828026041150/spacexagreementfwp.htm)。

无论他们的分歧如何，马斯克和Altman可能会发现，他们有越来越令人信服的商业理由彼此开展业务。