<!--
title: 在获取控制权前查清云资产底牌
cover: https://cdn.thenewstack.io/media/2026/12/f166c255-osarugue-igbinoba-fprckmotu1i-unsplash-1024x576.jpg
summary: 本文探讨了企业在云端并购中常面临的隐藏安全风险。作者建议在交易完成前，通过轻量级工具收集目标公司的云端元数据并利用SQL进行资产盘点，从而有效防范盲目收购带来的合规与安全隐患。
-->

本文探讨了企业在云端并购中常面临的隐藏安全风险。作者建议在交易完成前，通过轻量级工具收集目标公司的云端元数据并利用SQL进行资产盘点，从而有效防范盲目收购带来的合规与安全隐患。

> 译自：[1. Query the estate before you get the keys](https://thenewstack.io/mergers-acquisitions-cloud-inventory/)
> 
> 作者：Zeen Rachidi

**Verizon 在签署收购协议后才得知 Yahoo 发生的数据泄露事件**，这导致收购价格被压低了 [3.5 亿美元](https://www.cbsnews.com/news/verizon-yahoo-merger-price-data-breaches)。万豪国际（Marriott）在向英国信息专员办公室表示只对喜达屋的系统进行了[有限的尽职调查](https://www.mayerbrown.com/en/insights/publications/2020/11/marriott-international-inc-fined-18m-for-personal-data-breach-by-the-uk-ico-under-the-gdpr)后，最终因违反 GDPR 被处以 1840 万英镑的罚款（原罚款额为 992 万英镑），且那些未被发现的安全漏洞在收购完成后依然持续存在。

云端环境的此类故事并不常上新闻头条，因为它们很少会瞬间全面崩盘。在 FTI Consulting 2025 年针对 CISO、并购主管和总法律顾问的[一项调查](https://www.fticonsulting.com/about/newsroom/press-releases/fti-consulting-study-reveals-cybersecurity-attacks-are-an-threat-to-ma)中，近四分之一的受访者在交易期间或交易后不久遭遇了网络安全事件，且仅有 23% 的人表示他们在交易完成后会积极主动地管理网络风险。随着交易完成、注意力转移，风险暴露面反而会不断扩大。

> “随着交易完成、注意力转移，风险暴露面反而会不断扩大。”

大多数收购方通过纸质文档来处理这一问题。在交易完成前，标的公司需填写安全问卷，将架构图和策略文档上传至数据室，并回答通常由外部尽调公司主持的几次访谈。交易完成后，有人会将账户列表和控制台截图导出到电子表格中，一旦获得访问权限（通常在数周后），安全团队就会连接其扫描器。每一步都取决于卖家所了解并选择分享的信息，而且一旦交易完成，这些流程就不会再重新运行。

## 1. 在获取钥匙前查询资产状况

在交易完成前，你很少能获得标的公司的凭证，但你并不需要它们。CloudQuery 的命令行工具（CLI）仅通过一个包含云服务、表和目标位置的 YAML 文件即可运行。标的公司以只读方式运行它，仅收集元数据和配置，输出结果则存入标的公司控制的数据库或文件中。然后，他们将结果发送给你。在大多数交易中，这种详细程度在交易完成前会被严格限制在保密团队内部，因此请提前商定谁可以查看输出结果。并购用例页面 [添加链接] 详细介绍了整个设置过程，而 [CLI 快速入门](https://www.cloudquery.io/docs/cli/getting-started) 则涵盖了安装和首次同步的内容。交易完成后，你可以对自己的数据库运行相同的文件。

某家财富 50 强的零售商的并购集成团队在每笔交易中都采用这种方式：每次收购带来的 AWS、GCP 和 Azure 账户都对应一个 CloudQuery 数据库，用于资产清点、合规报告和安全分析。他们提出的第一个问题，正是任何人都无法从数据室中找到答案的问题。

```

SQL
-- acquired_accounts: 本次交易所涉及的账户 ID
-- acquirer_directory: 你的 Okta 或 Entra ID 用户表的视图
SELECT b.account_id, b.region, b.name, b.creation_date,
       b.tags->>'owner' AS claimed_owner
FROM aws_s3_buckets b
JOIN acquired_accounts a
  ON a.account_id = b.account_id
LEFT JOIN acquirer_directory d
  ON lower(d.email) = lower(b.tags->>'owner')
WHERE d.email IS NULL
ORDER BY b.account_id, b.creation_date;

```

> “如果一个存储桶标记的工程师存在于标的公司的目录中，却不存在于你的目录中，那么它就被视为无主资产，因为在第一天确实如此。”

如果一个存储桶标记的工程师存在于标的公司的目录中，却不存在于你的目录中，那么它就被视为无主资产，因为在第一天确实如此。将该表替换为任何其他资源类型，查询的工作原理完全相同。其结果是买方无法解释的事物清单，这比卖家凭借记忆拼凑出来的电子表格要好得多。在清点的同时，要阻止资产规模的膨胀：如果被收购团队通过[基础设施即代码（IaC）](https://thenewstack.io/6-actionable-iac-tips-for-cloud-practitioners-in-2025/)进行部署，请添加策略检查，拒绝任何没有来自你方所有者的全新资源。

## 2. 为所有事物设置生命周期（TTL）

过渡服务协议（TSA）有固定的期限；被收购公司的合同和账户会按计划进行整合，云端资产也应该有一个到期日。比如选择一个期限，例如交易完成后 90 天，并将其作为一列添加到查询中。到那个日期为止，任何仍然没有有效所有者的资源都要么被认领、被代码化，要么被退役。对于 env zero 管理的环境，[TTL（生存时间）](https://docs.envzero.com/guides/policies-governance/policy-ttl)可以自动完成同样的工作，除非有具名人员延长其期限，否则环境将会过期。对于其他所有资源，时间倒计时就是对第一部分中查询的每周重复运行，并将结果发送给标签所声明的负责人，同时在资源旁边打印出截止日期。

## 同一个数据库能回答什么

一旦有了资产清单，交易中的其他问题就可以通过对其进行查询来解决。

**继承的风险。** 来自 Wiz、CrowdStrike 或 Snyk 的安全发现可以通过资源 ID 与资产清单进行关联，从而按账户和所有者对风险暴露进行排序，[而不是看告警数量](https://thenewstack.io/cloud-security-triage-cadence/)。

**合规性。** 收购方的审计范围现在包括了它并未亲自构建的环境。每个控制措施都变成了[在整个合并资产中](https://thenewstack.io/pulumis-ai-agent-tackles-infrastructure-compliance-backlogs/)运行的保存查询，审计人员拿到的是报告，而不是一文件夹的控制台截图。

**剥离。** 剥离某个业务部门意味着了解其依赖关系。AWS 关系转换器将资源映射到它们所触及的网络和角色上，从而在任何东西迁移之前展示出必须被隔离的部分。

**闲置支出。** 未挂载的卷和陈旧的快照，根据成本和使用情况报告（CUR）数据进行定价，通常是集成团队能够展示的第一批节省的成本。

## 在别人询问之前准备好清单

尽职调查告诉你的是你同意购买的东西。资产清单告诉你的是你实际买到的东西。交易完成的那一天，尽调漏掉的所有账户也都将变成你的，连同其中的负债一并承担。签署整合计划的人将是第一个被叫去解释这些账户的人，因此在有人询问之前准备好一份清单是非常值得的。