![](https://cdn.thenewstack.io/media/2026/10/4dcb554b-logan-voss-1dvgprlwus8-unsplash-1024x576.jpg)

On Thursday, Meta made [Muse Realtime Voice](https://research.meta.ai/blog/muse-realtime-voice), the speech-to-speech model behind its [Muse agent](https://ai.meta.com/muse/), available to developers.

Developers can now access Muse Realtime Voice through the Meta Model API, as well as on [LiveKit](https://livekit.com/) and [Pipecat](https://www.pipecat.ai/). While its benchmark performance doesn’t quite match [Google’s Gemini Live 1](https://thenewstack.io/gemini-live-duplex-voice/) model that launched earlier this week, it comes very close, and Meta argues it does so at a lower price.

Meta is a relatively late entrant in this market (at least when it comes to commercial voice API offerings — there have been [other projects](https://ai.meta.com/blog/voicebox-generative-ai-model-speech/) in the past), but people have already talked to its voice model millions of times in the [Muse app](https://thenewstack.io/meta-muse-specialized-models/), Meta says.

### How delegation works

Like [OpenAI’s GPT-Live models](https://thenewstack.io/gpt-live-1-voice-api/), Muse Realtime Voice handles the conversation itself and hands more complex work off to a separate model in the background.

Developers can point it at one of Meta’s Muse language models or at an agent they built themselves. While that work runs, the voice model keeps talking, and Meta says the results only show up once the model takes its next turn, so it doesn’t cut off the user.

The model also does a bit of that thinking of its own, too. According to Meta, that makes it better at reasoning in general, including in other languages, and at adhering to instructions, even when the conversations get long.

### Benchmarks

On Artificial Analysis’ Speech-to-Speech Index, Muse Realtime Voice sits at 87 points, behind Gemini Live Duplex 1 (at medium reasoning effort) at 91 points, as well as Phonic 1.1, Gemini Live 1 and Phonic 1 (all at high reasoning effort), which all score either 90 or 89 points.

Muse Realtime Voice ties [Gemini 4 Live](https://thenewstack.io/gemini-live-voice-coding/), which Google launched about two weeks ago, on that index. On τ-Voice 2.0, which tests how well voice agents handle customer support tasks for airlines, retailers and telecom companies, it scores 83.8 percent, just behind Duplex 1 at 84.7 percent and Gemini Live 1 at 86.9 percent.

### Audio only, not full duplex

It’s worth noting that Muse Realtime Voice is not a full duplex model, making it more similar to Gemini Live 1 than to Google’s Live Duplex 1, which can listen and talk at the same time, allowing them to react very quickly.

Instead, with Muse Realtime Voice, developers can choose how long the model waits for a pause before it answers (while finding the trade-off between giving users enough time to finish a thought and making it seem like the model reacts to slowly).

Muse Realtime Voice also only handles audio, so unlike both of Google’s new models, it can’t watch a user’s camera or screen.

As for how the model sounds, Meta says it will offer more than 200 voices (which is still a bit low compared to the more than 2,000 Google supports). The model was trained on more than 70 languages, but for now, Meta only recommends the 11 it has tested most heavily.

## Pricing

On Meta’s API, the voice model will cost $0.02 per minute, with the reasoning cost charged separately (as is typical for these models). Google’s Gemini Live 1 model, which compares most directly to Muse Realtime Voice, costs up to $0.023 per minute. That’s not a huge difference, but one that will add up over time.

Google bills Gemini Live 1 separately for the audio a user sends ($0.005 per minute) and the audio the model generates ($0.018 per minute), so $0.023 is the most a minute can cost.

OpenAI charges $0.05 per minute for its GPT-Live models.

Since the voice model’s own cost is also only part of the overall cost, it’s worth noting that Meta’s benchmarks used its smaller Ember model as the backend, which is significantly cheaper than what Google, for example, is charging for its model’s reasoning tokens ($0.10 vs. $0.75 per million input tokens).

[Ember 1.0](https://thenewstack.io/meta-muse-ember-launch/), the version Meta used for its benchmarks, costs $0.10 per million input tokens and $0.50 per million output tokens, and Meta has since [cut that to $0.07 and $0.35](https://thenewstack.io/muse-ember-price-cut/) with Ember 1.1.

Google charges $0.75 and $4.50 per million tokens for Live 1’s text tokens, and $1.50 and $7.50 for the thinking tokens Duplex 1 uses.

In Artificial Analysis’ testing, the Ember backend added about $0.21 per hour to the $1.20 per hour the voice model itself costs. Developers who need more reasoning power can swap in [Muse Spark](https://thenewstack.io/muse-spark-1-3-gemini/), Meta’s larger model, at $1.25 and $4.25 per million tokens.

The post [Meta makes the voice model that powers Muse available to developers](https://thenewstack.io/meta-muse-realtime-voice/) appeared first on [The New Stack](https://thenewstack.io).