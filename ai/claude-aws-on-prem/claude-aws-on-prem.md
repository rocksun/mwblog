<!--
title: Anthropic的Claude首次实现本地部署，被锁在AWS的“笼子”里
cover: https://cdn.thenewstack.io/media/2026/12/8a13eaa9-img_6173-1024x768.jpg
summary: Anthropic首次将其Claude模型引入本地数据中心，通过AWS AI Factories为超大型企业提供定制化私有部署方案，但门槛极高，仅限拥有数千块GPU和5至10兆瓦电力支持的巨头使用。
-->

Anthropic首次将其Claude模型引入本地数据中心，通过AWS AI Factories为超大型企业提供定制化私有部署方案，但门槛极高，仅限拥有数千块GPU和5至10兆瓦电力支持的巨头使用。

> 译自：[Anthropic’s Claude goes on-prem for the first time, locked in an AWS cage](https://thenewstack.io/claude-aws-on-prem/)
> 
> 作者：Frederic Lardinois

在周三的 [AWS re:Invent](https://reinvent.awsevents.com/) 大会上，AWS 和 Anthropic 宣布，企业和政府现在可以在自己的数据中心内部运行 Anthropic 的 Claude 模型。

但这里有一个条件：这是一个专门为全球少数几家最大型企业量身定制的解决方案，这些企业能够承担 5 到 10 兆瓦的电力承诺，以支持数据中心内的所有专用硬件和数千个 GPU。

尽管如此，这是 Anthropic 首次将其专有模型以本地部署（on-premises）的形式提供，目前将其引入本地的唯一途径是 [AWS AI Factories](https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/)——这是 AWS 在去年的 re:Invent 会议上推出的托管式本地 AI 基础设施服务。

此外，两家公司还推出了 [Amazon Bedrock 的 Claude Managed Agents](https://aws.amazon.com/bedrock/) 预览版。Anthropic 于 4 月在自己的平台上推出了一项运行 AI 智能体的服务 [Managed Agents](https://thenewstack.io/with-claude-managed-agents-anthropic-wants-to-run-your-ai-agents-for-you/)，并在 11 月的私有测试版中添加了[自托管版本](https://thenewstack.io/self-hosted-claude-managed-agents/)。新的 Bedrock 版本现在可以在客户自己的 AWS 账户中运行相同的智能体工具链。

至于 AI Factories，AWS 和 Anthropic 将允许客户运行 Claude Opus、Sonnet 和 Haiku，而 Claude Fable 仅限于特定地区。

客户可以通过在这些本地部署中运行的 Bedrock 访问这些模型（AWS 将与每个客户合作创建定制解决方案，通常还包括他们需要的其他 AWS 服务），就像在 AWS 区域中一样，并可以在其之上运行 Claude Code、Claude Cowork 和 Claude 聊天应用。

土耳其银行 Akbank 和巴西法律科技公司 Forlex 是首批客户之一，而巴西能源公司 Petrobras 表示仍在探索该选项。

### AI Factories 并非适合所有人

在硬件方面，AI Factories 将 AWS 托管机架（配备 Trainium 芯片或 Nvidia GPU）以及一整套 AWS 服务（如 Bedrock 和 [SageMaker AI](https://aws.amazon.com/sagemaker/)）部署到客户自己的设施中。客户必须提供建筑物、电力和冷却设施。AWS 负责运行其他所有内容。

显而易见，这不是一款适合普通企业的产品。AWS 全球专家组织高级计算总监 Thierry Pellegrino 告诉 *The New Stack*，典型的 AI Factory 从数千个 GPU 和 5 到 10 兆瓦的电力开始起步。

“这并不适合所有人。这不适合我。我猜它也不适合你，”他说。他指出，即使在财富 500 强中，也不是每家公司都有胃口进行如此规模的 GPU 部署。

但他表示，医疗保健、金融服务和制造企业，以及具有严格主权规则的国家对此表现出了兴趣。

Pellegrino 指出，有时将数据保留在本地的原因甚至不完全是出于技术原因。

“如果我是一家公司，我的业务建立在我的数据之上，可能每天都有人对我说，你的数据是安全的、加密的，等等。但这种情感上的障碍可能很难克服，以至于你决定必须把数据留在自己的环境中，”他说。

这是一种代价高昂的情感，但正如 Pellegrino 所指出的，其中一些公司非常成功，完全承担得起。

建立一个 AI Factory 并非易事，速度也不快，这是一个相当复杂的过程。AWS 首先会审核客户的数据中心及其可用的电力、冷却和物理安全性，Pellegrino 表示这大约需要六个月的时间。部署机架并加载客户需要的 AWS 服务还需要三到六个月。

“我们在这些方面绝不妥协，因为它最终运行的仍然是 AWS 及其之上的平台，”Pellegrino 说。“如果你妥协了，那么你就在我们的安全声明中埋下了木马。我们极其厌恶这一点。”

他解释说，AI Factories 建立在 AWS 的专用本地可用区（Dedicated Local Zones）的基础之上，该可用区将 AWS 区域的子集放入客户的设施中。每个安装都根据客户的需求进行定制，而不是盲目运送 AWS 在其区域中提供的所有服务。

### 为什么 Anthropic 选择 AWS

对于模型提供商而言，将其权重（weights）放入别人的建筑物中也是一个巨大的要求，绝不会轻易做出决定。

AWS 认为，其 [Nitro System](https://aws.amazon.com/ec2/nitro/)（现在为其 Nvidia GPU 以及自研 Trainium 芯片提供所谓的“零运营商访问”（Zero Operator Access））是 Anthropic 同意合作的原因之一。AWS 甚至声称它是唯一满足 Anthropic 安全要求的提供商。

“客户无法窥视我们来自 Anthropic 合作伙伴的[闭源权重]模型，”Pellegrino 说，“同时 Anthropic 也无法看到客户使用的数据，并且无法基于这些数据进行训练、重新训练或继续训练。”

在物理安全方面，Pellegrino 指出，AI Factory 位于数据中心内部的一个上锁围栏内，只有获得批准的 AWS 员工才能进入。

“我都进不去那个笼子，”Pellegrino 说。

### 定制交易，不仅仅是 Claude

客户如何为 Claude 付费是另一个问题。

Pellegrino 表示，并没有“千篇一律的答案”。由于 AI Factory 客户做出了巨大的投入，每份合同都是单独谈判的——这其中也包括他们如何消费 Claude。

不过，客户并不局限于 Claude。他们还可以运行开源权重模型（包括亚马逊的新 [Ergo 模型](https://thenewstack.io/aws-ergo-model/)），以及他们在 EKS、EC2 裸金属或 SageMaker 上的自身工作负载。

Pellegrino 指出，到目前为止，大多数对话都集中在基于 Nvidia 的 AI Factories 上，但 AWS 自研的 Trainium 芯片也是一个选项，他表示 AWS 已经有了一长串感兴趣的客户，其中包括欧洲的几家公司。

Pellegrino 能说出的最大部署是沙特 AI 公司 Humain 的部署，他表示该部署将于 2028 年上线，规模达 58 兆瓦。

### 谷歌抢先一步

不过，Anthropic 并不是第一家[走向本地部署](https://thenewstack.io/frontier-ai-models-now-becoming-available-for-takeout/)的前沿模型制造商。谷歌在 2025 年 8 月推出了适用于[谷歌分布式云](https://cloud.google.com/blog/topics/hybrid-cloud/gemini-is-now-available-anywhere)（GDC）气隙隔离版本的 Gemini，[Gemini 3.5 Flash](https://itbrief.com.au/story/google-adds-ai-partner-tools-to-air-gapped-cloud) 也于 10 月在那里全面上市。

谷歌的气隙隔离选项运行在谷歌提供的硬件上，并与谷歌云和公共互联网完全断开连接。谷歌表示，其无法远程关闭这些系统，并且气隙隔离版 GDC 已获得美国政府机密和绝密任务的授权。整个 GDC 的扩展性也更加灵活，从单个服务器到数百个机架不等。

然而，AI Factories 通过 AWS 自己的[网络](https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/faqs/)连接到客户选择的 AWS 区域，并且以数千个 GPU 作为起步门槛，它们属于完全不同的量级——以及成本级别。