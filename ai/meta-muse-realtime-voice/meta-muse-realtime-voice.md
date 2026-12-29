<!--
title: Meta正式向开发者开放Muse实时语音模型
cover: https://cdn.thenewstack.io/media/2026/10/4dcb554b-logan-voss-1dvgprlwus8-unsplash-1024x576.jpg
summary: Meta面向开发者推出了Muse实时语音模型及API，性能逼近谷歌Gemini Live，但在价格上更具优势，且支持灵活的任务委托与多语言处理。
-->

Meta面向开发者推出了Muse实时语音模型及API，性能逼近谷歌Gemini Live，但在价格上更具优势，且支持灵活的任务委托与多语言处理。

> 译自：[Pricing](https://thenewstack.io/meta-muse-realtime-voice/)
> 
> 作者：Frederic Lardinois

周四，Meta 向开发者推出了 [Muse Realtime Voice](https://research.meta.ai/blog/muse-realtime-voice)，这是其 [Muse 智能体](https://ai.meta.com/muse/)背后的语音到语音模型。

开发者现在可以通过 Meta Model API 以及 [LiveKit](https://livekit.com/) 和 [Pipecat](https://www.pipecat.ai/) 访问 Muse Realtime Voice。虽然其基准测试性能比本周早些时候发布的 [Google’s Gemini Live 1](https://thenewstack.io/gemini-live-duplex-voice/) 模型稍逊一筹，但已经非常接近，并且 Meta 称其价格更低。

Meta 是这个市场的相对后来者（至少在商业语音 API 领域是这样——过去曾有[其他项目](https://ai.meta.com/blog/voicebox-generative-ai-model-speech/)），但 Meta 表示，人们已经在 [Muse app](https://thenewstack.io/meta-muse-specialized-models/) 中与它的语音模型进行了数百万次的对话。

### 任务委托是如何运作的

与 [OpenAI’s GPT-Live models](https://thenewstack.io/gpt-live-1-voice-api/) 类似，Muse Realtime Voice 负责处理对话本身，并将更复杂的工作交由后台的独立模型处理。

开发者可以将其指向 Meta 的 Muse 语言模型之一，或者他们自己构建的智能体。当该工作运行时，语音模型会继续对话，Meta 表示，结果只有在模型轮到下一次发言时才会显示，因此它不会打断用户。

该模型自己也会进行一些思考。Meta 表示，这使其在整体推理能力上表现更好，包括在其他语言中，以及在长时间对话中也能更好地遵循指令。

### 基准测试

在 Artificial Analysis 的语音到语音指数（Speech-to-Speech Index）上，Muse Realtime Voice 获得 87 分，落后于 Gemini Live Duplex 1（中等推理能力）的 91 分，以及 Phonic 1.1、Gemini Live 1 和 Phonic 1（均具有高推理能力，得分均为 90 或 89 分）。

Muse Realtime Voice 与 Google 大约两周前推出的 [Gemini 4 Live](https://thenewstack.io/gemini-live-voice-coding/) 在该指数上持平。在测试语音智能体处理航空公司、零售商和电信公司客服任务能力的 τ-Voice 2.0 上，它获得了 83.8% 的分数，仅落后于 Duplex 1 的 84.7% 和 Gemini Live 1 的 86.9%。

### 仅限音频，并非全双工

值得注意的是，Muse Realtime Voice 不是一个全双工模型，这使它更类似于 Gemini Live 1，而不是 Google 的 Live Duplex 1，后者可以同时聆听和交谈，从而能够做出非常快速的反应。

相反，使用 Muse Realtime Voice，开发者可以选择模型在回答之前等待多长时间的暂停（同时在给用户足够的时间完成一个想法与让模型看起来反应太慢之间寻找平衡）。

Muse Realtime Voice 也仅处理音频，因此与 Google 的两款新模型不同，它无法观察用户的摄像头或屏幕。

至于该模型的声音听起来如何，Meta 表示它将提供 200 多种声音（与 Google 支持的 2,000 多种相比仍然有点少）。该模型在 70 多种语言上进行了训练，但目前 Meta 仅推荐其测试最多的 11 种语言。

## 定价

在 Meta 的 API 上，该语音模型的费用为每分钟 0.02 美元，推理成本另行计费（这对于此类模型来说是典型的）。与 Muse Realtime Voice 对比最直接的 Google Gemini Live 1 模型的费用高达每分钟 0.023 美元。这不是一个巨大的差异，但随着时间的推移会积少成多。

Google 对用户发送的音频（每分钟 0.005 美元）和模型生成的音频（每分钟 0.018 美元）分别对 Gemini Live 1 进行计费，因此 0.023 美元是一分钟可能花费的最高费用。

OpenAI 对其 GPT-Live 模型收取每分钟 0.05 美元的费用。

由于语音模型本身的成本也只是总成本的一部分，因此值得注意的是，Meta 的基准测试在其后端使用了较小的 Ember 模型，这比 Google 等为其模型的 reasoning Token 收取的费用要便宜得多（每百万输入 Token 0.10 美元对 0.75 美元）。

Meta 用于基准测试的版本 [Ember 1.0](https://thenewstack.io/meta-muse-ember-launch/) 的价格为每百万输入 Token 0.10 美元和每百万输出 Token 0.50 美元，此后 Meta 在 Ember 1.1 中[将其降至 0.07 美元和 0.35 美元](https://thenewstack.io/muse-ember-price-cut/)。

Google 针对 Live 1 的文本 Token 收取每百万 Token 0.75 美元和 4.50 美元的费用，对 Duplex 1 使用的思考 Token 收取 1.50 美元和 7.50 美元的费用。

在 Artificial Analysis 的测试中，Ember 后端为语音模型本身每小时 1.20 美元的成本增加了约 0.21 美元/小时。需要更多推理能力的开发者可以换用 Meta 更大的模型 [Muse Spark](https://thenewstack.io/muse-spark-1-3-gemini/)，其价格为每百万 Token 1.25 美元和 4.25 美元。