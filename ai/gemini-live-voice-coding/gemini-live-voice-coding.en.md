Google’s [Gemini Audio Team](https://deepmind.google/models/gemini-audio/) [announced](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) Gemini 4 Live and Gemini 4 Live Translate on Wednesday. The technology is designed to deliver faster, higher-quality, real-time audio with proactive video and live translation across 70+ languages. It also features over [2,000 expressive voices](https://www.youtube.com/watch?v=FL6mI_Br-mc) so that developers can custom-tune aspects such as personality, identity and character in voice apps.

This month’s update follows [Gemini 3.8 Live](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-8-live-gemini-3-8-live-extended-thinking/) and Gemini 3.8 Live Extended Thinking in September, building also on Gemini 3.5 Live Translate, announced in June. The company’s upgrade efforts focus on areas such as parallel reasoning, which allows AI voice models to combine low latency with multi-step reasoning and task execution while maintaining a natural conversation.

According to Google’s [Bo Li](https://www.linkedin.com/in/lxbosky/), principal research scientist and member of technical staff, and [Evan Crew](https://www.linkedin.com/in/evan-crew-406374b6/), writing on behalf of the [Gemini Audio Team](https://deepmind.google/models/gemini-audio/), both models are rolling out in Google AI Studio and the Gemini Live API.

## Developers will now talk, not just code

If this all sounds like good news for users who enjoy speech functionality, it probably is. But really, the game-changing element here (arguably) is developers moving one step closer to being able to talk, not just keyboard-code their way down on the command line.

Specifically, [Antigravity](https://antigravity.google/?gclsrc=aw.ds&gad_source=1&gad_campaignid=24305882096&gbraid=0AAAABE0JD36yMuwigShoLk0ola6vBfqXU&gclid=Cj0KCQiAw8TYBhCLARIsAORGCx7LfZHO0ByFOyJaVoCljj1r-SdigdspKssjiQXY9DEpVnzzhu0jXx0aAvAnEALw_wcB) (Google’s agentic development platform) now lets developers talk directly to coding agents to plan code changes, initiate multi-file tasks and debug software hands-free.

“[In Antigravity](https://thenewstack.io/google-antigravity-orchestration-terms/), Gemini 4 Live powers native voice mode across the desktop app and CLI,” blogged Li and Crew. “This allows developers to brainstorm ideas, kick off multi-file tasks, and debug issues entirely hands-free. Because conversation stays responsive while agents work in the background, you can hear live progress updates, interrupt mid-task to steer, and verbally approve routine steps.”

High-impact actions, meanwhile, still require a click. Developers should also note that they add the same real-time voice layer to their own agents with the Gemini Live API.

Further, software engineers can also now adjust their app’s “thinking levels” to match the situation, keeping responses faster for simple turns and turning up thinking levels for harder tasks. When a request requires multi-step tool calls behind the scenes, the model acknowledges the user right away and keeps the conversation moving more naturally while completing the work in parallel.

Google has said that this Gemini 4 generation of services is more than 3x faster than the Gemini 3.8 Live family, with initial latency down to 0.39 seconds (from over a second in the previous generation).

> “Once you are describing a feature out loud, your agent is the one picking the packages that go into your build, so decide what it is allowed to pull in before you open your mouth, because no one stops mid-sentence to read a lockfile.”

## Talking to the codebase is coming next

CEO at open source software [supply chain management](https://thenewstack.io/9-supply-chain-security-best-practices/) company [ActiveState](https://www.activestate.com/), [Abby Kearns](https://www.linkedin.com/in/abbykearns/), tells *The New Stack* that software engineers talking to their codebase is where software development is heading.

“Gemini 4 Live, answering with initial latency at 0.39 seconds while it runs tool calls in the background, is making that a reality,” Kearns says. “But I have watched enough platform shifts, from virtualization to cloud-native, to know the speed always shows up before the controls do, which is why guardrails matter more now than ever. Once you are describing a feature out loud, your agent is the one picking the packages that go into your build, so decide what it is allowed to pull in before you open your mouth, because no one stops mid-sentence to read a [lockfile](https://pydevtools.com/handbook/explanation/what-is-a-lock-file/).”

## Custom voice replication & automatic echo reduction

Gemini 4 Live also adds custom voice replication and proactive video for developers, and real-time visual responses. Gemini 4 Live Translate cuts initial live translation start time nearly in half across more than 70 languages; it also features [automatic echo reduction](https://workspace.google.com/resources/echo-cancellation/) for clearer playback on speakers and wearables.

Li and Crew note that the models are “coming soon” to [Gemini for Business](https://cloud.google.com/gemini-enterprise/resources?utm_source=google&utm_medium=cpc&utm_campaign=1713762-Gemini_Enterprise-DR-NA-US-en-Google-BKWS-EXA-na&utm_content=c-Hybrid+%7C+BKWS+-+MIX+%7C+Txt_Gemini+Enterprise-189528400785&utm_term=gemini%20for%20business&uj=na&gclsrc=aw.ds&gad_source=1&gad_campaignid=23370621055&gclid=Cj0KCQiAw8TYBhCLARIsAORGCx6kkgYDmckUbDm46PQ_mRTvfDzxVtxzfnj4fx92q7Cc5EYTeoG-jQkaAl37EALw_wcB) and the company’s newly announced intelligent eyewear with Gemini built in. Gemini 4 Live is already available in Antigravity and the [Gemini app](https://play.google.com/store/apps/details?id=com.google.android.apps.bard&hl=en_US), and is rolling out in Search with differing user v.s developer preview availability conditions.

## Glanceable visual responses alongside audio responses

In updates featured in Search Live confirmed to be “rolling out over the coming weeks”, Google has said that Gemini 4 Live brings multimodal output to voice conversations. This update will provide what Li and Crew describe as “glanceable visual responses” generated in real time alongside the audio response.

“The on-screen text and visuals are tailored based on the user’s question so they can quickly reference helpful information, like product comparisons, local results, or step-by-step instructions, while continuing their back-and-forth conversation and exploring helpful links to the web,” blogged the Google engineering duo.

All of this means that users (meaning users, and developers) can ask questions out loud with Search Live and get a real-time audio response paired with visual responses on screen.

> “Voice opens up a whole new playground for developers, particularly those focused on building AI agents.”

## Users are less forgiving of AI voice than apps

CEO of real-time data for application and agent specialist company [Redis](https://redis.io/), [Rowan Trollope](https://redis.io/company/team/rowan-trollope/), tells *The New Stack* that Gemini 4 Live and Gemini 4 Live Translate represent “solid work by Google” and that “voice opens up a whole new playground for developers, particularly those focused on building AI agents” today.

“But building an agent that can carry on a live conversation, respond to interruptions, pull in information from a dozen different systems and actually get things done without an awkward pause is a seriously hard engineering problem,” Trollope says. “People (by which I mean users) are far less forgiving of delays and mistakes in an AI voice conversation than they are when interacting with a traditional application.”

Trollope advises developers to “rethink how they design, build and test software” for an environment where users can change their instructions halfway through a task. He thinks some of the most interesting software engineering innovations over the next few years will come from solving precisely these kinds of high-dynamism problems.

## The 3 factors important in live translation

In terms of food for thought here, Google also said that great live translation is more than just about speed; it’s about balancing three things at once: getting the words right, sounding natural, and keeping pace as someone speaks.

“Achieving this in real time is a difficult technical challenge that usually forces a tradeoff between speed and quality. To see how leading streaming models handle these tradeoffs, we ran automated benchmarks across 1,500 speech segments spanning 12 language pairs from FLORAS, ACL 60/60, and MCIF,” noted Li and Crew.

Across these benchmarks, the pair blogged to state that Gemini 4 Live Translate “sits on the [pareto frontier](https://en.wikipedia.org/wiki/Pareto_frontier) of translation quality and latency” [among evaluated models](https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-translate-model-evaluation.pdf) – with the fastest start time, natural voice quality, the highest speaker similarity, and consistent voice output.

## Your voice app now has more accents

Developers can browse and select a preset voice in AI Studio – or specify one directly in the API to fit the style and tone of their product.

In the Gemini app, Gemini 4 Live also brings new voices with local accents from the U.S., U.K., India, Indonesia, South Korea, and Brazil. Users can switch voices directly in the Gemini voice picker to converse in a voice that sounds closer to home. The [Gemini Audio Team](https://deepmind.google/models/gemini-audio/) has said that Gemini 4 Live Translate is also upgrading live speech translation across Google Translate and Google Meet.

As we move towards what the company calls “more natural, everyday phrasing” with lower latency and greater accuracy across multilingual environments, the potential for a new wave of global individual and team collaboration may be given the tools it needs to flourish

[AI Engineer
Step by step guide to becoming an AI Engineer in 2026

Introduction
Working With LLMs
Context Engineering
AI Models
Embeddings & Vector Databases
Embedding Models
RAGs
AI Agents
AI Safety and Ethics
Evaluation & Observabiity](https://roadmap.sh/ai-engineer?utm_source=the+new+stack&utm_medium=referral&utm_campaign=roadmap-card&utm_content=gemini-live-voice-coding)

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://cdn.thenewstack.io/media/2026/02/684dae45-cropped-e991646b-06_rpa_inline_01_bridgwater-1-1-300x234-1.jpg)

Adrian Bridgwater is a technology journalist with three decades of press experience. He has an extensive background in communications, starting in print media, newspapers and also television. Primarily working as an analysis writer dedicated to a software application development ‘beat’,...

Read more from Adrian Bridgwater](https://thenewstack.io/author/adrian-bridgwater/)