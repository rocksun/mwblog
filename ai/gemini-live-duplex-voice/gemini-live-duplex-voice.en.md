![](https://cdn.thenewstack.io/media/2026/10/30d2e7d0-google_logo-1024x768.jpg)

Google on Wednesday [launched](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) [Gemini Live 1](http://ai.studio/live-1) and [Gemini Live Duplex 1](https://aistudio.google.com/live?model=gemini-live-duplex-1), two new AI models for powering real-time voice agents.

Both models are based on Gemini 4 Live, which Google launched two weeks ago, and while they both focus on low-latency audio conversations, they are also meant for very different use cases.

Gemini Live 1, Google says, is meant for use cases where developers need a “production-grade real-time dialogue model.”

It can handle more than 70 languages and features over 2,000 different voices, and compared to Google’s previous model, it is better at handling multilingual task completions and multi-step tool calls.

## Full duplex

But while the Live 1 model can use a user’s camera or see their screen (when granted access), the Live Duplex 1 model pushes this further, getting much closer to human-like interactions with these agents.

![](https://cdn.thenewstack.io/media/2026/12/5deb6530-screenshot-2026-12-16-at-1.59.25-pm-1024x633.png)

Gemini Live 1 and Live Duplex 1 benchmarks. Credit: Google.

As a full-duplex model, Duplex 1 can listen and talk at the same time, but also concurrently see what a user is showing it through a camera or on a screen. The duplex model has been optimized for English and also supports over 2,000 voices.

For Live Duplex 1, all incoming audio and video feeds are combined into a single stream the model can watch and react to. The model’s own speech is part of that stream, too, so it doesn’t have to stop watching or listening while it talks. Google says that also lets it handle interruptions and offer the small listening cues people use to show they’re following along.

![](https://cdn.thenewstack.io/media/2026/12/c6500125-screenshot-2026-12-16-at-2.03.37-pm-1024x633.png)

Gemini Live 1 and Live Duplex 1 benchmarks. Credit: Google.

Google says Duplex 1 now ranks first on Artificial Analysis’ Speech-to-Speech Index, with Live 1 in third place, and that it leads Full-Duplex-Bench v1.5 with an average score of 88.4 percent. Google also introduced a benchmark of its own for real-time audio-visual models, which it calls LiveAV-Bench.

## Remember Google’s Project Astra?

Back in 2024, Google first showed off [Project Astra](https://youtu.be/NVwUMyYuLtw?t=191), a demo of a user talking to the model while also giving it access to the camera to see what the user is seeing. With Gemini Live, we’ve now seen a few iterations of this idea, but Duplex 1 feels like the first version that will allow users to hold a conversation the way the original demo promised.

## Availability

The new models are live in Google’s AI Studio right now, which also means you can give Duplex 1 a test there if you allow it to watch your camera or screen. In the short tests we have done here at The New Stack, this definitely feels like some of the most natural conversations we’ve had with agents.

Developers can access the Duplex 1 model through the Live Interactions API, while using WebRTC and WebSocket to power its real-time video and audio connections. Through that API, Duplex 1 also supports asynchronous tool calling and grounding with Google Search.

Google is also rolling Live 1 out to the Gemini app on mobile, while Duplex 1 is only available to developers for now.

Developers who don’t want to build on Google’s API directly can also use platforms like LiveKit, Pipecat, Agora, and Vercel, which Google says can integrate with the Gemini Live API. And with more than 2,000 voices to choose from, Google notes that every audio stream these models generate carries its inaudible SynthID watermark.

## Pricing

The cost can add up, though, at $0.105 per minute for streams that combine audio and video (at $0.09 for audio and $0.015 for the additional video at 1 frame per second). That doesn’t include the model’s reasoning tokens, though, which are billed at $1.50 per million input tokens and $7.50 per million output tokens.

There is a [free tier](https://aistudio.google.com/docs/rate-limits#gemini-live-duplex-1), but it’s limited to 5 requests per day and a single active session.

The Gemini Live 1 model is available in the Gemini API, also with a limited free tier but a [different pricing structure](https://aistudio.google.com/docs/pricing#gemini-live-1).

Live 1’s free tier is a bit more generous, with 20 requests per day and up to five concurrent sessions.

Where Duplex 1 is billed for every minute a session is open, Google charges Live 1 users $0.005 per minute for the audio they send and $0.018 per minute for the audio the model generates, the same audio rates it charges for Gemini 4 Live. Even a minute billed in both directions comes to about $0.023, or roughly a quarter of what Duplex 1 costs for audio alone.

Video is where Live 1 gets more expensive than its predecessor. Google charges $0.015 per minute for video input at 1 frame per second, compared to $0.002 per minute for Gemini 4 Live.

Google’s documentation stresses that Duplex 1 isn’t intended for always-on applications, though Google will make some allowances for apps where the user may be quiet for a bit. The pricing page mentions a $0.02 per minute cost while the model is standing by, but for now, that’s still marked as “coming soon.”

Until then, it seems, an idle session costs as much as an active one.

Developers who want to run Duplex 1 at scale will also run into its session caps. Even on Google’s highest-paid tier, the model is limited to 50 concurrent sessions, compared to 1,000 for Live 1.

## Catching up to OpenAI

With Duplex 1, Google now has an answer to OpenAI’s GPT-Live models, which were built around full-duplex conversations from the start. OpenAI added the latest of those, GPT-Live-1.1, to its API on Nov. 19.

The two companies take different approaches, though. OpenAI’s voice model handles the conversation itself and hands the reasoning and tool calls off to a separate backend model. Google keeps the thinking inside the Live model, which is why those thinking tokens show up on the Duplex 1 bill.

Google also has the lead on video here, since Duplex 1 can keep an eye on a camera feed or a screen while it’s talking. But at about four times the price of Live 1 and with English as its main focus, Duplex 1 is likely the model developers will experiment with for now, while Live 1 is the one that will end up in production.

The post [Google’s Gemini Live Duplex 1 can listen, watch, and talk at the same time](https://thenewstack.io/gemini-live-duplex-voice/) appeared first on [The New Stack](https://thenewstack.io).