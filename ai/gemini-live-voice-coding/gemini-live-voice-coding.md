<!--
title: 谷歌为 Antigravity 赋予声音：为什么开发者现在开始用语音对话代码库
cover: https://cdn.thenewstack.io/media/2026/12/6e0ef66c-yugudesign-dej7i4xyi3y-unsplash-scaled.jpg
summary: 谷歌发布 Gemini 4 Live 及实时翻译功能，将低延迟语音技术深度整合至其智能体开发平台 Antigravity 中，使开发者能够通过语音直接与代码库交互，开启软件开发的新语音时代。
-->

谷歌发布 Gemini 4 Live 及实时翻译功能，将低延迟语音技术深度整合至其智能体开发平台 Antigravity 中，使开发者能够通过语音直接与代码库交互，开启软件开发的新语音时代。

> 译自：[Google just gave Antigravity a voice. Here's why developers will now talk to their codebase.](https://thenewstack.io/gemini-live-voice-coding/)
> 
> 作者：Adrian Bridgwater

谷歌的 [Gemini Audio Team](https://deepmind.google/models/gemini-audio/) 于周三[宣布](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)推出 Gemini 4 Live 和 Gemini 4 Live Translate。该技术旨在提供更快、更高质量的实时音频，并支持跨 70 多种语言的前瞻性视频和实时翻译。它还具有 2,000 多种[富有表现力的声音](https://www.youtube.com/watch?v=FL6mI_Br-mc)，以便开发者可以在语音应用中自定义调整诸如个性、身份和角色等各方面的参数。

本月的更新紧随 9 月份的 [Gemini 3.8 Live](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-8-live-gemini-3-8-live-extended-thinking/) 和 Gemini 3.8 Live 深度思考（Extended Thinking）之后，同时也基于 6 月份宣布的 Gemini 3.5 Live 实时翻译。该公司升级努力的重点领域包括并行推理，它允许 AI 语音模型将低延迟与多步骤推理和任务执行相结合，同时保持自然的对话。

根据谷歌的 [Bo Li](https://www.linkedin.com/in/lxbosky/)（首席研究科学家兼技术员工成员）和 [Evan Crew](https://www.linkedin.com/in/evan-crew-406374b6/) 代表 [Gemini Audio Team](https://deepmind.google/models/gemini-audio/) 的撰文，这两个模型正在 Google AI Studio 和 Gemini Live API 中推出。

## 开发者现在可以开口说话，而不只是写代码

如果这一切听起来对喜欢语音功能的用户来说是个好消息，那确实如此。但实际上，这里最具颠覆性的元素（可以说）是开发者离能够开口说话又近了一步，而不仅仅是在命令行上通过键盘敲代码。

具体来说，[Antigravity](https://antigravity.google/?gclsrc=aw.ds&gad_source=1&gad_campaignid=24305882096&gbraid=0AAAABE0JD36yMuwigShoLk0ola6vBfqXU&gclid=Cj0KCQiAw8TYBhCLARIsAORGCx7LfZHO0ByFOyJaVoCljj1r-SdigdspKssjiQXY9DEpVnzzhu0jXx0aAvAnEALw_wcB)（谷歌的智能体开发平台）现在允许开发者直接与编码智能体对话，以规划代码更改、启动多文件任务并以免提方式调试软件。

“在 [Antigravity](https://thenewstack.io/google-antigravity-orchestration-terms/) 中，Gemini 4 Live 为整个桌面应用和 CLI 提供了原生语音模式，”Li 和 Crew 在博客中写道。“这让开发者能够完全免提地头脑风暴创意、启动多文件任务以及调试问题。由于在智能体在后台工作时对话保持响应，你可以听到实时的进度更新、在任务进行中途进行打断以调整方向，以及通过语音批准常规步骤。”

与此同时，高影响力的操作仍然需要点击。开发者还应注意，他们可以使用 Gemini Live API 将相同的实时语音层添加到他们自己的智能体中。

此外，软件工程师现在还可以调整其应用的“思考级别”以适应具体情况，在简单轮次中保持更快的响应，并在更难的任务中调高思考级别。当请求需要在幕后进行多步骤工具调用时，模型会立即向用户确认，并在并行完成工作的同时让对话更自然地进行。

谷歌表示，这一代 Gemini 4 服务比 Gemini 3.8 Live 系列快 3 倍以上，初始延迟降至 0.39 秒（上一代超过一秒）。

> “一旦你大声描述一个功能，你的智能体就是那个挑选进入构建包的人，所以在你开口说话之前决定好它被允许拉取什么，因为没有人会在半句话中停下来去阅读一个 lockfile。”

## 与代码库对话即将来临

开源软件[供应链管理](https://thenewstack.io/9-supply-chain-security-best-practices/)公司 [ActiveState](https://www.activestate.com/) 的首席执行官 [Abby Kearns](https://www.linkedin.com/in/abbykearns/) 告诉 *The New Stack*，软件工程师与他们的代码库进行对话正是软件开发的未来发展方向。

“Gemini 4 Live 在后台运行工具调用的同时，以 0.39 秒的初始延迟进行响应，正在将这一现实变为可能，”Kearns 说。“但我看够了从虚拟化到云原生的平台转变，深知速度总是比控制先出现，这就是为什么现在护栏比以往任何时候都更重要。一旦你大声描述一个功能，你的智能体就是那个挑选进入构建包的人，所以在你开口说话之前决定好它被允许拉取什么，因为没有人会在半句话中停下来去阅读一个 [lockfile](https://pydevtools.com/handbook/explanation/what-is-a-lock-file/)。”

## 自定义语音复制与自动回声消除

Gemini 4 Live 还为开发者增加了自定义语音复制和前瞻性视频功能，以及实时的视觉响应。Gemini 4 Live 实时翻译将跨 70 多种语言的初始实时翻译启动时间缩短了近一半；它还具有[自动回声消除](https://workspace.google.com/resources/echo-cancellation/)功能，可在扬声器和穿戴设备上获得更清晰的播放效果。

Li 和 Crew 指出，这些模型“即将登陆”[企业版 Gemini](https://cloud.google.com/gemini-enterprise/resources?utm_source=google&utm_medium=cpc&utm_campaign=1713762-Gemini_Enterprise-DR-NA-US-en-Google-BKWS-EXA-na&utm_content=c-Hybrid+%7C+BKWS+-+MIX+%7C+Txt_Gemini+Enterprise-189528400785&utm_term=gemini%20for%20business&uj=na&gclsrc=aw.ds&gad_source=1&gad_campaignid=23370621055&gclid=Cj0KCQiAw8TYBhCLARIsAORGCx6kkgYDmckUbDm46PQ_mRTvfDzxVtxzfnj4fx92q7Cc5EYTeoG-jQkaAl37EALw_wcB)以及该公司新发布的内置 Gemini 的智能眼镜。Gemini 4 Live 已经可以在 Antigravity 和 [Gemini 应用](https://play.google.com/store/apps/details?id=com.google.android.apps.bard&hl=en_US)中使用，并且正在搜索功能中推出，其用户与开发者的预览可用性条件有所不同。

## 伴随音频响应的直观视觉响应

在 Search Live 中确认“将在未来几周内推出”的更新中，谷歌表示 Gemini 4 Live 为语音对话带来了多模态输出。这一更新将提供 Li 和 Crew 所描述的与音频响应实时生成的“直观视觉响应（glanceable visual responses）”。

“屏幕上的文本和视觉效果是根据用户的问题量身定制的，以便他们可以快速参考有用的信息，例如产品比较、本地结果或分步说明，同时继续他们的来回对话并探索有用的网页链接，”这对谷歌工程双人组在博客中写道。

这一切意味着用户（即用户和开发者）可以使用 Search Live 大声提问，并获得与屏幕上的视觉响应相匹配的实时音频响应。

> “语音为开发者开辟了一个全新的游乐场，特别是那些专注于构建 AI 智能体的开发者。”

## 用户对 AI 语音的容忍度低于传统应用

应用与智能体实时数据专家公司 [Redis](https://redis.io/) 的首席执行官 [Rowan Trollope](https://redis.io/company/team/rowan-trollope/) 告诉 *The New Stack*，Gemini 4 Live 和 Gemini 4 Live Translate 代表了“谷歌的扎实工作”，“语音为开发者开辟了一个全新的游乐场，特别是那些专注于构建 AI 智能体”的开发者。

“但是构建一个能够进行实时对话、响应打断、从十几个不同系统中拉取信息并真正完成工作而没有尴尬停顿的智能体是一个极其困难的工程问题，”Trollope 说。“人们（我的意思是用户）对 AI 语音对话中的延迟和错误的容忍度，远低于与传统应用交互时的容忍度。”

Trollope 建议开发者“重新思考他们如何设计、构建和测试软件”，以适应用户可以在任务中途更改指令的环境。他认为，未来几年一些最有趣的软件应用工程创新将来自于解决正是这类高动态性的问题。

## 实时翻译中最重要的 3 个因素

就启发思考而言，谷歌还表示，出色的实时翻译不仅仅关乎速度；它关乎同时平衡三件事：准确发音、听起来自然以及在别人说话时保持步调一致。

“实时实现这一点是一项艰巨的技术挑战，通常迫使我们在速度和质量之间进行权衡。为了了解领先的流媒体模型如何处理这些权衡，我们在来自 FLORAS、ACL 60/60 和 MCIF 的跨越 12 个语言对的 1,500 个语音片段上运行了自动化基准测试，”Li 和 Crew 指出。

在这些基准测试中，两人在博客中表示，Gemini 4 Live Translate “[处于翻译质量和延迟的帕累托前沿（pareto frontier）](https://en.wikipedia.org/wiki/Pareto_frontier)”[在所评估的模型中](https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-translate-model-evaluation.pdf)——拥有最快的启动时间、自然的语音质量、最高的说话者相似度以及一致的语音输出。

## 你的语音应用现在拥有更多口音

开发者可以在 AI Studio 中浏览和选择预设声音——或直接在 API 中指定一个声音，以符合其产品的风格和语调。

在 Gemini 应用中，Gemini 4 Live 还带来了来自美国、英国、印度、印度尼西亚、韩国和巴西的带有本地口音的新声音。用户可以直接在 Gemini 声音选择器中切换声音，以便用听起来更亲切的声音进行对话。[Gemini Audio Team](https://deepmind.google/models/gemini-audio/) 表示，Gemini 4 Live Translate 也在升级 Google Translate 和 Google Meet 中的实时语音翻译。

随着我们走向公司所说的具有更低延迟和多语言环境中更高准确性的“更自然、日常的措辞”，新一浪全球个人和团队协作的潜力可能会获得茁壮成长所需工具的支持。