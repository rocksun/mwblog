![Abstract diagonal blue light rays and dark shadows representing hidden blind spots in AI agent software testing](https://cdn.thenewstack.io/media/2026/12/f894cbcd-aakash-dhage-dfkqic6js7u-unsplash-1024x563.jpg)

Incident.io shared a number this fall that every engineering leader running coding agents should look at closely. In September, the company [shipped 3.4 times as many pull requests to production](https://newsletter.pragmaticengineer.com/p/the-pulse-details-of-incidentios) as in the same month a year earlier. Incidents per 1,000 pull requests fell 60%. Total incidents still went up.

They got better at shipping safe changes, but they still had more incidents. This isn’t a story about bad AI code. It’s arithmetic. Incremental improvements in code verification are not enough to keep up with the growing rate of output.

Coding agents are the reason the arithmetic matters now. Teams are giving agents more autonomy, from picking up a ticket to opening a pull request, and every agent they add raises the number of changes headed for production. Most teams test those changes the way they did in a slower world, when people wrote the code and could explain it.

> “They got better at shipping safe changes, but they still had more incidents. This isn’t a story about bad AI code. It’s arithmetic.”

I talk with platform teams every week, and I pulled together [the 2026 data on AI-written code and production incidents](https://www.signadot.com/blog/ai-generated-code-production-incidents/?utm_source=tns&utm_medium=sponsorship&utm_campaign=q4_26_sponsored_content) because the same pattern keeps showing up at companies with little else in common. Here’s what I think is new.

## Post-merge testing rested on two assumptions

For about 20 years, catching integration bugs after merge, in a [shared staging environment](https://thenewstack.io/agent-code-validation-bottleneck/), was good enough. It worked because of two assumptions.

First, the number of changes was capped by how fast people could write code. A team could only open so many pull requests a week, so staging could only get so crowded, and on-call could only see so many new failures.

Second, when a change broke, the person who wrote it understood it. They knew what they meant the change to do, and debugging started from that knowledge.

Coding agents removed both assumptions.

## Incidents scale with changes, not with headcount

Production incidents per week come down to two numbers: changes per week, and the share of those changes that fail. Most of the debate about AI code quality is about the second number. The first one is moving much faster.

By September 2026, [more than 40% of pull requests on GitHub started with an agent’s first draft](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/), up from 17% in March. Merged pull requests on GitHub reached 1.3 billion, against 538 million the year before. Across more than 500 companies, DX found [pull requests per developer up 75% in four quarters, while change failure rate barely moved](https://getdx.com/uploads/state-of-ai-impact-in-engineering-q3-report.pdf).

Put those together. If the failure rate stays flat and volume doubles, incidents double. If you are as good as incident.io and cut the failure rate by 60%, a 3.4 times jump in volume still leaves you with about 40% more incidents than before.

![Infographic comparing on-call capacity a year earlier against with coding agents.](https://cdn.thenewstack.io/media/2026/12/923619ef-image-1024x512.png)

## Nobody on call wrote this code

The second assumption fails with less warning, and I think it matters more.

When an agent writes a change, the author is a session that no longer exists. The engineer who approved it read a diff (or a report from an agent that did). The engineer paged at 2 a.m. may never have seen it.

> “When an agent writes a change, the author is a session that no longer exists. The engineer paged at 2 a.m. may never have seen it.”

Anthropic [ran a randomized trial on this](https://www.anthropic.com/research/AI-assistance-coding-skills) early in 2026. Engineers who used AI to write code scored 50% on a comprehension quiz afterward, against 67% for engineers who wrote it by hand. Debugging showed the widest gap. It was a small study of mostly junior engineers using a chat assistant rather than agents, but the direction is hard to ignore.

So each bug that escapes now costs more to find. And when the fix is also agent-written, proving it works becomes the slow part of the incident.

## A green build says less than it used to

Agents write plenty of tests. The trouble is that the same agent usually writes the code, the unit tests, and the mocks, so all three share the same assumptions. If the agent misreads a contract with another service, the mock encodes the misreading and the test passes.

Researchers see this pattern in benchmarks. In one 2026 cross-repository benchmark, an agent’s change to two services failed because [both implementations and the added tests shared the same incorrect assumption](https://arxiv.org/pdf/2609.33382), so the local tests passed without delivering the required behavior. Missing tests aren’t the issue. In a study of Java repositories, [agent-supported pull requests were more likely to add tests than human-authored ones in the same repository](https://arxiv.org/pdf/2610.35297). The issue is that nothing in the loop checks the agent’s assumptions against anything the agent didn’t write.

> “The trouble is that the same agent usually writes the code, the unit tests, and the mocks, so all three share the same assumptions.”

That gap matters because many production incidents start between components, not inside them. In a Microsoft Research study of 152 high-severity incidents in Microsoft Teams, [code bugs caused only 27%](https://dl.acm.org/doi/10.1145/3542929.3563482). Dependency failures, infrastructure, deployment errors, and configuration bugs caused most of the rest.

None of that shows up in a unit test with mocks. It shows up when the change meets the rest of the system.

## After merge is too late

Code review still matters, and so do unit tests. They catch a lot, and they’re cheap. But they check text and isolated pieces, and many failures happen between services.

The check that doesn’t share the agent’s blind spots is running the change in a production-like environment, against the services, contracts, and data shapes it will meet in production. That check has to happen before merge, because volume breaks the post-merge model. A shared staging environment that sees 10 agent changes land together has to work out which one broke it, and that backlog grows with every agent a team adds.

CircleCI’s 2026 data already shows the strain. For the median team, [feature-branch throughput rose 15% while main-branch throughput fell 7%](https://circleci.com/blog/five-takeaways-2026-software-delivery-report), and main-branch success hit its lowest level in over five years. Agents are [writing more code](https://thenewstack.io/ci-bottleneck-agent-verification/) than teams can safely merge.

## Every change needs its own production-like environment

Three requirements follow from that. The first is isolation per change: every pull request, whether a person or an agent opened it, gets its own environment, so a failure points to one change.

The second is production-like dependencies, so the change runs against the services it calls instead of mocks the agent wrote for itself.

The third is agent speed. Verification has to finish in minutes, not wait in a queue, and it has to be cheap enough to run on every change.

Copying the whole stack for every pull request meets the first two requirements and fails the third, because it gets expensive fast. The pattern that holds up shares most of the system. One environment runs stable versions of every service. For each change, only the services it modifies are deployed, test traffic for that change reaches those versions, and every other call falls through to the shared stable services.

In practice, an agent opens a pull request, gets its own environment in seconds, and runs its checks against the rest of the system before anyone reviews the change. A failure lands on that pull request alone, and the agent can fix it while the context is still in its session.

This also changes where engineers spend their time. The scarce hour is now the one spent judging whether a change is right. Spent reading a diff, that hour doesn’t scale with agent output.

Spent watching the change run in a production-like environment, the same hour lets one engineer approve far more changes with confidence. This is the pattern Signadot packages as lightweight ephemeral environments for distributed applications.

![Infographic comparing verify after merge against verifying each change before merge.](https://cdn.thenewstack.io/media/2026/12/c237e034-image-1024x725.png)

## Ready to merge needs a new definition

Agents made code cheap, but they didn’t make being wrong cheap. The teams handling this well changed what ready to merge means: reviewed, tested, and seen running in a production-like environment. Run the numbers for your own team by multiplying changes per week by your [change failure rate](https://thenewstack.io/ai-development-speed-resilience/), then ask what your on-call rotation looks like at three times the volume. We built Signadot to make that last check fast enough to run on every change, and our list of requirements [before an AI-generated pull request merges](https://www.signadot.com/blog/checks-for-ai-generated-prs/?utm_source=tns&utm_medium=sponsorship&utm_campaign=q4_26_sponsored_content) is a practical place to start.

The post [Fewer bugs per change, more incidents: the math of agentic development](https://thenewstack.io/agentic-development-incident-math/) appeared first on [The New Stack](https://thenewstack.io).