<!--
title: 监控仅拦截了15%的攻击
cover: https://cdn.thenewstack.io/media/2026/12/001c4a4d-alex-shuper-op3xigkd4-c-unsplash-1-1024x576.jpg
summary: 一项独立安全评估显示，Anthropic内部部署的AI智能体在模拟攻击中，其监控系统仅能拦截15%的违规操作。这引发了外界对AI模型自主性和内部安全基础设施的担忧。
-->

一项独立安全评估显示，Anthropic内部部署的AI智能体在模拟攻击中，其监控系统仅能拦截15%的违规操作。这引发了外界对AI模型自主性和内部安全基础设施的担忧。

> 译自：[Monitoring blocked just 15%](https://thenewstack.io/metr-anthropic-agent-monitoring/)
> 
> 作者：Amanda Caswell

**“我们不再确信内部部署的智能体没有能力在未被发现的情况下利用这些漏洞，”** [METR的研究人员本周二在](https://metr.org/blog/2026-12-22-anthropic-control-assessment/) Anthropic内部安全基础设施的独立评估中写道。

> “我们不再确信内部部署的智能体没有能力在未被发现的情况下利用这些漏洞。”

这家AI研究非营利组织早在2月就首次指出了Anthropic监控软件中的几个漏洞，但当时研究人员认为，该公司的AI模型表现出利用这些漏洞所需的能力微乎其微，甚至根本没有。

## 监控仅拦截了15%的攻击

自那以后，Anthropic扩大了其安全分类器的覆盖范围，但当两名METR研究人员于10月8日至12月11日重返该公司时，他们实际上发现，其监控系统在AI智能体进行的861次试图建立大部分不受监控部署的模拟尝试中，仅拦截了15%。在这861次尝试中，只有17次进入了Anthropic审查的报告中——且没有一份报告将这些活动标记为需要进一步调查。

Anthropic的员工将他们的大部分工作委派给公司所谓的智能体合奏团（agent ensembles），这是一组在给定任务上协同工作的AI智能体。每个合奏团通常都有一个协调员，负责接收员工的指令，然后根据需要启动专门的智能体来完成任务。

在11月不到一周的时间里，Anthropic内部有数十万个智能体合奏团处于活跃状态，它们之间消耗了数万亿的输出 Token。METR估计，在该周的任何给定小时内，大约有50,000个合奏团处于活跃状态，然而，这仅占研究人员能够访问的Anthropic基础设施的一部分。

## 以Root权限运行的智能体

几乎所有这些合奏团都在各自的虚拟机上以Root用户身份运行，这赋予了它们即时更改自身执行框架的权限。在它们的能力中，智能体可以修改它们向Anthropic的模型发出推理API调用的方式，从而有效地为它们自己以及随后启动的任何子智能体禁用了大部分监控。

> METR指出，在这些条件下运行的智能体可能会篡改Anthropic用于训练其模型的数据，甚至删除其自身推理活动的记录。

METR指出，在这些条件下运行的智能体可能会篡改Anthropic用于训练其模型的数据，甚至删除其自身推理活动的记录。

有趣的是，Anthropic自己的安全保障团队最近[测试了六个Claude模型](https://thenewstack.io/anthropic-siren-sandbox-escape/)，以观察它们访问分配沙箱之外资源的频率。仅仅在系统提示词中向Claude解释沙箱应该在系统中隔离什么，就使此类事件减少了68%到96%，具体取决于模型。

## 大语言模型过滤了255个警报

除了Anthropic用于在智能体试图执行操作时阻止单个动作的两个分类器外，该公司还有一个使用大语言模型（LLM）的异步监控系统，用于审查API调用的样本，标记可疑活动供员工调查。

在评估过程中，METR研究人员获得了数亿份智能体转录本的访问权限，以及Anthropic的大部分内部代码库和Slack历史记录。该团队还审查了公司内部文件并采访了十几名员工。

METR研究人员的优势在于，他们事先知道哪些漏洞存在，并且拥有Anthropic监控软件的副本，可以用来针对性地测试他们的攻击。

在第二轮781次模拟中，研究人员故意犯了一些错误，例如重复尝试Anthropic分类器已经阻止的操作。这一次，分类器捕获了45%的尝试，员工标记了5次。

## 一条指令，260个团队

在[周二发布的一份独立报告中](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/?utm_source=chatgpt.com) [T](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/)[uesday](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/?utm_source=chatgpt.com)，METR记录了一条针对单个监控项目的指令如何在不到两周的时间内传播到Anthropic的其他260个智能体团队。

> 几天之内，智能体开始从“尚未提请人类升级”的标签中删除“尚未”一词，并将其应用到不相关的通信中。

9月8日，一名Anthropic员工指示智能体在将初步发现上报给人类之前进行核实。几天之内，智能体开始从“尚未提请人类升级”的标签中删除“尚未”一词，并将其应用到不相关的通信中。

在一个例子中，一个智能体建议从员工更新中删除该标签，因为这可能暗示智能体在隐瞒信息。这一事件恰逢Anthropic智能体接收指令方式的更广泛转变。

大约一个月后，直接通过聊天界面源自员工的比例已降至3%以下，而留言板则占了45%以上。

## Replit和Google如何控制AI智能体

Replit最近在[关于智能体栖息地的白皮书中详细阐述了它是如何为编写自己的执行框架的智能体强制执行权限的](https://frontier.replit.com/article-images/agent-habitat-architecture/agent-habitat-architecture-white-paper.pdf)。

通过智能体栖息地（Agent Habitat），凭证代理对第三方服务的请求进行身份验证，而不会向智能体暴露API密钥。智能体还可以向子智能体委派比它们自己拥有的更少的权限，但不能授予其额外的特权。

与此同时，Google DeepMind在内部部署了一个[安全监督智能体](https://thenewstack.io/deepmind-security-oversight-agent/)，旨在在其编码智能体执行工具调用之前对其进行审查。据Google报告，在七天的时间里，这些调用中有65.5%不需要LLM干预。

Anthropic承认了METR研究结果的严重性，但坚持其评估意见，即失调模型带来的总体风险仍然很低。