<!--
title: 无人签字的费用报表
cover: https://cdn.thenewstack.io/media/2026/11/9ef5b54f-ubaid-e-alyafizi-v1ocmzmcqza-unsplash-1024x576.jpg
summary: 本文探讨了AWS上AI智能体（Agent）带来的成本失控问题，分析了由于Token数量难以预测导致预算失效的现状，并提出了利用IAM主体追踪、AWS成本分配标签以及Terraform/OPA策略强制要求所有AI角色绑定所有者（Owner）的解决方案，以实现对AI支出的有效管控。
-->

本文探讨了AWS上AI智能体（Agent）带来的成本失控问题，分析了由于Token数量难以预测导致预算失效的现状，并提出了利用IAM主体追踪、AWS成本分配标签以及Terraform/OPA策略强制要求所有AI角色绑定所有者（Owner）的解决方案，以实现对AI支出的有效管控。

> 译自：[1 – The expense report nobody signed](https://thenewstack.io/attribute-aws-ai-spend/)
> 
> 作者：Zeen Rachidi

**自4月以来，AWS已经能够** [将 Bedrock 推理费用记入 IAM 用户或角色](https://aws.amazon.com/about-aws/whats-new/2026/04/bedrock-iam-cost-allocation)，因此成本管理器（Cost Explorer）可以告诉你一个名为 `research-agent-2` 的角色产生了本月最大的一笔 AI 费用；但它无法告诉你 `research-agent-2` 究竟是谁。除非有人给该角色打上了标签（Tag），否则你最多只能得到一个 ARN（亚马逊资源名称）和一个无奈的耸肩。实际上，你相当于给一个没有主管的员工发了一张公司信用卡。

现在，AWS FinOps 智能体（FinOps Agent）的公开预览版可以[将成本变化追踪到负责任的用户或角色](https://www.techtarget.com/searchcloudcomputing/news/366644897/aws-launches-finops-agent-expands-bedrock-cost-tracking)，并通过 Jira 将调查结果传递给相关团队；如果某个角色没有打标签，追踪结果将无处落脚。

这可不是什么小麻烦。FinOps 基金会 2026 年的 FinOps 现状报告发现，[在其 1,192 名受访者中，98% 的人现在需要管理 AI 支出，而两年前这一比例仅为 31%](https://www.linuxfoundation.org/press/state-of-finops-survey-ai-value-and-skills-top-priorities-as-finops-matures-across-technology-value-98-manage-ai-90-saas-64-licensing-48-data-center-1)。预测也救不了你。一项[针对 SWE-bench Verified 上前沿模型的étude（研究）](https://www.microsoft.com/en-us/research/?p=1170556)发现，同一任务的重复运行在 Token 消耗上可能会有多达 30 倍的差异，其中最贵的运行通常约为最便宜的两倍。被要求预先估算其使用量的模型总是低估用量。如果任务和模型都无法说明一次运行的成本是多少，预算就只能流于愿景。事后归因成了仅存的控制手段。

> “如果任务和模型都无法说明一次运行的成本是多少，预算就只能流于愿景。事后归因成了仅存的控制手段。”

账单、风险和所有者必须在角色（Role）这一点上汇合。本系列的早期文章涵盖了[在发现时附加所有者](https://thenewstack.io/attach-owner-cloud-resources/)、[在离职前重新分配所有者](https://thenewstack.io/reassign-cloud-resource-ownership/)，以及[当所有者是智能体时会发生什么](https://thenewstack.io/ai-agent-cloud-ownership/)。本文将同样的策略应用于产生花销的身份：一个查询、一个策略和一个时钟。

## 1 – 无人签字的费用报表

只有当你主动要求时，Bedrock 的花销才会携带调用者的身份。在数据导出（Data Exports）中，创建一个 CUR 2.0 导出并选择“包含调用者身份（IAM 主体）分配数据”。现有的导出不会被追溯添加该列，因此这是一个新的导出。随后，主体标签将以 `iamPrincipal/` 前缀出现在标签映射中，这让问题变得很简单：哪些调用者产生了花销却没有所有者？

```sql
SELECT
  line_item_iam_principal AS principal,
  element_at(tags, 'iamPrincipal/owner') AS owner,
  SUM(line_item_unblended_cost) AS cost
FROM cur_table
WHERE line_item_product_code IN ('AmazonBedrock', 'AmazonBedrockService')
  AND billing_period = DATE_FORMAT(CURRENT_DATE, '%Y-%m')
  AND line_item_iam_principal IS NOT NULL
  AND (element_at(tags, 'iamPrincipal/owner') IS NULL
       OR NOT regexp_like(element_at(tags, 'iamPrincipal/owner'),
                          '^[^@\s]+@[^@\s]+\.[^@\s]+$'))
GROUP BY 1, 2
ORDER BY cost DESC
```

该查询改编自 [AWS 成本归因系列文章](https://aws.amazon.com/blogs/machine-learning/part-2-amazon-bedrock-cost-attribution-with-amazon-athena-and-cudos/)中的 Athena 示例。它会返回本月产生 Bedrock 花销且 `owner` 标签缺失或不是电子邮件地址的每个角色或用户，因此团队名称或智能体的名称无法通过与空白相同的验证测试。`element_at` 会对缺失的键返回空值（null），而不会报错。完全没有调用者身份的行将被排除；那些是未归因到任何人的 Bedrock 费用，它们值得拥有自己的统计计数。

旁边有两个限制需要注意。AWS 的归因涵盖了 Bedrock 模型推理，因此计算、存储和工具成本仍按以往方式计费。和往常一样，结果是一系列问题，而不是定罪：每一行都是某人曾经请求过的一个角色，而那个某人必须是已知的。

### 给主管一个预算

费用报表告诉你花掉了什么。预算则在花钱之前提醒某人。一旦所有者作为成本分配标签生效，AWS Budgets 就可以对其进行过滤，从而让每个所有者在其负责的角色超出阈值时收到警报。这不涉及额外的工具，对于具有[不可预测 Token 数量](https://thenewstack.io/22842541cognition-devin-hierarchical-budgets/)的角色来说，这是最接近支出上限的机制。

## 2 – 没有主管，绝不录用

该查询查找的是已经存在的角色。附加在智能体部署项目上的 env zero [审批策略](https://docs.envzero.com/guides/policies-governance/approval-policies)可以阻止新的匿名角色进入。这些规则是针对[标准 Terraform 计划](https://thenewstack.io/shift-left-hangover-steve-corndell/) JSON 的纯 OPA/Rego 规则，因此它们可以在任何你检查计划的地方运行。它们提出了两个要求：

1. 计划中的每个 IAM 角色或用户都必须带有包含个人电子邮箱地址的 `owner` 标签。
2. 任何策略都不得授予对所有资源的 Bedrock 或 AgentCore 操作权限，这样命名自己资源的RoleId就无法触及隔壁的智能体。

```rego
package env0

import future.keywords.contains
import future.keywords.every
import future.keywords.if
import future.keywords.in

email_pattern := `^[^@\s]+@[^@\s]+\.[^@\s]+$`

# env zero wrapper: reads env zero's plan input, including Terragrunt run-all.
# For conftest, delete from here to the core rules and use: resource_changes := input.resource_changes

tf_plan(p) if {
	is_object(p)
	p.format_version
}

standard_plan if {
	not input.plan.is_run_all
	tf_plan(input.plan)
}

run_all_plan if {
	input.plan.is_run_all == true
	is_object(input.plan.modules)
	count(input.plan.modules) > 0
	every _, m in input.plan.modules {
		tf_plan(m)
	}
}

resource_changes := object.get(input.plan, "resource_changes", []) if standard_plan

resource_changes := [rc |
	some _, m in input.plan.modules
	some rc in object.get(m, "resource_changes", [])
] if run_all_plan

deny contains msg if {
	not standard_plan
	not run_all_plan
	msg := "Unsupported plan format for the role policy"
}

# Core rules: work with any Terraform plan JSON that defines resource_changes.

# Identities whose Bedrock calls AWS can attribute, and policies that grant those calls.
principal_types := {"aws_iam_role", "aws_iam_user"}

policy_types := {"aws_iam_policy", "aws_iam_role_policy", "aws_iam_user_policy"}

spend_prefixes := ["bedrock:", "bedrock-agentcore:"]

writes(rc) if "create" in rc.change.actions

writes(rc) if "update" in rc.change.actions

as_list(x) := x if is_array(x)

as_list(x) := [x] if not is_array(x)

owner_of(rc) := rc.change.after.tags_all.owner if is_object(rc.change.after.tags_all)

owner_of(rc) := rc.change.after.tags.owner if {
	not is_object(rc.change.after.tags_all)
	is_object(rc.change.after.tags)
}

# Allow statements that reach a Bedrock action on every resource.
wildcard_grant(doc) if {
	some st in as_list(doc.Statement)
	st.Effect == "Allow"
	some a in as_list(object.get(st, "Action", []))
	some p in spend_prefixes
	startswith(lower(a), p)
	"*" in as_list(object.get(st, "Resource", []))
}

wildcard_grant(doc) if {
	some st in as_list(doc.Statement)
	st.Effect == "Allow"
	"*" in as_list(object.get(st, "Action", []))
	"*" in as_list(object.get(st, "Resource", []))
}

deny contains msg if {
	some rc in resource_changes
	principal_types[rc.type]
	writes(rc)
	not owner_of(rc)
	msg := sprintf("%s: IAM identity needs an owner tag so its spend has a name", [rc.address])
}

deny contains msg if {
	some rc in resource_changes
	principal_types[rc.type]
	writes(rc)
	o := owner_of(rc)
	not regex.match(email_pattern, sprintf("%v", [o]))
	msg := sprintf("%s: owner must be a person's email, got %v", [rc.address, o])
}

deny contains msg if {
	some rc in resource_changes
	policy_types[rc.type]
	writes(rc)
	rc.change.after_unknown.policy == true
	msg := sprintf("%s: policy document not known until apply, cannot be checked", [rc.address])
}

deny contains msg if {
	some rc in resource_changes
	policy_types[rc.type]
	writes(rc)
	is_string(rc.change.after.policy)
	not json.is_valid(rc.change.after.policy)
	msg := sprintf("%s: policy document is not valid JSON", [rc.address])
}

deny contains msg if {
	some rc in resource_changes
	policy_types[rc.type]
	writes(rc)
	doc := json.unmarshal(rc.change.after.policy)
	wildcard_grant(doc)
	msg := sprintf("%s: grants Bedrock actions on every resource, scope it to this agent", [rc.address])
}

allow if count(deny) == 0
```

要在 conftest 或其他 CI 步骤中运行相同的规则，请删除标记为 env zero 包装器的代码块，将 package 重命名为 main，并添加 `resource_changes := input.resource_changes`。然后将 `terraform show -json` 的输出输入给它。两者的区别在于执行力度：CI 检查只有在流水线运行它时才会运行，而审批策略直接驻留在项目本身上，因此部署无法跳过它。

所有者首先从 `tags_all` 读取（AWS 提供商在此处合并 `default_tags`），然后从 `tags` 读取。策略文档是从计划中解析出来的，因此在应用（apply）之前未知的策略将被拒绝，因为没有人能够检查尚不存在的值，不是有效 JSON 的策略也会被拒绝。允许（Allow）语句在 `bedrock:` 和 `bedrock-agentcore:` 前缀（不区分大小写）以及所有资源上的所有操作授权进行匹配。拒绝（Deny）语句将被忽略。计划处理方式与以前相同：标准计划和 Terragrunt run-all 可以通过；任何无法识别的内容都会被拒绝。标签情况使用编写为匹配提供商文档的计划 JSON，因此部署一个带有 `ENV0_PRINT_POLICY_INPUT=true` 的带标签角色，并检查你的提供商将标签存储在何处。

> “多个智能体共享的一个角色本质上是一张公用的公司信用卡，由于花销只能归因于该角色，这在一定程度上违背了初衷。”

它看不到的东西同样重要。通过 ARN 附加的托管策略永远不会被检查。内联策略、`NotAction` 和条件不会被评估。从控制台或其他流水线创建的角色永远不会通过此检查。多个智能体共享的一个角色本质上是一张公用的公司信用卡，由于花销只能归因于该角色，这在一定程度上违背了初衷。对于共享角色，AWS 支持不同的 `RoleSessionName` 或会话标签，并且该角色的信任策略必须允许 `sts:TagSession`。

## 3 – 启动时钟，规划退出

归因无法进行追溯，因此你开启它的日期就是历史记录开始的日期。只有在主体进行至少一次 Bedrock 调用后，标签才会出现以供激活，AWS 表示标签键可能需要最多 24 小时才能显示，再需要 24 小时才能激活。[成本分配标签不可追溯](https://docs.aws.eu/bedrock/latest/userguide/cost-mgmt-iam-principal-tracking.html)：只有激活后产生的成本才会被打标签，并且激活必须从管理账户或独立账户进行，而不是成员账户。每延迟一周，就会有一周的花销永远无法获得名称。

行之有效的顺序很短。给你知道的角色打上标签。将 owner 激活为成本分配标签。使用调用者身份创建导出。为每个所有者设置预算。一天后运行查询，以后每月运行一次。

然后规划退出。大多数智能体角色是为了某个项目而存在的，并非永恒，[没人记得的角色](https://thenewstack.io/governing-ai-agent-credentials/)正是孤立花销（orphaned spend）的开始。如果一个角色注定是临时的，请将其放在具有 [TTL](https://docs.envzero.com/guides/policies-governance/policy-ttl)（生存时间）的环境中，以便它在工作结束时随之离开。

> “你不应该从发票中才得知某个角色的存在。在它拥有主管之前，它直接向财务部门汇报。”

亲自试一试，无需购买。上面的 Rego 可以在 conftest 中免费运行。如果你更愿意在部署时强制执行，env zero 的[免费计划](https://docs.envzero.com/changelogs/2026/07/free-plan)包含自定义审批策略和环境 TTL，而 [CloudQuery 平台](https://www.cloudquery.io/docs/cli/introduction/platform-vs-cli)的免费层可以同步角色本身，因此你可以检查所有者标签是否与你的目录一致，[就像处理资源一样](https://thenewstack.io/reassign-cloud-resource-ownership/)。

## 像有人在监视一样花钱

你不应该从发票中才得知某个角色的存在。这是一个烫手山芋，每月按时送达，收件人是账户而不是个人，在不同人之间传来传去，直到落入回邮件最快的那个人怀里。当大家互相推卸责任时，角色仍在继续消费，因为智能体只会消耗预算；在它拥有主管之前，它只能向财务部门汇报。