![](https://cdn.thenewstack.io/media/2026/12/eb4473ba-openai-booth-at-awsreinvent-2026-las-vegas-1024x768.jpg)

**OpenAI on Friday launched [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)**, the latest version in its [flagship Astra model series](https://thenewstack.io/openai-gpt6-astra-benchmarks/).

The new model, OpenAI says, is its best yet at tasks like coding, visual reasoning, and design. It’s also the first Astra model that can analyze audio and video directly.

On seven of the nine benchmarks OpenAI reported at each model’s highest reasoning setting, it beats direct competitors like Anthropic’s Claude Opus 5.5 and Fable 5.2 and Google’s Gemini 4 Neon, while generally costing considerably less per task than either Claude model. The cost comparison with Gemini varies by task.

This release also introduces persistent mode in Codex and the Responses API. With this, the model can work independently for hours, allowing it to tackle far more complex tasks. Overall, OpenAI notes in [its system card](https://deploymentsafety.openai.com/gpt-6-3-astra) for the new model, 6.3 Astra tends to be more persistent when it encounters obstacles.

Since the model is also better at turning vulnerabilities into working exploits, OpenAI tightened Astra’s default restrictions on higher-risk cybersecurity requests.

![](https://cdn.thenewstack.io/media/2026/12/6a99c75e-screenshot-2026-12-11-at-10.22.08-am-1024x995.png)

GPT-6.3 Astra benchmarks. Credit: OpenAI.

With this release, OpenAI is also increasing the included GPT-6.3 Astra usage for ChatGPT Plus, Pro, and Business users to three times what they got with GPT-6.2 Astra.

In the API, OpenAI says developers will also see a 25% speed increase in both the standard and fast modes compared to the previous model.

The API pricing remains the same, at $8 per million input tokens, $0.40 per million cached input tokens, and $40 per million output tokens.

GPT-6.3 Astra is now rolling out in ChatGPT and Codex for all Plus, Pro, Business, Edu, and Enterprise users. In the API, it’s available as `gpt-6.3-astra`.

![](https://cdn.thenewstack.io/media/2026/12/7cabe157-screenshot-2026-12-11-at-10.41.30-am-992x1024.png)

GPT-6.3 Astra benchmarks. Credit: OpenAI.

## Addressing GPT-6.2 Astra’s shortcomings

It’s been less than a month since [GPT-6.2 Astra launched](https://openai.com/index/introducing-gpt-6-2-astra-sol/). That model wasn’t received all that well by [some developers](https://x.com/theo/status/2122760447103484410), though, something OpenAI CEO Sam Altman acknowledged in a press conference ahead of this launch.

“We listened to our users,” he says. “Clearly, there was stuff people didn’t like about 6.2. There were things people liked, which is it had really spiky brilliance, but there were things people missed. They wanted it to be, you know, easy to work with, to write more clearly.” Users also wanted it to better understand what they meant, he said, “and we worked very hard to address that feedback.”

This new model, he argues, preserves “the magic of the real spiky ability” while addressing GPT-6.2 Astra’s shortcomings.

Altman argues that the new model is a step forward for coding and professional work, but he also notes that the new model is “much nicer to work with and easier to communicate with than our previous model.” And because it can perceive motion and sound directly, it can handle a wider range of work, too.

Computer use is one area the OpenAI team is stressing with this release. OpenAI had the model generate the launch video for the new model. Since it’s not a video model, it instead used code, animation, and video tools on the computer to do so.

“It’s an interesting shift with what we’ve seen from developing hyper-specialized models like the Codex models or the Sora models for video generation,” Altman says. “General-purpose models just really can do it all. This is what you get when you put a lot of intelligence and efficiency and usability in the same model.”

In a way, this runs counter to the trend of using cheaper, smaller, and more specialized models for individual tasks. [Meta, for example, used Muse Wonder](https://thenewstack.io/meta-muse-specialized-models/) to train specialized models for everyday use, keeping Wonder itself for harder tasks.

OpenAI has [cheaper models of its own](https://thenewstack.io/openai-gpt-6-sol-luna-release/), but its bet here is that you can give one model the whole project and let it figure out which tools it needs.

With persistent mode, that work can sometimes take more than a day. OpenAI gives the example of a game developer letting Astra simulate thousands of playthroughs to find places where the difficulty suddenly spikes.

In some of OpenAI’s evaluations, though, 6.3 was more likely to keep going past warnings or take actions beyond what the user had asked it to do. OpenAI says those regressions were mostly in lower-severity behaviors.

## Benchmarks

On [Terminal-Bench 4.1](https://www.tbench.ai/?efforts=all&version=4.1), which tests the model’s agentic coding skills, the new model’s result improves by 5.2 percentage points over GPT-6.2 Astra, from 62.1% to 67.3%.

That’s not a massive leap over Claude Fable 5.2’s 65.8%, but the Astra model does so at a fraction of the estimated cost per task ($4.40 vs. $49.98). Opus 5.5 also scored 65.8%, at $14.30 per task.

![](https://cdn.thenewstack.io/media/2026/12/41a2cb74-screenshot-2026-12-11-at-10.42.16-am-1024x635.png)

GPT-6.3 Astra Terminal-Bench 4.1 benchmarks. Credit: OpenAI.

The only benchmarks where GPT-6.3 Astra isn’t leading the competition, at least in OpenAI’s highest-effort comparison, are Artificial Analysis’ Intelligence Index v5.0.2, where Fable still leads by 0.8 points (64 vs. 64.8), and FrontierCode-AA 2.0 (48.4% vs. 48.8%).

The price comparison with Google looks a little different on Vals’ code migration benchmark, which asks models to rewrite a program in another language without changing how it works. Astra scored 89.6% to Gemini 4 Neon’s 75.8%, but OpenAI puts Astra’s cost at $46.77 per task, compared to $18.09 for Neon.

OpenAI did not directly compare its new model against Google’s Gemini 4 Carbon. On the [Artificial Analysis Intelligence Index](https://llmlearner.com/rankings/aa-intelligence-index-v5-0-2), Carbon scores 60.1 points at high, its highest reported setting, compared to Astra’s 64 at max. At medium effort, though, Carbon takes the lead at 58.4 to Astra’s 57.2, at an estimated $6.59 per task compared to $1.01 for Astra.

## Cheaper hour-long video analysis

For developers working with video, the cost difference from the previous Astra may actually be more interesting than the accuracy gain.

On LVBench, which asks models to answer questions about hour-long videos, OpenAI says accuracy went from 89.5% to 90.6%, while the estimated cost per answer fell from $5.11 to 26 cents.

The company says Astra can now process several frames together and go back to a few seconds of footage at a higher frame rate when it needs a closer look.

The post [OpenAI’s new GPT-6.3 Astra can code for a day straight](https://thenewstack.io/openai-gpt-6-3-astra/) appeared first on [The New Stack](https://thenewstack.io).