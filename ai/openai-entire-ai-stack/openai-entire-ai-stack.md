<!--
title: 大规模搜寻内核漏洞
cover: https://cdn.thenewstack.io/media/2026/03/f7a6563d-screenshot-2026-03-04-at-14.29.48-1024x585.png
summary: OpenAI花费120万美元API成本通过智能体成功生成了948个Linux内核漏洞的可用利用程序。Sam Altman表示，这展示了增加算力投入解决复杂工程问题的巨大潜力，并强调算力将是AI发展的最终限制因素。
-->

OpenAI花费120万美元API成本通过智能体成功生成了948个Linux内核漏洞的可用利用程序。Sam Altman表示，这展示了增加算力投入解决复杂工程问题的巨大潜力，并强调算力将是AI发展的最终限制因素。

> 译自：[Hunting kernel bugs at scale](https://thenewstack.io/openai-entire-ai-stack/)
> 
> 作者：Amanda Caswell

**OpenAI花费了大约120万美元的API成本**，为948个Linux内核漏洞生成了可用的利用程序。周三，在《纽约时报》的DealBook峰会上，首席执行官Sam Altman将这些成果作为开发者可以通过在计算上投入更多资金来解决困难工程问题的一个范例。

Altman与OpenAI总裁[Greg Brockman](https://www.linkedin.com/in/thegdb/)一同亮相并表示：“将其应用于优化代码，应用于解决其他难题。所有这一切都在路上。”

这项Linux研究是OpenAI对计算密集型AI更广泛投资的一部分，其中包括定制芯片、基础设施以及Altman希望开发者使用的智能体平台。他认为，这些系统所能成就的事情的最大限制因素将是用于运行它们的可用算力。

## 大规模搜寻内核漏洞

在11月4日发布的一份名为“少一千条通往root的路径”的技术报告中，OpenAI表示其自动化流水线[复现了1,724个漏洞](https://openai.com/index/a-thousand-fewer-paths-to-root/)，然后为其中一半以上的漏洞生成了可用的利用程序。

智能体不仅搜索漏洞，还复现漏洞、测试漏洞是否可被利用并编写补丁。人类安全研究人员在将调查结果发送给Linux内核维护人员之前对其进行了审查，尽管OpenAI报告的数据并不意味着所有948个漏洞都经过了独立验证或修复。

该公司表示，大约120万美元的API支出代表了一个上限，因为该团队并未针对成本效益优化其测试框架。

这些结果证明了当赋予大量的推理预算时，智能体可以执行多少工程工作。OpenAI还在开发[每天消耗数千美元算力的长效智能体](https://thenewstack.io/openai-agents-api-compute/)。

## OpenAI想要拥有AI技术栈

Altman表示：“我认为我们被定位为垂直整合的，以在人们需要使用它的所有方式中交付最好的东西，我们非常高兴人们能够在我们之上建立非常成功的业务。”

OpenAI花费了数月时间投资于定制芯片、计算基础设施、前沿模型以及旨在为消费者和企业服务的智能体平台。该公司还通过[自己的芯片进一步深入技术栈底层](https://thenewstack.io/openai-jalapeno-custom-chip/)。

> “我们是唯一拥有整个智能体系的公司。”

Altman对OpenAI在行业中的地位做出了更广泛的断言。“我们是唯一拥有整个智能体系的公司，”他说。

## 用于推理的定制芯片

OpenAI定制的Jalapeño推理芯片已经在开发中，[早期报告的基准测试](https://thenewstack.io/openai-jalapeno-inference-chip/)显示了每瓦吞吐量和Token延迟的提升。在DealBook峰会上，Altman对其潜力做出了更大的断言。

> “我们有自己的芯片即将推出，我认为这将是行业中最好的推理芯片。”

Altman说：“我们有自己的芯片即将推出，我认为这将是行业中最好的推理芯片。”

该公司还希望将更多软件产品整合在一起。

Altman表示：“我和我们在产品方面的重点是拥有一个让每个人都在使用的、具备智能体能力的平台。”

Altman没有宣布对OpenAI的开发者API进行更改或对第三方应用程序进行限制，并且没有提供有关拟议平台将如何运作的技术细节。

## 算力才是真正的限制因素

Altman认为，AI模型将成为运营业务不可或缺的一部分，但公司能用它们做多少事情将取决于他们能够获取的算力。最近的[编码智能体测试框架成本比较](https://thenewstack.io/coding-agent-harness-costs/)表明，执行成本会根据模型周围的软件而有很大差异。

> “我认为最大的限制因素真的就是算力。”

他说：“我认为这项技术将再次极大地加速经济的发展。我认为最大的限制因素真的就是算力。”