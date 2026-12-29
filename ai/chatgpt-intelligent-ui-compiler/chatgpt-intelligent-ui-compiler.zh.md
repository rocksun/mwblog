![ChatGPT logo](https://cdn.thenewstack.io/media/2026/12/768a08a4-dima-solomin-nm3243n4ssy-unsplash-1024x683.jpg)

“眼见为实”、“一图胜千言”、“行动胜于雄辩”，以及成千上万条传达这样一个概念的俗语：仅靠文字并不总是表达信息的最佳方式。

这一原则也延伸到了我们与AI交互的方式中，这有助于解释为什么在去年10月，[OpenAI为ChatGPT推出了一套全新的响应系统](https://openai.com/index/gpt-6-for-everyone/)，旨在赋予其日益强大的AI模型在与用户交流时更大的自由度。

虽然ChatGPT以前就能在文本旁边提供视觉效果和交互元素，但这些通常依赖于预构建的界面或生成速度相对较慢的HTML。借助全新的智能UI，ChatGPT可以针对当前的问题，即兴创作出定制化的交互式界面。

例如，与其翻阅厚厚的使用说明书，你可以要求ChatGPT提供组装自行车的交互式视觉引导。

![Interactive visual guidance for bicycle assembly](https://cdn.thenewstack.io/media/2026/12/21e37c4b-gif4.gif)

*组装自行车的交互式视觉引导*

或者，它可以创建交互式图表来解释复杂的统计学概念，允许用户调整变量并实时查看它们如何影响结果。

![Exploring statistics through an interactive chart](https://cdn.thenewstack.io/media/2026/12/d48c9e5e-gif5.gif)

*通过交互式图表探索统计学*

虽然消费者获得的好处显而易见，但OpenAI端所需的工程设计绝非易事。

*The New Stack* 采访了OpenAI的技术人员 [Ethan Kay](https://www.linkedin.com/in/ethankay/) 和 [Andrew Chen](https://www.linkedin.com/in/andrew-chen-/)，以深入了解智能UI是如何诞生的，以及塑造其发展的权衡取舍。

## Markdown和HTML的局限性

自大约[四年前](https://thenewstack.io/just-out-of-the-box-chatgpt-causing-waves-of-talk-concern/)诞生以来，ChatGPT已经风靡全球，成为规划假期、学习新技能，甚至以鲍勃·迪伦（Bob Dylan）的风格写一首关于烛台的歌（如果你喜欢的话）的工具。

在过去的很长一段时间里，ChatGPT一直将Markdown作为其默认的响应格式，使模型能够以极少的计算开销将其答案组织成标题、列表和表格。这种相对简单的语法也使得ChatGPT在模型生成格式化答案时能够轻松地将其显示出来。

然而，随着模型能力越来越强，Markdown对视觉和交互内容支持有限的缺点变得显而易见。

在周五发布的一篇单独的[工程博客文章](https://openai.com/index/how-we-built-intelligent-ui/)中，Chen和Kay详细介绍了OpenAI如何尝试让ChatGPT生成内联HTML以提供更复杂的响应。其缺点是，模型必须将Token预算的大部分用于构建界面本身。客户端也存在问题：移动设备必须在对话中容纳嵌入式网页，同时打开几个这样的网页可能会导致应用程序崩溃。

因此，OpenAI为HTML在更专业的请求中找到了一席之地，在这些请求中，用户可以忍受更长的等待时间。

他们写道：“但我们无法证明将其放在我们提供的每个响应路径中是合理的——它太慢了，也太尴尬了。”

对于天气预报和股票价格等常见查询，OpenAI还依赖于预构建的UI组件，尽管这需要其开发人员预判用户可能需要的界面类型。

> “从用户的角度来看，任何花费的Token都应该始终让人觉得是在为你创造价值。”

对于智能UI，面临的挑战是在不牺牲用户期望的响应速度的前提下，赋予模型更大的创作自由度。据Kay所说，用户等待ChatGPT开始回答的时间不应该比以前基于Markdown的系统更长。虽然生成更复杂的视觉效果可能需要更长的时间才能全部完成，但用户在模型完成回答之前就可以开始探索界面的某些部分。

Kay告诉 *The New Stack*：“因此，从用户的角度来看，任何花费的Token都应该始终让人觉得是在为你创造价值。”

OpenAI没有提供具体的性能对比数据，但Kay解释说，编写HTML的模型可能会花费大量时间来生成用户几乎无法立即获得好处的代码。例如，界面的控件可能直到生成过程接近尾声时才开始发挥作用。

Kay继续说道：“与基本的HTML相比，智能UI在Token效率上要高得多，无论是在生成可比答案所需的Token方面，尤其是在获得有用答案的时间方面。”

> “智能UI比基本的HTML具有更高的Token效率。”

## 构建新的响应堆栈

为了实现智能UI，OpenAI开发了一种结合了Markdown、[JSX](https://legacy.reactjs.org/docs/introducing-jsx.html)和JavaScript的新响应格式，类似于[MDX](https://mdxjs.com/)，但拥有自己的UI组件库。坚持既定的网络开发惯例意味着模型需要从头学习的东西更少，从而让OpenAI能够将培训工作集中在设计良好界面所涉及的决策上。

> “我们希望模型将其智能和Token花在与你的问题独特的界面部分上。”

另一个考虑因素是模型和应用程序之间的分工。以轮播图为例：Chen解释说，OpenAI最终决定在其组件库中实现滚动浏览一系列卡片的机制，从而解放模型，让其专注于每张卡片应包含的信息。

Chen告诉 *The New Stack*：“一个指导原则是，我们希望模型将其智能和Token花在与你的问题独特的界面部分上。在选择组件粒度方面，很多工作都在于弄清楚在哪里划定这条线。”

为了支持新的响应格式，OpenAI构建了自己的服务器端编译器——这是一种将代码从一种格式转换为另一种格式的软件。在这种情况下，编译器获取模型的输出并将其转换为可以在用户设备上运行的JavaScript程序。OpenAI还构建了一个客户端运行时来执行代码并管理对界面的更改，以及在移动端使用原生UI元素的特定平台渲染器。

编译器还允许界面在模型完成生成之前就开始出现。未完成的JSX标记通常可能会阻碍界面的显示，因此编译器会根据需要提供闭合标签。同时，运行时必须同时适应两个更改来源：模型添加到答案中的内容，以及用户与屏幕上已有内容的交互。它通过在连续更新之间保持组件标识和状态来做到这一点。

当然，让模型按需生成可执行代码也引发了关于可靠性和安全性的问题。

Kay说：“在生产环境中，我们会保留有关答案出现问题频率的指标。实际上，我们在生产环境中看到，出现阻止整个响应渲染的功能错误的情况极其罕见。”

组件库也为错误提供了一些余地。Kay以样式为例：应用程序可以忽略错误的代码指令并使用预定义的替代方案，从而拯救界面。

模型生成的代码在隔离的沙箱中执行，对更广泛应用程序的访问受限。作为其[自动化红队测试](https://thenewstack.io/gpt-red-prompt-injection-testing/)工作的一部分，OpenAI通过设置外部目的地并挑战其模型寻找从应用程序中获取虚拟信息的方法来模拟数据泄露。Chen表示，这种测试的范围使智能UI成为OpenAI受审查最彻底的代码库之一。

Chen说：“很快变得明显的一点是，大多数漏洞是如何由软件堆栈各部分之间微妙的交互引起的。”

通过反复让模型去发现安全漏洞、修复这些漏洞并再次运行测试，OpenAI看到了将对抗性测试作为软件开发持续组成部分的机会。

Chen说：“我认为一个主要的范式转变是，现在不断对整个软件堆栈及其演变进行红队测试已经成为可能。”

另外，OpenAI在测试中发现，其新的响应系统消耗的服务器CPU容量是以前的两倍多。在Codex编程智能体的帮助下，其工程师识别并解决了一系列性能瓶颈，在智能UI上线之前将额外的CPU开销降至区区几个百分点。

## 超越ChatGPT

据Kay称，自10月以来，所有ChatGPT响应都通过新架构提供，但这并不是说与聊天机器人的每一次交互现在都充满了新颖的视觉效果和交互元素。

Kay说：“对于文本繁重的答案，你甚至不应该注意到这种变化。在聊天中，我们仍然有大量的查询只需要一个简单的文本回答。”

具体对软件开发人员而言，Chen说，随着AI承担更多的编程负担，工程师越来越需要了解不熟悉的技术并评估不同技术方法的优缺点。

> “对于文本繁重的答案，你甚至不应该注意到这种变化。”

Chen解释说，例如，正在研究某个压缩算法是否适合其数据的工程师可以使用ChatGPT构建该算法内部工作原理的交互式演示。

Chen说：“我认为这正是智能UI真正大放异彩的地方。它为我们的模型提供了一种带宽更高的方式来向我们传达想法。”

最后，还有一个挥之不去的问题，即开发人员最终是否能够将OpenAI的生成式UI技术整合到他们自己的应用程序中。其他人已经在探索这个机会，[CopilotKit在OpenAI 10月发布后不久就推出了一个开源替代方案](https://www.copilotkit.ai/blog/introducing-open-intelligent-ui)——被称为[Open Intelligent UI](https://github.com/CopilotKit/OpenIntelligentUI)。

当被问及OpenAI是否打算向第三方开发人员开放其技术时，Kay不置可否。

Kay说：“目前我们没有可以分享的计划。”

原文链接：[ChatGPT outgrew Markdown, and HTML was too slow. So OpenAI built a compiler for a more intelligent UI](https://thenewstack.io/chatgpt-intelligent-ui-compiler/)，作者：*The New Stack*