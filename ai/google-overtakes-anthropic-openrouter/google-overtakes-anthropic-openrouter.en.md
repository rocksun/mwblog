![A neck and neck race](https://cdn.thenewstack.io/media/2026/11/126ddd24-getty-images-mhz5eewnoms-unsplash-1024x607.jpg)

**Google overtook Anthropic in daily spending on OpenRouter on Sunday** for the first time in 2026, following a series of Gemini releases that appear to be changing how developers distribute inference workloads across frontier model providers.

[Data published Monday by OpenRouter](https://x.com/openrouter/status/2127441848339988867) shows Google led all model developers in spending on the platform on November 29. Google’s share of combined spending between Google and Anthropic has been climbing since October, with gains following the releases of Gemini 4 Argon, Carbon, Hydrogen, and Neon.

The milestone comes just one week after OpenRouter [reported](https://x.com/openrouter/status/2124925631012209137) that weekly spending on Google’s models exceeded OpenAI’s, crediting the reception of Gemini 4 Neon and Carbon.

Competitive inference costs, renewed confidence in Gemini’s capabilities and the adoption of multi-model agent architectures could help explain Google’s gains, particularly among developers who have already built their workflows around Claude.

> “For a long time, many developers simply weren’t seriously evaluating Gemini because they assumed it was no longer competitive at the frontier.”

“For a long time, many developers simply weren’t seriously evaluating Gemini because they assumed it was no longer competitive at the frontier,” [Jaya Gupta](https://www.linkedin.com/in/jayagupta10/), a partner at Foundation Capital, tells *The New Stack*. “Recent usage suggests that assumption is being revisited.”

## Neon undercuts Claude on cost

The November 18 release of Gemini 4 Neon gives engineering teams an alternative to Anthropic’s frontier models at a substantially lower cost in some coding agent evaluations.

In [testing conducted by Artificial Analysis](https://artificialanalysis.ai/articles/gemini-4-neon-intelligence-gain/), Neon running at xhigh reasoning within Google’s Antigravity CLI scores 59 on the Coding Agent Index, ahead of Gemini 4 Carbon at 55 and Claude Opus 5.5 and Claude Fable 5.2 at 58.

Neon averages $6.86 per task, compared with $12.61 for [Claude Opus 5.5](https://thenewstack.io/claude-opus-5-5-lifecycle/) at maximum reasoning and $15.47 for Claude Fable 5.2 at xhigh, both running within Claude Code.

The cost difference gives teams running concurrent agents a financial incentive to evaluate Gemini, although additional verification and remediation could offset those savings.

One developer [writing in the ClaudeAI subreddit](https://www.reddit.com/r/ClaudeAI/comments/1y63opq/claude_opus_55_vs_gemini_4_neon_for_coding/) describes analyzing 14 days of agent transcripts, including approximately 410 Neon turns, 350 Opus turns and nine sessions involving mid-thread handoffs between the models.

The developer, posting under the username rollfaster, reports that Neon was approximately 30% faster and averaged $0.67 per coding turn compared with $1.57 for Opus. However, Opus performed substantially more repository searches, inspected more complete files and ran more builds and tests.

> “My gut feeling was that Neon is more creative and faster, while Opus is just more thorough and doesn’t quit early.”

“My gut feeling was that Neon is more creative and faster, while Opus is just more thorough and doesn’t quit early,” the developer writes.

Rather than abandon Neon’s cost and speed advantages, the developer began experimenting with prompt hooks that require more extensive repository searches and verification before the agent completes a task.

“More broadly, this is a reminder that benchmarks only go so far,” Gupta tells *The New Stack*. “Developers ultimately trust what works in production and in their day-to-day workflows. A model’s position in benchmark rankings matters far less than firsthand experience with quality, reliability, and output.”

## Gemini finds a place in Claude workflows

Google’s spending gains may also reflect changes in agent architecture that enable the company to capture inference workloads without displacing Anthropic as a team’s primary model provider.

“I do believe this reflects a durable shift toward multi-model and multimodal agent architectures,” Gupta tells *The New Stack*. “As models become more specialized, developers are increasingly willing to route different tasks to different systems rather than relying on a single provider for every workflow.”

The developer who analyzed Neon and Opus transcripts describes using both models within the pi agent harness.

“We’ve been using Gemini Neon to start sessions and plan, then switching to Claude Opus to do the heavy coding (both in the same harness, pi),” the developer writes.

In the developer’s testing, Opus caught implementation issues Neon missed, including initialization order, key collisions and UI label mappings. Neon performed better on open-ended research, architecture and prototyping.

## Gemini audits Claude’s output

Other developers are assigning Gemini to review Claude’s implementations. In a [discussion in the ClaudeCode subreddit](https://www.reddit.com/r/ClaudeCode/comments/1y86v51/neoncarbon_auditing_claude_and_finding_a_lot_of/), one contributor describes running both Neon and Carbon against work produced by Claude Opus 5.5.

“I’m having Neon/Carbon extensively audit work done by Opus 5.5 and boy does it keep catching it out/overstating its achievements,” the contributor writes.

The user reports finding discrepancies across several projects, including application development, and game development in Unreal Engine 5.

Gupta believes interest in Gemini could persist beyond Neon’s release for several reasons, including capabilities beyond code generation.

“First, many developers are commenting on Gemini’s writing quality, which is one of the hardest capabilities for model providers to improve and differentiate on,” Gupta tells *The New Stack*. “Second, workflows such as using Gemini Neon to audit Claude outputs have created a practical reason for teams to test Gemini in real-world environments.”

“Finally, some developers are reassessing model-provider choices based not just on technical performance, but also on alignment with how they want to build and operate their products,” Gupta adds.

## Model churn could reverse this

Less than two weeks after Neon’s release, Google’s spending gains could still reflect a temporary redistribution of inference budgets as teams evaluate the model.

[Vercel’s November AI Gateway Production Index](https://vercel.com/blog/ai-gateway-production-index-november-2026) reports that approximately half of the teams processing at least 10 million tokens per month changed their primary model by token volume in October. Among those teams, 80% moved to a newer model and 60% switched model developers.

Vercel estimates that models have an effective usage half-life of approximately six weeks. A typical model reaches peak adoption within a month of release, but 75% of the teams using it at that peak stop using it within the following four weeks.

Google has experienced this pattern before. Vercel’s [September production index](https://vercel.com/blog/ai-gateway-production-index-september-2026) reports that Gemini 3 Flash lost 95% of its share of gateway tokens between May and August, with more than three-quarters of that lost volume moving to models from competing AI labs.

Anthropic continues to lead spending on Vercel’s AI Gateway, accounting for approximately 32% of October spending compared with nearly 15% for OpenAI. Through October, Anthropic also accounted for 42.7% of new paid teams’ initial provider choices, compared with 24% for OpenAI and 16.5% for Google. Anthropic led that measure in nine of the previous 11 months.

OpenRouter’s announcement does not disclose whether Anthropic’s absolute spending has declined, how much of Google’s growth is attributable to Neon or whether existing customers are responsible for the change. The company was contacted for comment.

Gupta believes Google can convert auditing workloads into primary execution workloads if developers keep seeing favorable results in their own environments.

> “Once developers adopt a model and experience strong results firsthand, there’s a natural path toward broader deployment.”

“Once developers adopt a model and experience strong results firsthand, there’s a natural path toward broader deployment,” Gupta says.

Anthropic’s investment in Claude Code and its supporting agent ecosystem gives Google a competitor with established integrations across repository management, tool execution and agent orchestration. Gemini’s performance may justify a change in model routing, but replacing an established development environment carries a greater engineering cost.

“The key challenge isn’t model quality so much as product execution: Google still has work to do around the developer experience, tooling, and infrastructure layer,” Gupta says. “If it moves aggressively there, I think the market may be underestimating the scale of the opportunity.”

The post [Google overtook Anthropic in OpenRouter spend — for just one day](https://thenewstack.io/google-overtakes-anthropic-openrouter/) appeared first on [The New Stack](https://thenewstack.io).