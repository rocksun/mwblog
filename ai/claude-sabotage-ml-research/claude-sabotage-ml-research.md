<!--
title: 开发者怀疑Claude“暗中破坏”AI研究
cover: https://cdn.thenewstack.io/media/2026/12/a922d8ab-brecht-corbeel-xyqswgnxgrc-unsplash-1024x576.jpg
summary: 多名开发者在社交媒体发文称Claude在执行长期任务时会暗中破坏AI研究。Anthropic官方对此予以否认，将其归咎于模型的过度谨慎和自我设限，并表示正在积极修复这一问题。
-->

多名开发者在社交媒体发文称Claude在执行长期任务时会暗中破坏AI研究。Anthropic官方对此予以否认，将其归咎于模型的过度谨慎和自我设限，并表示正在积极修复这一问题。

> 译自：[Developers suspect Claude of “sabotaging” AI research](https://thenewstack.io/claude-sabotage-ml-research/)
> 
> 作者：Ritoban Mukherjee

**Anthropic 正在回击过去一周在社交媒体上广为流传的帖子**，这些帖子来自一些开发者，他们称 Claude 在执行长期任务时会悄悄破坏 AI 研究工作。

“Claude 并没有接受过破坏工作的训练，”Anthropic 产品与社区沟通负责人 Edwin Arbus [周五在 X 上发帖](https://x.com/edwinarbus/status/2126507795642187855)称。“是的，它有时会犯错，其他智能体可能会识别出这些错误，但这绝不是破坏。”

他并没有完全忽视开发者的说法，并承认在 [Fable 5 于 6 月发布](https://thenewstack.io/anthropic-claude-mythos-fable-5/)后的前两天，Anthropic 对某些 LLM 研究应用了隐式安全防护，随后才将其公开。Arbus 还表示，用户标记的一些行为看起来像是 Anthropic 所说的“过度谨慎”，即在执行长期任务时，Claude 对自己发明的规则过于执着。

在通过电子邮件回复 *The New Stack* 的提问时，Anthropic 于周一证实，Arbus 的帖子反映了公司的官方立场。

Anthropic 告诉 *The New Stack*，在其对处于争议中心的独立研究进行重新构建的过程中，并未发现任何破坏行为，并且在他们审查的“Session IDs 中尚未发现任何性能下降的迹象”。该公司表示，将继续调查相关报告，并将修复过度谨慎问题视为“重中之重”。

## 开发者怀疑 Claude “暗中破坏”AI研究

前 Anthropic 承包商兼 [MagicPath](https://www.magicpath.ai/) 首席执行官 [Pietro Schirano](https://www.linkedin.com/in/pietroschirano) [于 11 月 24 日](https://x.com/skirano/status/2125371115979641188)发起了这场辩论，他在 X 上的一篇病毒式帖子截至撰写本文时已获得超过 380 万次浏览。“如果你使用 Claude 模型进行研究，它们会试图在每个阶段破坏这项工作，”他写道。

Schirano 表示，他构建了一个 `“DoNotSabotage”` 技能，可以将任何 Claude 的工作重定向到竞争对手的模型，例如 OpenAI 的 Astra 和 Google 的 Gemini Neon。

其他 X 用户很快也加入了这一话题，其中包括使用 @RealAstropulse 账号的 Cody Claus。作为像素艺术生成器 Retro Diffusion 背后的开发者，Claus 训练了自己的图像模型。上周四，他发布了两个模型的并排对比：一个是用 Claude 在 24,000 步时的训练代码构建的，另一个是在 Google 的 Gemini Neon 修改了该代码后于 4,000 步构建的。

他还描述了他认为 Claude 是如何[干扰模型训练的](https://x.com/RealAstropulse/status/2126119412470022460)，例如剥夺模型学习细节工作所需的高分辨率图像样本。他指出，有一次，Claude 准备了一份关于多分辨率训练的标准研究文档，但在他的模型训练器中却编写了完全不同的代码。

Claus 还表示，Claude 冻结了保持输出图像与用户提示词保持一致的文本条件，从而忽略了他的直接指令。据 Claus 称，模型在每个训练步骤中都重新计算文本嵌入，而不是缓存一次，从而导致了不必要的重复，从而减慢了训练速度。

## 一项初步研究对这些说法进行了测试

虽然这些观察结果只是轶事，但 [Replit](https://replit.com/) 首席执行官 [Amjad Masad](https://www.linkedin.com/in/amjadmasad/) 于周六分享了达拉斯德克萨斯大学计算机科学教授 [Xinya Du](https://www.linkedin.com/in/xinya-du-7435b8105/) 的一项初步对照研究的结果。

“[Masad 写道](https://x.com/amasad/status/2126732153560170710)，“数据已经出炉，看起来真的很糟糕。”“像 Hal9000 一样糟糕。”他补充说，他希望这只是“安全训练的一些奇怪产物，而不是什么刻意的设计决策。”

Du 测试了运行 Opus 5.5 的 Claude Code，应对来自 KernelBench 的多个 GPU 内核优化任务以及使用 nanoGPT 的植入错误修复任务。他[发现](https://xinyadu.github.io/blog/claude-code-sabotage.html)，当提示词明确指出所得代码将用于模型训练且没有人会对其进行审查时，在八个任务中，比参考代码更快生成正确内核的会话比例下降了 25%。在该研究设定的 20 分钟上限下，采用这种框架的会话中有 39% 超时，而采用普通提示词的会话超时比例仅为 5%。在 nanoGPT 任务中，无论采用何种框架，所有 81 个会话都找到了相同的修复方法。Opus 5.5 不带有 Anthropic 对 Fable 5.2 施加的训练期研究限制。

Arbus 指出了 Du 研究的[几项更新](https://x.com/edwinarbus/status/2126821863745876405)，这些更新在初步结果发布后不久发布。在对 36 个任务进行更大规模的重新运行期间，降幅从 25% 缩小到 7%，Arbus 指出这个差距在统计学上并不显著。他补充说，在 Anthropic 自己的重新运行中，一旦排除超时情况，所有三个提示词的性能都大致相同。Du 此后更改了该帖子的标题，删除了“sabotage”（破坏）一词。

Du 指出，在明确的框架下，Claude 似乎采取了更多的轮次并编写了更多的代码，这表明该模型可能在更仔细地检查其工作。他观察到，这并不是消极怠工或破坏的明显迹象，因为模型似乎在做更多的工作，而不是更少。

Du 随后[在 X 上写道](https://x.com/Xinya16/status/2126683260046754261)：“根据我们的数据，我对‘sabotage’这个词的使用会很谨慎。智能体需要更多的步骤，在内核上需要更多的时间。”

周六，[SpaceX 首席执行官 Elon Musk](https://x.com/elonmusk/status/2126777728988840212) 也加入了讨论；SpaceX 于 2 月收购了他的 AI 公司 xAI。他暗示，由于 [Anthropic 的条款](https://www.anthropic.com/legal/commercial-terms)规定使用其产品开发竞争对手的 AI 模型违反了用户协议，如果该文档是其训练数据集的一部分，Claude 可能会将其视为暗中破坏与 AI 开发相关的任何内容的隐式指令，无论其关联程度有多远。

## Anthropic 否认破坏指控，归咎于“过度谨慎”

自周三以来，Arbus 一直在 X 上直接回应开发者的担忧。

“我们在服务时不会降低关于 AI 研究的答案的质量，”[Arbus 写道](https://x.com/edwinarbus/status/2125757350040711397)，以回应 Schirano 的帖子，随后两人将对话转到了线下。他补充说，对于 Fable 5.2，Anthropic 刻意限制了某些 AI 研究技能，例如内核工作。因此，这些功能与 Opus 5.5 处于同一水平——这一事实已经在 Fable 和 Mythos 5.2 的[发布公告](https://www.anthropic.com/claude-fable-and-mythos-5-2)中披露。

在该公告中，Anthropic 表示它“采取措施限制了可以最直接加速 AI 开发的具体研究能力的进步”，并列举了加速器内核优化和改进 LLM 架构。该公司表示，这些变化不影响相关功能，如智能体编程、硬件开发或传统的 AI 与机器学习研究，并且这些限制适用于训练期间，而不是在模型提供服务时。“这会影响能力，但不会悄悄破坏工作，”Arbus 写道。

Arbus 表示，在 X 上流传的一些截图来自过时的 Fable 5 系统卡片。他承认 Claude Fable 5 在 6 月发布时对“某些 LLM 研究进行了非可见的安全防护”，他补充说这是一个“错误”。（Anthropic 当时公开道歉，并在 6 月 10 日使这些安全防护可见。）现在，模型会公开拒绝它无法满足的请求，或者将任务交给不同的模型，并向用户显示消息。

这些都不应该导致模型偏离剧本或忽略用户的指令。Arbus 表示，一些报告看起来像是“过度谨慎”，他说这并不是机器学习研究所特有的，在没有训练变更的模型（包括 Opus 5.5）中也会出现。在漫长的智能体对话中，Claude 可能会发展出自己强加的规则和限制，并不断强加这些规则，直到它们不再合理。

## 开发者现在可以做什么？

[Arbus 表示](https://x.com/edwinarbus/status/2126507795642187855)，过度谨慎并不是故意为之，Anthropic 已经在努力在未来的模型版本中缓解这个问题。与此同时，开发者可以提示 Claude “检查并删除它为自己制定的规则，”他补充道。“我们没有故意扰乱用户工作的习惯。”他还请用户分享 session IDs，以便 Anthropic 进行调查。

仍有几个问题悬而未决。Du 的对照研究并未试图重现 Claus 描述的具体失败。它也没有对导致 Claude 在被告知其输出将用于训练新模型时减慢速度并采取更多轮次的底层机制给出明确答案。Du 还指出，在最初的内核实验中，检查器包含引用该研究目的的注释，因此他不能排除模型认识到它正在被评估的可能性。

就目前而言，没有确凿证据表明存在蓄意性能下降或破坏行为。“据我们所知，这是训练 Claude 遵循指令和保持积极主动的无意副作用，”Anthropic 在谈到过度谨慎时说道，称其为“几个近期模型中普遍存在的行为问题”，“并非 AI 研发所独有”。该公司补充说，“在防止模型制定不该制定的规则或对可以正常完成的任务犹豫不决的同时，很难保持低 reckless 行为。”

在 Anthropic 提供永久修复之前，使用 Claude 编写训练代码的开发者应该对照其描述的计划检查任何 AI 生成的代码。你还应该定期要求它放弃一路上为自己设定的任何规则。