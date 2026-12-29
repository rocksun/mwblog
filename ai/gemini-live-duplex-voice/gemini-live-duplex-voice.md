<!--
title: 全双工交互：谷歌推出 Gemini Live Duplex 1
cover: https://cdn.thenewstack.io/media/2026/10/30d2e7d0-google_logo-1024x768.jpg
summary: 谷歌发布了Gemini Live 1与Gemini Live Duplex 1两款全新AI模型，用于驱动实时语音智能体。其中Duplex 1作为全双工模型，支持同时听、说并实时观察摄像头或屏幕画面，带来接近人类的自然对话体验，目前已在Google AI Studio上线。
-->

谷歌发布了Gemini Live 1与Gemini Live Duplex 1两款全新AI模型，用于驱动实时语音智能体。其中Duplex 1作为全双工模型，支持同时听、说并实时观察摄像头或屏幕画面，带来接近人类的自然对话体验，目前已在Google AI Studio上线。

> 译自：[Full duplex](https://thenewstack.io/gemini-live-duplex-voice/)
> 
> 作者：Frederic Lardinois

Google 周三[发布了](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) [Gemini Live 1](http://ai.studio/live-1) 和 [Gemini Live Duplex 1](https://aistudio.google.com/live?model=gemini-live-duplex-1)，这是两个用于驱动实时语音智能体的新 AI 模型。

这两个模型都基于 Google 两周前发布的 Gemini 4 Live，尽管它们都专注于低延迟的音频对话，但它们的用途也非常不同。

Google 表示，Gemini Live 1 适用于开发者需要“生产级实时对话模型”的场景。

它可以处理 70 多种语言，拥有 2000 多种不同的声音，与 Google 之前的模型相比，它在处理多语言任务完成和多步骤工具调用方面表现更佳。

## 全双工

但是，虽然 Live 1 模型可以使用用户的摄像头或查看他们的屏幕（在获得授权的情况下），但 Live Duplex 1 模型将这一点推得更远，使这些智能体更接近类人交互。

![](https://cdn.thenewstack.io/media/2026/12/5deb6530-screenshot-2026-12-16-at-1.59.25-pm-1024x633.png)

Gemini Live 1 和 Live Duplex 1 基准测试。图片来源：Google。

作为一个全双工模型，Duplex 1 可以同时听和说，同时还能观看用户通过摄像头或屏幕展示的内容。该双工模型针对英语进行了优化，并支持 2000 多种声音。

对于 Live Duplex 1，所有传入的音频和视频流都被组合成一个单一的流，模型可以对其进行观察并做出反应。模型自身的语音也是该流的一部分，因此它在说话时不必停止观看或倾听。Google 表示，这也使它能够处理打断，并提供人们用来表示他们在关注的简短倾听提示。

![](https://cdn.thenewstack.io/media/2026/12/c6500125-screenshot-2026-12-16-at-2.03.37-pm-1024x633.png)

Gemini Live 1 和 Live Duplex 1 基准测试。图片来源：Google。

Google 表示，Duplex 1 目前在 Artificial Analysis 的语音到语音指数中排名第一，Live 1 名列第三，并且它以 88.4% 的平均分领先于 Full-Duplex-Bench v1.5。Google 还为其自身的实时视听模型引入了一个基准测试，称之为 LiveAV-Bench。

## 还记得 Google 的 Project Astra 吗？

早在 2024 年，Google 就首次展示了 [Project Astra](https://youtu.be/NVwUMyYuLtw?t=191)，这是一个用户与模型对话并同时允许模型通过摄像头查看用户所见内容的演示。通过 Gemini Live，我们现在已经看到了这个构想的几个迭代版本，但 Duplex 1 感觉像是第一个能够让用户以最初演示承诺的方式进行对话的版本。

## 可用性

新模型现在已经在 Google 的 AI Studio 中上线，这也意味着如果你允许 Duplex 1 观察你的摄像头或屏幕，你就可以在那里测试 Duplex 1。在我们 The New Stack 这里进行的简短测试中，这绝对感觉像是我们与智能体进行过的最自然的对话之一。

开发者可以通过 Live Interactions API 访问 Duplex 1 模型，同时使用 WebRTC 和 WebSocket 来驱动其实时视频和音频连接。通过该 API，Duplex 1 还支持异步工具调用以及通过 Google 搜索进行扎根（grounding）。

Google 还将 Live 1 推送到移动端的 Gemini 应用中，而 Duplex 1 目前仅对开发者开放。

不想直接基于 Google API 构建的开发者也可以使用 LiveKit、Pipecat、Agora 和 Vercel 等平台，Google 表示这些平台可以与 Gemini Live API 集成。Google 指出，这些模型生成的每个音频流都带有其无形的 SynthID 水印，可供选择的声音超过 2000 种。

## 定价

不过，费用可能会不断累积，对于结合了音频和视频的流，每分钟费用为 0.105 美元（音频为 0.09 美元，每秒 1 帧的额外视频为 0.015 美元）。不过，这不包括模型的推理 Token，其计费标准为每百万输入 Token 1.50 美元，每百万输出 Token 7.50 美元。

这里有一个[免费层级](https://aistudio.google.com/docs/rate-limits#gemini-live-duplex-1)，但限制为每天 5 次请求和一个活动会话。

Gemini Live 1 模型可在 Gemini API 中使用，同样具有有限的免费层级，但[定价结构不同](https://aistudio.google.com/docs/pricing#gemini-live-1)。

Live 1 的免费层级要慷慨一些，每天有 20 次请求，最多支持五个并发会话。

Duplex 1 按照会话开启的每一分钟计费，而 Google 对 Live 1 用户的收费是：发送的音频每分钟 0.005 美元，模型生成的音频每分钟 0.018 美元，这与它对 Gemini 4 Live 收取的音频费率相同。即使是在双向计费的一分钟里，总费用也约为 0.023 美元，大约是 Duplex 1 仅音频成本的四分之一。

视频是 Live 1 比其前身更贵的地方。Google 对每秒 1 帧的视频输入收取每分钟 0.015 美元的费用，而 Gemini 4 Live 的这一费用为每分钟 0.002 美元。

Google 的文档强调，Duplex 1 并不适用于全天候（always-on）应用，尽管 Google 会对用户可能安静一会儿的应用做出一些宽容。定价页面提到了模型处于待机状态时每分钟 0.02 美元的费用，但目前该项仍标为“即将推出”。

在此之前，看起来一个闲置会话的成本与一个活跃会话的成本一样高。

想要大规模运行 Duplex 1 的开发者也会遇到其会话上限。即便是 在Google 最高付费层级上，该模型的并发会话也仅限于 50 个，而 Live 1 则为 1,000 个。

## 迎头赶上 OpenAI

有了 Duplex 1，Google 现在有了应对 OpenAI 的 GPT-Live 模型的方案，后者从一开始就是围绕全双工对话构建的。OpenAI 于 11 月 19 日在其 API 中添加了其中最新的模型 GPT-Live-1.1。

不过这两家公司采取了不同的方法。OpenAI 的语音模型自己处理对话，并将推理和工具调用交由单独的后端模型处理。Google 将思考过程保留在 Live 模型内部，这就是为什么这些思考 Token 会出现在 Duplex 1 的账单上。

Google 在视频方面也占据领先地位，因为 Duplex 1 在说话时可以留意摄像头画面或屏幕。但 Duplex 1 的价格约为 Live 1 的四倍，且主要专注于英语，这很可能是开发者目前会进行实验的模型，而 Live 1 则是最终将投入生产环境的模型。