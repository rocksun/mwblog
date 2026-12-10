![Dark, turbulent abstract digital ocean under a black horizon, representing hidden cloud security risks in mergers and acquisitions.](https://cdn.thenewstack.io/media/2026/12/f166c255-osarugue-igbinoba-fprckmotu1i-unsplash-1024x576.jpg)

**Verizon learned about Yahoo’s breaches after it signed the deal**, bringing the price down by [$350 million](https://www.cbsnews.com/news/verizon-yahoo-merger-price-data-breaches). Marriott was ultimately hit with an £18.4 million fine for a GDPR violation, reduced from £99.2 million, after it told the UK Information Commissioner’s Office it had only been able to do [limited due diligence](https://www.mayerbrown.com/en/insights/publications/2020/11/marriott-international-inc-fined-18m-for-personal-data-breach-by-the-uk-ico-under-the-gdpr) on Starwood’s systems, and the breach it hadn’t found kept running after the acquisition closed.

The cloud version of this story doesn’t make headlines as often, because it rarely goes wrong all at once. In a 2025 [FTI Consulting survey](https://www.fticonsulting.com/about/newsroom/press-releases/fti-consulting-study-reveals-cybersecurity-attacks-are-an-increasing-threat-to-ma) of CISOs, M&A heads and general counsel, nearly one in four had a cyber incident during or shortly after a transaction, and only 23% said they manage cyber risk proactively once the deal closes. The exposure grows after close, when attention drops.

> “The exposure grows after close, when attention drops.”

Most acquirers handle this with paperwork. Before close, the target fills out a security questionnaire, uploads architecture diagrams and policy documents to the data room, and answers questions in a few interviews, often run by an outside diligence firm. After close, someone exports account lists and console screenshots into a spreadsheet, and the security team connects its scanner once access is granted, usually weeks later. Each step depends on what the seller knows and chooses to share, and none of it is rerun once the deal closes.

## 1. Query the estate before you get the keys

You rarely get the target’s credentials before close, but you don’t need them. CloudQuery’s CLI runs from a single YAML file that lists the clouds, tables, and destination. The target runs it read-only, collects only metadata and configuration, and the output lands in a database or files the target controls. They send you the results. Most deals keep this level of detail inside a clean team until close, so agree up front on who can see the output. The M&A use case page [add link] walks through the full setup, and the [CLI quickstart](https://www.cloudquery.io/docs/cli/getting-started) covers the install and a first sync. After close, you run the same file against your own database.

A Fortune 50 retailer’s M&A integration team works this way on every deal: one CloudQuery database for inventory, compliance reporting, and security analysis across the AWS, GCP, and Azure accounts each acquisition brings. The first question they ask is the one nobody can answer from a data room.

```

SQL
-- acquired_accounts: the account IDs in scope for this deal
-- acquirer_directory: a view over your Okta or Entra ID user tables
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

> “A bucket tagged with an engineer who exists in the target’s directory but not yours counts as unowned, because on day one it is.”

A bucket tagged with an engineer who exists in the target’s directory but not yours counts as unowned, because on day one it is. Swap the table for any other resource type, and the query works the same way. The result is a list of things the buyer can’t explain, which is a better starting position than a spreadsheet of what the seller remembered. While you count, stop the estate from growing: if the acquired team deploys through [infrastructure as code](https://thenewstack.io/6-actionable-iac-tips-for-cloud-practitioners-in-2025/), add a policy check that rejects any new resource without an owner from your side.

## 2. Give everything a time to live

Transition service agreements run for a fixed term; the acquired company’s contracts and accounts get consolidated on a schedule, and the cloud estate should have a date too. Pick one, 90 days after close, for example, and add it to the query as a column. Any resource still without a valid owner on that date either gets claimed, codified, or retired. For environments env zero manages, a [TTL](https://docs.envzero.com/guides/policies-governance/policy-ttl) does the same job automatically, and the environment expires unless someone with a name extends it. For everything else, the clock is the weekly rerun of the query from section 1, sent to whoever the tag claims, with the deadline printed next to the resource.

## What the same database answers

Once the inventory exists, the other questions of a deal are queries against it.

**Inherited risk.** Findings from Wiz, CrowdStrike, or Snyk can be joined to the inventory by resource ID, so exposure ranks by account and owner [instead of alert volume](https://thenewstack.io/cloud-security-triage-cadence/).

**Compliance.** The acquirer’s audit scope now includes environments it didn’t build. Each control becomes a saved query that runs [across the combined estate](https://thenewstack.io/pulumis-ai-agent-tackles-infrastructure-compliance-backlogs/), and auditors get a report instead of a folder of console screenshots.

**Divestitures.** Carving a business unit out means knowing its dependencies. The AWS relations transformer maps resources to the networks and roles they touch, showing what must be separated before anything moves.

**Idle spend.** Unattached volumes and stale snapshots, priced against Cost and Usage Report data, are usually the first savings the integration team can show.

## Have the list before someone asks for it

Diligence tells you what you agreed to buy. The inventory tells you what you bought. The day the deal closes, every account the diligence missed also becomes yours, liabilities and all. Whoever signed the integration plan will be the first one called up to explain those accounts, so it’s worth having a list ready before somebody’s asking for it.

The post [Your acquisition closed. Its cloud accounts are now your problem.](https://thenewstack.io/mergers-acquisitions-cloud-inventory/) appeared first on [The New Stack](https://thenewstack.io).