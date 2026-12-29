![](https://cdn.thenewstack.io/media/2026/12/8d6e26c8-gemini-helium-1024x569.png)

Google on Friday [launched Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/), a new mid-tier model built for coding agents and other high-volume work.

For most use cases, its pricing and capabilities make it a smarter replacement for Gemini Hydrogen, a model the company only [released five weeks ago](https://thenewstack.io/gemini-4-hydrogen-orchestrator/).

While Hydrogen will remain available in the API, Helium will replace it in the Gemini App and will also be available in the Google Search AI mode for Google AI Pro and Ultra subscribers.

Looking at the pricing, it’s clear that Google considers this a Hydrogen replacement, though. Helium costs [$1.50 per million input tokens](https://aistudio.google.com/docs/models/gemini-helium#pricing) and $7.50 per million output tokens, the same as Hydrogen. It also keeps Hydrogen’s 1 million-token context window.

Even at the same price, though, Google’s pitch is that developers will still pay less because the new model gets the same work done with fewer tokens.

At its default thinking setting, the company says, Helium matches Hydrogen’s best intelligence score with more than 40% fewer output tokens. In Google’s own tests, Helium also brought the estimated cost of using it for coding down by 20% to 30% at its medium thinking level.

## Where Helium fits in Google’s lineup

As with most smaller models, Google is positioning it for use as a sub-agent, with a larger model like [Gemini Neon](https://thenewstack.io/gemini-neon-antigravity-harness/) handling the planning and a fleet of Helium sub-agents handling the execution.

A Google spokesperson tells *The New Stack*, “For most use cases, we expect Gemini Helium to be the better option from both a quality and cost perspective.”

One feature worth noting that is new is that Helium is bringing back a “minimal” thinking level. That’s something developers asked for, Google says, and it’s meant for jobs like routing and labeling, where latency can often matter more than depth — and where a lot of teams still run Google’s older Flash models.

## How it compares

Against Hydrogen, Google’s own numbers show gains pretty much across the board.

On Arena’s WebDev leaderboard for coding, Helium scores 1,755 to Hydrogen’s 1,699. On GraphWalks, which tests how well a model reasons over very long contexts, it goes from 58.5% to 86.8%. And in Google’s internal coding tests, developers canceled or reverted Helium’s edits 40% less often.

But this is also a very competitive model tier. OpenAI’s [GPT-6.2 Sol](https://thenewstack.io/gpt-6-2-sol-vs-claude-opus-5-5/) and Anthropic’s [Claude Sonnet 5.5](https://thenewstack.io/claude-sonnet-cyber-safeguards/) both list at $2 per million input tokens and $10 per million output tokens, so Google undercuts both by 25%. Unsurprisingly, all three companies now pitch this tier the same way, as the default workhorse that sits under a more expensive model.

Google says Helium leads its class on the Artificial Analysis Intelligence Index with a score of 55, up from 50 for Hydrogen. It also says the model matches larger rivals on Arena’s Agent Arena Index at about half the median cost per task.

At this price, the Chinese labs aren’t beating Google yet either. Moonshot AI’s [Kimi K3.1 Pro](https://thenewstack.io/trace-act-chinese-open-weight/), a top-scoring Chinese model on the Artificial Analysis index and the best open-weight one, scores 47 and lists at $2 and $10. Alibaba’s Qwen4-Max and Zhipu’s GLM-5.4 are priced close to Helium on input and score 43 and 42.

Helium is rolling out now in the Gemini API, Google AI Studio, Antigravity, and Gemini for Business.

Now if only Google would explain how it chooses these model names…

The post [Google’s Gemini Helium arrives 5 weeks after Hydrogen: same price, better benchmarks, fewer tokens](https://thenewstack.io/google-gemini-helium-model/) appeared first on [The New Stack](https://thenewstack.io).