![](https://cdn.thenewstack.io/media/2026/12/f91967cc-anthropic-claude-logo-booth-at-awsreinvent-2026-las-vegas-scaled-e1796869340626-1024x614.jpg)

**Anthropic launched [Claude Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) on Monday**, the latest versions of its mainstream models. The company describes them as “smarter models for everyday coding and professional work.”

It’s unlikely Anthropic would have released these models if they weren’t leading the majority of benchmarks, so it’s no surprise that these new models top the recent releases from OpenAI and Google. What is surprising, though, is by how much.

On the AA Intelligence Index (v5.1), Opus 5.6 scores 65 — the highest score of any model so far — and Sonnet 5.6 scores 59, the same as [Gemini 4 Neon](https://thenewstack.io/gemini-neon-antigravity-harness/) in its xhigh reasoning mode. By comparison, Anthropic’s [Fable 5.2](https://thenewstack.io/anthropic-fable-coding-upgrade/), which is still the most recent Fable release, scores 62 with its max reasoning mode enabled. And Opus 5.6 (and even occasionally Sonnet 5.6) now beats Fable 5.2 on virtually all major benchmarks.

![](https://cdn.thenewstack.io/media/2026/12/e32a94dc-benchmarks-claude-opus-5.6-and-sonnet-5.6-1024x576.png)

Anthropic Claude Opus 5.6 and Sonnet 5.6 benchmarks. Credit: Anthropic.

The main wrinkle here is GPT-Ada, which OpenAI is only making available to a select group of organizations at this point. That model looks to be a major step up from [GPT-6.3 Astra](https://thenewstack.io/openai-gpt-6-3-astra/), but so far, we don’t have the right benchmarks to compare it to the new Anthropic models.

## 3D Builds

In addition to the new models, Anthropic is also launching Claude 3D Builds, a new type of artifact for designing 3D objects that users can refine and then export to a 3D printer, for example.

It’s available in beta on the Pro, Max, and Ultra plans, and we’ll have more on it in a separate post.

## Pricing

Pricing for the new models remains the same as before, at $4 per million input tokens and $20 per million output tokens for Opus 5.6 and $2/$10 per million input/output tokens for Sonnet 5.6.

If you’re on a Pro, Max, Ultra, Team, or seat-based Enterprise plan, Anthropic is also doubling your usage quota from now until January 3 at 4pm PT, and offering a free banked reset you can use before December 24 at 11:59pm PT.

## What about Fable 5.2?

With recent releases, Anthropic always noted that it still [recommended Fable for the most complex work](https://thenewstack.io/anthropic-fable-opus-cost/). With this release, that’s not the case anymore.

As Anthropic tells *The New Stack*, the company does expect that most users will find Opus 5.6 to be the better — and less expensive — model for coding and professional work, but the company also argues that Fable 5.2 continues to do very well when it comes to open-ended work (a skill the benchmarks aren’t likely to capture).

## Opus 5.6

Based on the benchmarks, Opus 5.6 is indeed Anthropic’s best coding model to date. It scores 57.6% on FrontierCode 2.0 Main and 73% on Terminal-Bench 4.1, both of which test the model’s agentic coding abilities. GPT-6.3 Astra scores 44.1% and 67.3%, respectively.

This lead holds across most benchmarks, but the one exception here is Zapier’s [AutomationBench 1.5](https://zapier.com/blog/introducing-automationbench-1-5/). Gemini 4 Neon took the top spot there by a large margin when Zapier released the new version earlier this month (at 71%), and no other model has yet come close. Opus 5.6 is the second-best model on that benchmark, at 63%.

[Opus 5.5](https://thenewstack.io/claude-opus-5-5-release/) only scored 27% on AutomationBench, so even though Neon keeps its lead, the new model more than doubles its predecessor’s result.

Outside of coding, Opus 5.6 also leads on Harvey’s legal benchmark, with an Elo score of 2219 (Astra sits at 1996 and Neon at 1719), and on HealthBench Professional, where its 76.7% puts it just ahead of Neon’s 75.1%. On Terminal-Bench-Science, though, Opus 5.6 and Astra are essentially tied at 79.3% and 78.9%.

Anthropic also says Opus 5.6 is a lot better at building simulations and visualizations. [Unity](https://unity.com/), one of the early testers, used the model to build a real-time demo of its Montreal office and says, “The buildings’ interiors match their exteriors nearly down to the last brick.”

## Sonnet 5.6

Sonnet 5.6 costs half as much per token as Opus and is now the default model on Claude’s Free plan. Anthropic says it’s also more dependable for repetitive, high-volume jobs like working through inboxes and spreadsheets.

On the coding benchmarks, Sonnet 5.6 scores 52.1% on FrontierCode 2.0 and 67.9% on Terminal-Bench 4.1. That puts it ahead of both GPT-6.3 Astra (44.1% and 67.3%) and Gemini 4 Neon (46.2% and 65.2%), though the lead over Astra on Terminal-Bench is only 0.6 percentage points.

> Sonnet 5.6 even outscores Fable 5.2 on both of those coding benchmarks (Fable sits at 49.1% and 65.8%), though it still trails Anthropic’s flagship by three points on the AA Intelligence Index.

Anthropic says Sonnet 5.6 also beats both Opus 5.5 and Astra on legal work, healthcare, and business workflows. On AutomationBench, it scores 50%, compared to Astra’s 45%. Google’s [Gemini Helium](https://thenewstack.io/google-gemini-helium-model/), which launched last week and costs less than Sonnet, scores 52% there, however.

At 59, Sonnet 5.6 also scores four points higher on the AA Intelligence Index than Opus 5.5, which was Anthropic’s top Opus model until today.

Astra still beats Sonnet 5.6 on that index (61 to 59), as well as on Terminal-Bench-Science (78.9% to 74.9%) and RoboDojo’s robotics test (75.5% to 59.6%).

## Safeguards

This is Anthropic, so the company also unsurprisingly focuses on AI safety with this release, and both models, the company says, ship with stronger safeguards than their predecessors. In addition to the existing biology and cybersecurity protections, Anthropic is now adding new ones for cryptanalysis, harmful images, and, for Opus 5.6 only, [LLM pretraining research](https://www.anthropic.com/news/expanding-safeguards-ai-research), something it pre-announced and has already received quite a bit of [criticism for](https://news.ycombinator.com/item?id=50984048).

[As has been standard for Anthropic](https://thenewstack.io/claude-sonnet-cyber-safeguards/), when one of these safeguards triggers, Claude will typically switch to a less capable model. In the case of images, though, it will decline the request.

Anthropic says that in its testing, the cybersecurity and biology safeguards each affected fewer than 0.5% of sessions, and the others fewer than 0.1%.

The company says that it’s starting out cautious and that some harmless requests will get blocked, but it plans to narrow the safeguards over time.

Security teams and life sciences organizations can also apply to Anthropic’s [verification programs](https://thenewstack.io/anthropic-cyber-access-tiers/) to see fewer blocks.

![](https://cdn.thenewstack.io/media/2026/12/3cbdf3e3-opus-sonnet-5.6-safeguards-1024x949.png)

Opus 5.6 and Sonnet 5.6 safeguards. Credit: Anthropic.

The post [Anthropic’s new Claude Opus 5.6 beats Fable 5.2, with Sonnet 5.6 close behind](https://thenewstack.io/anthropic-opus-sonnet-5-6/) appeared first on [The New Stack](https://thenewstack.io).