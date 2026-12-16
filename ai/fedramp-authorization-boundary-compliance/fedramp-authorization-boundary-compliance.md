<!--
title: 在合规边界内运行资产盘点
cover: https://cdn.thenewstack.io/media/2026/12/96479f08-getty-images-ftowcxy_fxe-unsplash-1024x576.jpg
summary: 本文探讨了在FedRAMP最新漏洞检测与响应（VDR）和漏洞评估与报告（VER）强制规定下，云服务商如何在授权边界内进行资产盘点、通过策略阻止配置漂移以及应对合规审计的要求。
-->

本文探讨了在FedRAMP最新漏洞检测与响应（VDR）和漏洞评估与报告（VER）强制规定下，云服务商如何在授权边界内进行资产盘点、通过策略阻止配置漂移以及应对合规审计的要求。

> 译自：[1. Run the inventory inside the boundary](https://thenewstack.io/fedramp-authorization-boundary-compliance/)
> 
> 作者：Zeen Rachidi

从 12 月 7 日起，FedRAMP 的[漏洞检测](https://thenewstack.io/machine-speed-vulnerability-discovery/)与响应（VDR）以及漏洞评估与报告（VER）规则对所有获得 FedRAMP 认证的云服务产品变得[强制执行](https://fedramp.gov/notices/0017)。

处于纠正行动计划（corrective action plan）中的提供商享有宽限期，直至 2027 年 3 月 7 日。据 [BleepingComputer](https://www.bleepingcomputer.com/news/security/fedramp-vdr-and-ver-daily-scans-are-only-the-beginning/) 总结，整改倒计时从最宽松情况下的 192 天到最高级别最坏情况下的 12 小时不等。持有 Rev5 证书的人员至少每月验证一次基于机器的资源。20x 规则紧随其后于 2027 年 1 月 1 日生效，且 FedRAMP 将于 2027 年 6 月 11 日停止接受新的 Rev5 申请。

每一个倒计时都始于一个发现（finding），而每一个发现都需要一个资产。[检测规则](https://fedramp.gov/2026/providers/rev5/rules/vulnerability-detection-and-response/)涵盖了整个云服务产品，资源抽样的频率从 A 类的每 14 天一次到 D 类的每日一次不等。然而，这些规则并没有说明如何找出你拥有什么；它们假设你已经心知肚明。

> “主机名和账户 ID 也是数据，授权边界不会为元数据提供例外。”

大多数工具在第一项要求上就失败了。一位负责 FedRAMP Moderate 的联邦平台团队成员告诉我们，云清单工具的标准 SaaS 版本根本不在考虑范围内，因为任何东西都不能离开授权边界。主机名和账户 ID 也是数据，授权边界不会为元数据提供例外。

授权边界是一个列表，而这个列表必须与云环境相匹配。

## 1. 在边界内运行资产盘点

CloudQuery 的 CLI 在你的环境中运行，并写入你所运行的数据库（无论是 Postgres、RDS、Aurora 还是 S3）。通过离线许可证，同步和迁移无需连接到 CloudQuery API 即可运行，并且集成会被安装到你自己的镜像中。

AWS 源会同步每个分区（包括 GovCloud），因此相同的配置可覆盖所有区域。请将你的 GovCloud 和商业区域保持分离。自 2022 年以来，一家全球数据库公司一直在 [AWS、Azure 和 GCP 上](https://thenewstack.io/governance-as-code-your-infrastructures-missing-guardrail/)自托管运行 CLI。当它在 GovCloud 中建立其 [FedRAMP 工作负载时](https://thenewstack.io/okta-ai-agents-fedramp/)，它为其分配了一个独立的 env zero 组织，这既是因为审计员喜欢清晰的界限，也是因为 GovCloud 智能体绝不能因为一次误点击而变成商业项目的默认选项。每个分区单独部署也能对资产盘点起到同样的效果：相同的架构、相同的查询、没有共享的控制平面。

然后，提出你的系统安全计划（system security plan）必须回答的问题。

```

SQL
-- ssp_inventory: one row per documented component, keyed by resource_id
SELECT i.account_id, i.region, i.instance_id,
       i.tags->>'owner' AS owner,
       i._cq_sync_time AS observed_at
FROM aws_ec2_instances i
LEFT JOIN ssp_inventory s
  ON s.resource_id = i.instance_id
WHERE s.resource_id IS NULL
   OR coalesce(i.tags->>'owner', '') = ''
ORDER BY i.account_id, i.region;

```

> “observed_at（观察时间）列与行本身一样重要，因为没有说明观察时间的证据只是一则轶事。”

每一行要么是包中未提及的组件，要么是无人认领的组件。这两者都是你希望在评估人员发现之前就找出来的发现。`observed_at` 列与行本身一样重要，因为没有说明观察时间的证据只是一则轶事。

## 2. 让计划明确其本质

该查询会在事后发现配置漂移。而 env zero 的[审批策略](https://docs.envzero.com/guides/policies-governance/approval-policies)通过拒绝任何未携带负责人及其所属组件标识符的新资源，从一开始就阻止了漂移。

```

package env0

import future.keywords.contains
import future.keywords.if
import future.keywords.in

tag_attrs := ["tags_all", "tags", "labels"]
required := ["owner", "component_id"]

taggable(rc) if {
	some attr in tag_attrs
	object.get(rc.change.after, attr, "__absent__") != "__absent__"
}

has_tag(rc, key) if {
	some attr in tag_attrs
	v := rc.change.after[attr][key]
	is_string(v)
	v != ""
}

deny contains msg if {
	some rc in object.get(input.plan, "resource_changes", [])
	"create" in rc.change.actions
	taggable(rc)
	some key in required
	not has_tag(rc, key)
	msg := sprintf("%s: missing %s tag", [rc.address, key])
}

allow if count(deny) == 0

```

`component_id` 值是上述 `ssp_inventory` 表的键，因此通过关卡的资源在到达时就已经与描述它的文档相匹配了。其中的问题在于，该策略仅管辖通过 env zero 进行的部署，因此在边界内手动创建的任何内容都是查询需要捕获的对象，这也是需要定期运行它的原因。

## 3. 启动倒计时

整改期限从有人评估发现（finding）的那一刻开始。将扫描器的发现与资源 ID 上的资产盘点进行左连接，owner（所有者）列就会告诉你谁将获得工单以及他们正在与哪个倒计时赛跑。你的扫描器从未产生发现才是更大的挑战；当你不知道自己不知道什么时，情况会更艰难，而上面的左连接显示了扫描器未曾看到的资源。

抽样频率因类别而异，因此请选择与你的类别相匹配的时间间隔。

```

SQL
SELECT account_id, max(_cq_sync_time) AS last_seen
FROM aws_ec2_instances
GROUP BY account_id
HAVING max(_cq_sync_time) < now() - interval '3 days';

```

> “停止同步的账户不会显示为错误；它会直接从资产盘点中消失，从而使资产盘点看起来很完整。”

停止同步的账户不会显示为错误；它会直接从资产盘点中消失，从而使资产盘点看起来很完整。从未同步的账户也不会显示，因此请将结果与你的边界声称包含的账户列表进行比对。

## 评估人员还会索取什么

**合规包的证据。** 资产盘点在每次同步时为组件资产盘点证据 (CM-8) 提供支持，相同的数据也为 20x 要求你持续验证的指标提供输入。这是一个对 NIST 800-53 的说明性映射，因此请与你的评估人员进行确认。

**被遗忘的资源。** 寻找未使用的 S3 存储桶、未挂载的卷以及从不运行的 Lambda 函数。每一个都是没人记得为其付费的攻击面，并且一旦策略到位，每一个都会带着年龄和名称出现在资产盘点中。

**访问权限审查。** IAM 用户、角色、密钥和权限也都是表格，因此 AC-2 审查就是一个带日期的查询。

## 测试边界

从 12 月 7 日起，提供商需要对他们知道存在的资产、在评估发现时就开始计算的时长内，持续展示他们的工作成果。边界不能仅仅画在图表上；它们必须与云中实际运行的内容相协调。当发现的倒计时开始时，它不会等你弄清楚这个发现依附于什么，每一个滴答声都可能产生后果。