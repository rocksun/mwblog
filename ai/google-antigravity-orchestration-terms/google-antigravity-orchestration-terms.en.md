![Man against a brick wall](https://cdn.thenewstack.io/media/2026/12/7caa9234-ubaid-e-alyafizi-f1n95dhtrpg-unsplash-1024x768.jpg)

Google has revised its Antigravity terms of service after developers pushed back against restrictions on third-party agent orchestration.

Developers [can now run Antigravity as a subagent within another harness](https://antigravity.google/terms), although using Gemini directly in their own agent loops still requires separate API access.

Among those who criticized Google’s original policy was Letta CEO [Charles Packer](https://www.linkedin.com/in/charles-packer/), who pointed to the emergence of “meta-harnesses” that [coordinate coding agents from multiple providers](https://thenewstack.io/openai-cursor-coordinator-agents/).

## What the revised terms allow

Google’s previous terms left developers uncertain whether dispatching tasks to [its official coding agent](https://thenewstack.io/google-io-antigravity-codemender-ai-agentic/) from another harness violated the terms, even when they were not circumventing authentication or usage limits.

Packer [criticized the restrictions on X](https://x.com/charlespacker/status/2127230829655204181), shortly after Google’s November 18 launch of [Gemini 4 Neon](https://antigravity.google/blog/gemini-4-neon-in-google-antigravity).

> “Humans are moving further up the stack — explicitly banning A2A is a crazy choice right as the ‘meta-harness’ concept is just taking off.”

“Humans are moving further up the stack — explicitly banning A2A is a crazy choice right as the ‘meta-harness’ concept is just taking off,” Packer writes.

While Packer refers to A2A, the integrations at issue include the Agent Client Protocol (ACP), and programmatic invocation of Antigravity through its CLI.

*The New Stack* reached out to Packer for his assessment of the revised terms but has not received a response.

## Google draws the new lines

Google Antigravity lead [Varun Mohan](https://www.linkedin.com/in/varunkmohan/?utm_source=chatgpt.com) [says the company revised its terms](https://x.com/_mohansolo/status/2127598572006744189) in response to developer feedback.

> Developers can now invoke Antigravity through ACP or its headless CLI without modifying Google’s runtime.

Developers can now invoke Antigravity through ACP or its headless CLI without modifying Google’s runtime. The company still prohibits the use of Antigravity credentials outside its official runtime, inference proxying, and subscription pooling across users.

Google’s [updated FAQ](https://antigravity.google/docs/faq?) directs developers running their own Gemini-powered agent loops to obtain API access through Google AI Studio or Gemini Enterprise Agent Platform. Violations can result in the suspension of Antigravity access rather than the developer’s entire Google account, and developers can appeal that decision.

Google CEO [Sundar Pichai](https://www.linkedin.com/in/sundarpichai/?) [responded to Mohan’s announcement](https://x.com/sundarpichai/status/2127606738878874103), saying he had met with the Antigravity team to prioritize improvements to account security, internal processes, and customer support.

## Orchestrating agents across providers

In March, Letta co-founder and CTO [Sarah Wooders](https://www.linkedin.com/in/wooders/) described how she [uses Letta Code to orchestrate Claude Code and Codex](https://www.letta.com/blog/orchestrating-coding-agents/) as subagents. Her primary agent retains knowledge of her preferences, codebase, and previous decisions while delegating individual assignments to agents operating with isolated context.

Wooders sends implementation plans to subagents for review without sharing the conversations that produced them. Letta Code can also pick up previous conversations with its subagents if she has follow-up questions.

[T3 Code](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-antigravity.md) integrates Google’s official Antigravity ACP agent alongside Claude, Codex, and other coding agents, and the revision resolved a concrete snag for it. On November 25, T3 Code developer Julius [said on X](https://x.com/jullerino/status/2125728001572921473) that the team had been asked to remove Antigravity usage-limit reporting because it violated Google’s terms and had asked Google to expose the information through ACP so it could restore the feature.

> “Huge! T3 Code’s multi-harness capabilities are now blessed in the Antigravity TOS.”

After the update, CEO [Theo Browne](https://www.linkedin.com/in/t3gg/) [wrote](https://x.com/theo/status/2127607375725224359), “Huge! T3 Code’s multi-harness capabilities are now blessed in the Antigravity TOS,” and Google DeepMind’s [Patrick Toulme](https://www.linkedin.com/in/patrick-c-toulme-150b041a5/) [confirmed](https://x.com/PatrickToulme/status/2127604760190857651) that its `delegate_task` functionality should now be permitted.

## Subscription rules shape the stack

Asked on X whether invoking Antigravity from T3 Code with a Google subscription would consume the user’s existing quota or incur separate API charges, Browne [responds](https://x.com/theo/status/2127611661649596471), “Quota!”

Google’s [Antigravity plans](https://antigravity.google/docs/plans?) provide usage quotas based on subscription tier. On Tuesday, Mohan [announced a Gemini quota reset](https://x.com/_mohansolo/status/2127648858826223888) for all Antigravity users. Last week, Mohan [reported](https://x.com/_mohansolo/status/2125641696377712968) that caching and harness optimizations had increased effective Neon usage under the subscription by nearly 75% over five days.

Anthropic has [similar rules](https://code.claude.com/docs/en/legal-and-compliance?) for Claude Code. Third-party platforms operating under Anthropic’s commercial terms can run the unmodified Claude Code binary and let users authenticate with their own subscriptions but cannot [handle those credentials on users’ behalf](https://thenewstack.io/anthropic-agent-sdk-confusion/).

The post [Google tried to wall off its coding agent, Antigravity. Developers had other plans.](https://thenewstack.io/google-antigravity-orchestration-terms/) appeared first on [The New Stack](https://thenewstack.io).