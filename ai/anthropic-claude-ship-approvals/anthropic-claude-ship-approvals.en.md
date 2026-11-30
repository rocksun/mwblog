![](https://cdn.thenewstack.io/media/2026/04/4ee2d757-img_0972-1024x768.jpg)

Anthropic on Monday launched [Claude Ship](https://code.claude.com/docs/en/claude-ship), a set of three agents that can review pull requests (PRs), fix them, and approve them — if the team’s policy allows.

The first of these three agents, [Code Review](https://thenewstack.io/anthropic-launches-a-multi-agent-code-review-tool-for-claude-code/), already became generally available in October. The other two are new and in beta.

PR Steward pushes fixes for failing CI checks, merge conflicts, and review feedback, while Claude Approvals reads a policy in the team’s GitHub repository to determine whether a PR still needs a human reviewer.

For a while now, Anthropic has been saying that [Claude already writes most of the code](https://thenewstack.io/anthropic-claude-code-verification/) for Claude Code. The slow part, the company argues, now comes after a developer opens a PR. By the time the review comes back, that developer may have already moved on to something else. This means even a minor change means putting that work aside to push a fix, wait for the checks to run again, and track down someone to approve it.

Most companies don’t work at the pace of Anthropic, but the [bottleneck of code reviews](https://thenewstack.io/harness-ai-code-review/) — and the DevOps lifecycle in general — is something that slows down virtually all businesses at this point.

![](https://cdn.thenewstack.io/media/2026/11/b9880e31-claude-ship-1-1024x521.png)

Credit: Anthropic.

## Who has to sign off?

Most companies won’t be willing to completely trust AI to review all code, but as Anthropic notes, maybe it means not every change needs two reviewers to agree, for example.

In practice, this could mean a change to a mission-critical billing service would still need two reviewers besides the author, including someone from the payments team. But for most other code, a clean review from Claude could cut the number of necessary human approvals to just one. And, if the change only touches documentation, that same review lets Claude approve it on its own.

To set all of this up, teams write those rules in .claude/approvals.yml, where they can also define their own classifiers in natural language. Anthropic recommends running the policy in observe-only mode first to see which PRs Claude would approve, before making its sign-off a required check.

PR Steward does its work before a PR gets to that point. It can act on feedback from people and other review tools, but it can’t approve or merge a PR. After each push, it comments on what it changed and how to undo it.

Admins can enable Claude Ship for a whole repository, and developers can also run `/ship` in Claude Code to push a change, open a PR, and work through feedback and failing checks. The command runs locally for up to seven days, so the session has to stay open and the computer awake.

![](https://cdn.thenewstack.io/media/2026/11/ae33c083-claude-ship-2-1024x902.png)

Credit: Anthropic.

## How GitHub, Cursor, and CodeRabbit handle approvals

Unsurprisingly, other coding tool vendors are [tackling the same bottleneck](https://thenewstack.io/entire-trails-agentic-code-review/). GitHub, for example, [introduced approvals for Copilot code review](https://thenewstack.io/github-reviewbench-code-review/) on Sept. 1 and made them generally available on Oct. 28. Admins can restrict which paths Copilot can approve.

Cursor’s PR Routing & Approval agent applies a team’s risk threshold and reads the APPROVAL\_POLICY.md file closest to the changed file. [CodeRabbit](https://thenewstack.io/the-new-bottleneck-ai-that-codes-faster-than-humans-can-review/) lets teams set separate limits for merge risk and security risk in .coderabbit.yaml.

GitHub’s Max review level, now in public preview, also uses models from different providers and reconciles their findings. In Claude Ship, all three agents use Claude.

## How Anthropic uses Claude Ship

Anthropic says the Claude Code team uses Claude Ship on many of its own PRs. When a customer flagged a misleading passage in the Analytics API docs, for example, a product manager asked [Claude](https://thenewstack.io/anthropic-claude-tag-slack/)

[Tag](https://thenewstack.io/anthropic-claude-tag-slack/), the company’s Slack agent, about it. Tag opened a PR, Code Review found nothing blocking it, and a docs reviewer signed off. The fix merged that evening.

From June to September, the company says, the team [more than doubled the number of PRs it merged](https://thenewstack.io/anthropic-claude-code-verification/) while the share it reverted fell by more than 40 percent.

It’s worth noting, though, that Claude Ship covers only part of that overall process. The team’s own engineering post from October, for example, also describes a separate security review that can block a merge.

TELUS Digital and Carvana are among the early customers. In a statement Anthropic provided, Vatsal Bhatt, director of engineering at TELUS Digital, says, “We keep a human in the loop.” He adds that PR Steward has helped contributors fix issues Code Review caught before a person got to the PR.

Carvana’s pilot uses PR Steward to work through review feedback, according to Alex Devkar, its senior vice president of engineering and analytics. Neither customer describes using Claude to approve a PR on its own.

## Pricing and availability

Team and Enterprise customers can enable Claude Ship for GitHub repositories unless they use Zero Data Retention, Anthropic’s HIPAA configuration, or customer-managed encryption keys.

Anthropic bills by the token. At Code Review’s launch in March, the company put the average cost at $15 to $25 per review (which isn’t exactly cheap, but cheaper than shipping broken code…).

Running `/ship` counts as regular Claude Code usage, and while Claude Approvals has no base charge of its own, classifiers consume billable tokens just like any other model use. Policies that call for Code Review trigger a paid review, even in observe-only mode.

There is a bit of a trial period, though. Eligible Enterprise customers have until Jan. 15, 2027, to claim “at least” $10,000 in Claude Ship credits, Anthropic says, but they have to use them within 30 days of claiming those credits.

The post [Anthropic’s Claude Ship lets Claude approve routine pull requests](https://thenewstack.io/anthropic-claude-ship-approvals/) appeared first on [The New Stack](https://thenewstack.io).