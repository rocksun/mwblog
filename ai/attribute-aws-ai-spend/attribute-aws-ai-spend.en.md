![Abstract 3D render of orange, white, and dark spheres clustering in shadow, illustrating untraceable AI agent spend.](https://cdn.thenewstack.io/media/2026/11/9ef5b54f-ubaid-e-alyafizi-v1ocmzmcqza-unsplash-1024x576.jpg)

**Since April, AWS has been able to** [charge Bedrock inference to an IAM user or role](https://aws.amazon.com/about-aws/whats-new/2026/04/bedrock-iam-cost-allocation), so Cost Explorer can tell you that a role called research-agent-2 ran up the biggest AI line of the month; but what it can’t tell you is who research-agent-2 is. Unless somebody tagged the role, the best you’re going to get is an ARN and a shrug. In effect, you’ve issued a corporate card to an employee with no manager.

Now, the public preview of AWS’s FinOps Agent [traces cost changes to the responsible user or role](https://www.techtarget.com/searchcloudcomputing/news/366644897/aws-launches-finops-agent-expands-bedrock-cost-tracking) and passes the findings to the responsible teams through Jira; if a role is untagged, the trace has nowhere to land.

This is not a minor inconvenience. The FinOps Foundation’s State of FinOps 2026 found that [98% of its 1,192 respondents now manage AI spend, up from 31% two years earlier](https://www.linuxfoundation.org/press/state-of-finops-survey-ai-value-and-skills-top-priorities-as-finops-matures-across-technology-value-98-manage-ai-90-saas-64-licensing-48-data-center-1). Forecasting won’t save you either. A [study of frontier models on SWE-bench Verified](https://www.microsoft.com/en-us/research/?p=1170556) found that repeated runs of the same task could differ by as much as 30x in tokens, with the priciest runs typically about double the cheapest. Models asked to estimate their own usage beforehand consistently underestimated. If neither the task nor the model can say what a run will cost, budgets become aspirational. Attribution after the fact is the only control left.

> “If neither the task nor the model can say what a run will cost, budgets become aspirational. Attribution after the fact is the only control left.”

The role is where the bill, the risk, and the owner have to meet. The earlier pieces in this series covered [attaching an owner at discovery](https://thenewstack.io/attach-owner-cloud-resources/), [reassigning one before a last day](https://thenewstack.io/reassign-cloud-resource-ownership/), and [what happens when the owner is an agent](https://thenewstack.io/ai-agent-cloud-ownership/). This one applies the same strategy to the identity that does the spending: a query, a policy, and a clock.

## 1 – The expense report nobody signed

Bedrock spend carries the caller’s identity only if you ask for it. In Data Exports, create a CUR 2.0 export and select “Include caller identity (IAM principal) allocation data.” Existing exports don’t gain the column retroactively, so this is a new export. Principal tags then appear in the tags map with an `iamPrincipal/` prefix, which makes the question simple: which callers have spend and no owner?

```

SQL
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

The query is adapted from the Athena examples in [AWS’s cost attribution series](https://aws.amazon.com/blogs/machine-learning/part-2-amazon-bedrock-cost-attribution-with-amazon-athena-and-cudos/). It returns every role or user with Bedrock spend this month whose `owner` tag is missing or isn’t an email address, so a team name or an agent’s name fails the same test as a blank. `element_at` returns null for a missing key instead of failing. Rows with no caller identity at all are excluded; those are Bedrock charges attributed to nobody, and they deserve a count of their own.

Two limits belong next to it. AWS attribution covers Bedrock model inference, so compute, storage, and tool costs bill as they always did. As usual, the result is a list of questions, not convictions: each row is a role someone asked for once, and that someone must be known.

### Give the manager a budget

An expense report tells you what was spent. A budget tells someone before it’s spent. Once an owner is active as a cost allocation tag, AWS Budgets can filter on it, so each owner can get an alert when the roles they answer for cross a threshold. No extra tooling is involved, and it’s the closest thing to a spending limit a role with [unpredictable token counts](https://thenewstack.io/22842541cognition-devin-hierarchical-budgets/) can get.

## 2 – No hire without a manager

The query finds roles that already exist. An env zero [approval policy](https://docs.envzero.com/guides/policies-governance/approval-policies) attached to the project where agents deploy can stop new ones from arriving anonymously. The rules are plain OPA/Rego over [standard Terraform plan](https://thenewstack.io/shift-left-hangover-steve-corndell/) JSON, so they run anywhere you check plans. They make two demands:

1. Every IAM role or user in the plan must carry an `owner` tag holding a person’s email address.
2. No policy may grant Bedrock or AgentCore actions on every resource, so a role that names its own resources can’t reach the agent next door.

```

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

To run the same rules in conftest or another CI step, delete the block marked as the env zero wrapper, rename the package to main, and add resource\_changes := input.resource\_changes. Then feed it the output of terraform show -json. The difference is enforcement: a CI check runs only if the pipeline runs it, while an approval policy sits on the project itself, so a deployment can’t skip it.

The owner is read from `tags_all` first, which is where the AWS provider merges `default_tags`, then from `tags`. Policy documents are parsed from the plan, so a policy that isn’t known until apply is denied, since nobody can check a value that doesn’t exist yet, and so is one that isn’t valid JSON. Allow statements are matched on the `bedrock:` and `bedrock-agentcore:` prefixes, case-insensitively, plus the all-actions-on-all-resources grant. Deny statements are ignored. The plan handling is the same as before: standard plans and Terragrunt run-all pass; anything unrecognized is denied. The tag cases use plan JSON written to match the provider documentation, so deploy one tagged role with `ENV0_PRINT_POLICY_INPUT=true` and check where your provider stores its tags.

> “A role shared by several agents is essentially a communal corporate card, and since spend can only be attributed to the role, it somewhat defeats the purpose.”

What it can’t see matters as much. A managed policy attached by ARN is never inspected. Inline policies, `NotAction`, and conditions aren’t evaluated. Roles created from the console or another pipeline never pass through the check. A role shared by several agents is essentially a communal corporate card, and since spend can only be attributed to the role, it somewhat defeats the purpose. For shared roles, AWS supports a distinct `RoleSessionName` or session tags, and the role’s trust policy has to allow `sts:TagSession`.

## 3 – Start the clock, plan the exit

Attribution doesn’t backfill, so the date you switch it on is the date the history begins. Tags appear for activation only after the principal has made at least one Bedrock call, and AWS says tag keys can take up to 24 hours to appear and another 24 to activate. [Cost allocation tags aren’t retroactive](https://docs.aws.eu/bedrock/latest/userguide/cost-mgmt-iam-principal-tracking.html): only costs incurred after activation are tagged, and activation happens from the management account or a standalone one, not a member account. Every week of delay is a week of spend that will never get a name.

The order that works is short. Tag the roles you know about. Activate owner as a cost allocation tag. Create the export with caller identity. Set a budget per owner. Run the query after a day, and again each month.

Then plan the exit. Most agent roles exist for a project, not forever, and [a role nobody remembers](https://thenewstack.io/governing-ai-agent-credentials/) is how orphaned spend starts. Where a role is meant to be temporary, put it in an environment with a [TTL](https://docs.envzero.com/guides/policies-governance/policy-ttl) so it leaves when the work does.

> “You shouldn’t be learning about a role’s existence from an invoice. Until it has a manager, it reports to Finance.”

Try it yourself, no purchase required. The Rego above runs in conftest for free. If you’d rather enforce it at deploy time, env zero’s [Free plan](https://docs.envzero.com/changelogs/2026/07/free-plan) includes custom approval policies and environment TTL, and [CloudQuery’s Platform](https://www.cloudquery.io/docs/cli/introduction/platform-vs-cli) free tier can sync the roles themselves, so the owner tag can be checked against your directory the [same way it did for resources](https://thenewstack.io/reassign-cloud-resource-ownership/).

## Spend like someone’s watching

You shouldn’t be learning about a role’s existence from an invoice. It’s a hot potato that arrives monthly, is addressed to an account instead of a person, and gets passed around until it lands in the lap of whoever answers emails fastest. While blame was being passed around, the role kept spending because agents only consume the budget; until it has a manager, it reports to Finance.

The post [Three AI agents share one IAM role. Which one ran up the bill?](https://thenewstack.io/attribute-aws-ai-spend/) appeared first on [The New Stack](https://thenewstack.io).