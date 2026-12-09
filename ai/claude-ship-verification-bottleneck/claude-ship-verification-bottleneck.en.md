**Anthropic has** [**introduced Claude Ship**](https://thenewstack.io/anthropic-claude-ship-approvals/)**, a set of agents** that take a pull request (PR) from opened to approved. Code Review reads the change and posts findings. PR Steward responds to those findings, to failing continuous integration (CI) checks, and to merge conflicts by pushing fixes.

Claude Approvals reads a policy file in the repository and decides which changes can be approved without a person. A developer who finishes a change in Claude Code runs /ship and moves on to the next task.

Anthropic built this for itself first. The Claude Code team, where [Claude writes most](https://thenewstack.io/anthropic-claude-code-verification/) of the code, [reports](https://claude.dev/blog/solving-code-review-at-anthropic) that from June to September, merged pull requests to Claude Code’s codebase more than doubled while the share that had to be reverted fell by more than 40 percent. That result came from several layers: pre-PR checks, required CI, AI review, risk-tiered human approval, a merge queue, feature flags, and fast rollback. Claude Ship turns part of that internal process into a product.

> “Writing code is no longer the slow step. What remains is everything after the code is written: verifying the change, fixing what fails, and deciding whether it can merge.”

The shape of the product shows where the work is moving. Writing code is no longer the slow step. What remains is everything after the code is written: verifying the change, fixing what fails, and deciding whether it can merge. Claude Ship automates all three.

But a system that turns feedback into fixes can only be as good as the feedback it gets. For teams running distributed systems, the signal that matters most is still the hardest one to produce.

## Claude Ship packages the work that happens after the code is written

The post-code part of the software development lifecycle (SDLC) comes down to three jobs. Verification answers whether the change does what it should. Remediation turns a failure into a new commit. Approval decides whether the result is safe to merge and whether a human needs to see it first. Until now, teams assembled those jobs from separate tools and people: a CI system, a review queue, a CODEOWNERS file, and an engineer who reads failure logs and pushes fixes.

Claude Ship assigns an agent to each job. Code Review covers verification, PR Steward covers remediation, and Claude Approvals covers approval. Anthropic describes Approvals as a smarter CODEOWNERS file, and the comparison fits. Ownership rules route every matching change to a person. A policy file can route only the changes that need judgment.

GitHub [added](https://github.blog/changelog/2026-05-18-one-click-fixes-for-failing-actions-with-copilot-cloud-agent/) one-click fixes for failing Actions workflows with Copilot cloud agent in May. The post-code pipeline is turning into a standard loop: a signal arrives, an agent writes a fix, and the checks run again.

## Code review was the most tractable signal to automate

Starting with review makes sense. A review agent needs two inputs, the repository and the intent behind the change, and both already sit in the PR. It does not need a running copy of the system or access to a test environment. It returns findings in minutes, runs in parallel for as many PRs as a team opens, and costs scale with tokens rather than infrastructure.

Anthropic has pushed this signal far. Code Review looks at a change through multiple lenses, then adversarially checks its own findings before posting them.

> “Review is the cheapest signal to produce, not the one that shows the change works.”

Review still reasons about code it has not run. The Claude Code team [says](https://claude.dev/blog/solving-code-review-at-anthropic) so directly: Each layer catches some problems and misses others. A diff can look correct while breaking a contract with a downstream service, publishing a message an older consumer cannot parse, or running a migration that fails on production data. Those failures appear only when the change runs next to the services, data, and traffic it will meet after release. Review is the cheapest signal to produce, not the one that shows the change works.

## PR Steward will fix whatever its signals can see

PR Steward is the center of Claude Ship, because it closes the loop. It watches a PR, takes feedback from Code Review, other review tools, teammates, and failing checks, and pushes a fix. The checks run again, and the steward keeps going until the PR is green.

The steward does not care where a signal comes from. That is a strength, because any check a team adds becomes something the agent can act on. It also sets the ceiling. If the only signals in the loop are review findings, builds, and unit tests, the steward produces code that reads well and compiles. It cannot fix a broken integration that nothing in the loop detected.

So the question for a team adopting Claude Ship is which failures the loop can detect before merge. Every failure the loop cannot see goes to production, where it costs an incident instead of a commit.

![Diagram illustrating the feedback signals feeding into the fix loop.](https://cdn.thenewstack.io/media/2026/12/a76d987d-image-1024x597.png)

## Distributed systems run into the old CI bottleneck

For an application that CI can build and test in one place, the loop closes inside the runner. The checks the Claude Code team lists are lint, types, cross-platform tests, build, and packaging. That way, a developer tool can be exercised in full. A system of dozens of services, databases, and message queues cannot.

Testing a change to one of those services means running it next to the services it calls and the ones that call it. Integration and end-to-end tests need a production-like environment, and for most teams that means one [shared staging environment](https://thenewstack.io/merging-to-test-is-killing-your-microservices-velocity/). SeatGeek’s engineers [describe](https://chairnerd.seatgeek.com/ephie) a conflict at the heart of the shared staging environment: teams deploy over each other’s services, and staging spends much of its time broken.

An agent loop makes both problems worse. Each fix the steward pushes triggers another test run, so a steward working across many PRs adds load to an environment that can test only a few changes at a time. Results also get noisy. When another team’s deploy breaks staging, the failure lands on your PR, and the steward will try to fix code that was never broken.

## Approval policies can only trust the evidence they get

Claude Approvals moves the same problem to the merge decision. A team writes a policy that says which changes are routine enough to approve automatically and which need human sign-off. Anthropic recommends starting in observe-only mode, then requiring the approval through branch protection once the team trusts it.

What a team can safely call routine depends on the evidence attached to the PR. If a change has passed review and unit tests only, a careful policy has to send anything that touches an API, a schema, or a message format to a human. In a microservices codebase, that covers a large share of the changes that matter, and the human review queue comes back.

> “The scope of automatic approval grows with the depth of verification behind it, which makes verification, more than the approval agent, the limit on how much of the pipeline runs without a person.”

When every PR carries proof that the change ran against the surrounding services and passed integration tests, the policy can approve more changes with confidence. The scope of automatic approval grows with the depth of verification behind it, which makes verification, more than the approval agent, the limit on how much of the pipeline runs without a person.

## Production-like environments at the speed of code review

Closing the gap means producing the runtime signal the way review is produced: per change, in parallel and in minutes. That takes environments in two places.

The first is the agent’s own loop, before /ship. A coding agent that can run its change in a production-like environment while it works catches most integration failures before a PR exists. Fewer failures reach CI, and the steward has less to fix.

The second is CI. Every PR, including every fix the steward pushes, gets its [own isolated environment](https://thenewstack.io/engineers-become-process-engineers/), so tests run in parallel, and each failure belongs to the change that caused it. A full copy of the stack per PR is too slow and costly at agent volume. The workable model is a virtualized full-stack environment. It deploys only the services the change touched, shares a single set of stable versions of everything else, and carries an environment identity on each request.

Hence, test traffic reaches the version under test and isolates the databases and queues the change writes to. An environment like that starts in seconds and costs one extra deployment, not another copy of the stack.

The test results then reach Claude Ship like any other check, with the turnaround and isolation of a review. This is the pattern Signadot provides for teams running microservices, both in the agent’s inner loop and for pre-merge verification of every PR.

![Diagram comparing one shared staging environment against an environment per change.](https://cdn.thenewstack.io/media/2026/12/f7a953a9-image-1024x614.png)

## The factory is built, and feedback decides what it ships

Anthropic has packaged the structure of a software factory: verification, remediation, and approval, wired into the PR and running at agent speed. Claude Team and Enterprise customers on GitHub can turn it on, so the structure is no longer an advantage. The difference between teams will be the quality of the feedback they feed into that loop. Review tells the steward whether the code reads correctly, and only a production-like environment tells it whether the change works.

If you want that signal as fast as a code review, [Signadot](https://www.signadot.com/?utm_source=tns&utm_medium=sponsorship&utm_campaign=q4_26_sponsored_content) is a practical place to start.

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://cdn.thenewstack.io/media/2023/11/b231156a-arjun-iyer.jpg)

Arjun Iyer, CEO of Signadot, is a seasoned expert in the cloud native realm with a deep passion for enhancing the developer experience. Boasting over 25 years of industry experience, Arjun has a rich history of developing internet-scale software and...

Read more from Arjun Iyer](https://thenewstack.io/author/arjun-iyer/)