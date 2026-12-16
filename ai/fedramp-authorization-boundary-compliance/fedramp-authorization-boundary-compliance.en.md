![Abstract digital waves of glowing blue and magenta particles curving against a dark background, symbolizing FedRAMP cloud authorization boundaries.](https://cdn.thenewstack.io/media/2026/12/96479f08-getty-images-ftowcxy_fxe-unsplash-1024x576.jpg)

On December 7, FedRAMP’s [vulnerability detection](https://thenewstack.io/machine-speed-vulnerability-discovery/) and response (VDR) and vulnerability evaluation and reporting (VER) rules became [mandatory](https://fedramp.gov/notices/0017) for every FedRAMP-certified cloud offering.

Providers under a corrective action plan get a grace period until March 7, 2027. The remediation clocks, summarized by [BleepingComputer](https://www.bleepingcomputer.com/news/security/fedramp-vdr-and-ver-daily-scans-are-only-the-beginning/), run from 192 days at the gentle end to 12 hours for the worst case on the highest class. Rev5 holders validate machine-based resources at least monthly. The 20x rules follow on January 1, 2027, and FedRAMP stops accepting new Rev5 applications on June 11, 2027.

Each of those clocks starts with a finding, and each finding needs an asset. The [detection rules](https://fedramp.gov/2026/providers/rev5/rules/vulnerability-detection-and-response/) cover the whole cloud service offering, and the cadences for sampling resources run from every 14 days at Class A to daily at Class D. However, the rules don’t say how to find out what you have; they assume you already know.

> “Hostnames and account IDs are data too, and the boundary doesn’t make exceptions for metadata.”

Most tools fail on the first requirement. A federal platform team on FedRAMP Moderate told us the standard SaaS version of a cloud inventory tool was out of the question, because nothing can leave the authorization boundary. Hostnames and account IDs are data too, and the boundary doesn’t make exceptions for metadata.

An authorization boundary is a list, and the list has to match the cloud.

## 1. Run the inventory inside the boundary

CloudQuery’s CLI runs in your environment and writes to a database you run, whether that’s Postgres, RDS, Aurora, or S3. With an offline license, sync and migrate run without a connection to the CloudQuery API, and integrations are installed into your own image.

The AWS source syncs every partition, GovCloud included, so the same configuration covers all regions. Keep your GovCloud and commercial regions separate. A global database company has run the CLI self-hosted [across AWS, Azure, and GCP](https://thenewstack.io/governance-as-code-your-infrastructures-missing-guardrail/) since 2022. When it stood up its [FedRAMP workloads in GovCloud](https://thenewstack.io/okta-ai-agents-fedramp/), it gave them a separate env zero organization, both because auditors like clean lines, and because a GovCloud agent should never be one misclick away from becoming the default for a commercial project. A separate deployment per partition does the same for inventory: same schema, same queries, no shared control plane.

Then ask the question your system security plan has to answer.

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

> “The observed\_at column matters as much as the rows, because evidence that doesn’t say when it was observed is an anecdote.”

Every row is either a component the package doesn’t mention or one nobody has claimed. Both are findings you’d prefer to discover before the assessor does. The `observed_at` column matters as much as the rows, because evidence that doesn’t say when it was observed is an anecdote.

## 2. Make the plan say what it is

The query finds drift after the fact. An env zero [approval policy](https://docs.envzero.com/guides/policies-governance/approval-policies) prevents it in the first place, by refusing any new resource that doesn’t carry a person as its owner and an identifier for the component it belongs to.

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

The `component_id` value is the key into the `ssp_inventory` table above, so a resource that passes the gate arrives already matched to the document that describes it. The catch is the policy only governs deployments that go through env zero, so anything created by hand inside the boundary is the query’s job to catch, and the reason to run it regularly

## 3. Start the clock

A remediation deadline starts when someone evaluates a finding. Join scanner findings to the inventory on resource ID, and the owner column tells you who gets the ticket and which clock they’re racing. The findings your scanner never produced are the bigger challenge; it’s harder when you don’t know what you don’t know, and the left join above shows the resources the scanner didn’t see.

Sampling cadences vary by class, so pick the interval that matches yours.

```

SQL
SELECT account_id, max(_cq_sync_time) AS last_seen
FROM aws_ec2_instances
GROUP BY account_id
HAVING max(_cq_sync_time) < now() - interval '3 days';

```

> “An account that has stopped syncing doesn’t appear as an error; it disappears from the inventory, making the inventory look complete.”

An account that has stopped syncing doesn’t appear as an error; it disappears from the inventory, making the inventory look complete. Accounts that never synced won’t show up either, so compare the result against the list of accounts your boundary claims to contain.

## What else assessors ask for

**Evidence for the package.** The inventory supports component inventory evidence (CM-8) on every sync, and the same data feeds the indicators 20x asks you to validate persistently. This is an illustrative mapping to NIST 800-53, so confirm it with your assessor.

**Forgotten resources.** Find unused S3 buckets, detached volumes, and Lambda functions that never run. Each is an attack surface nobody remembers paying for, and each shows up in the inventory with an age and a name once the policy is in place.

**Access reviews.** IAM users, roles, keys, and permissions are tables too, so an AC-2 review is a query with a date on it.

## Test the boundaries

From December 7, providers are expected to show their work continuously, on assets they know exist, with durations that start the moment a finding is evaluated. Boundaries can’t just be drawn on diagrams; they must be reconciled against what’s actually running in the cloud. When the clock on a finding starts, it won’t wait for you to figure out what the finding was attached to, and every tick could have consequences.

The post [FedRAMP compliance: The boundaries that most often get missed](https://thenewstack.io/fedramp-authorization-boundary-compliance/) appeared first on [The New Stack](https://thenewstack.io).