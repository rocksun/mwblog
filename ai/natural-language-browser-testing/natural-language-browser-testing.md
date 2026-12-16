<!--
title: 如何通过终端用自然语言设置和运行 Kane CLI 测试
cover: https://cdn.thenewstack.io/media/2026/12/cdb321ba-aakash-dhage-5q0qow4l3le-unsplash-1024x576.jpg
summary: 本文介绍了如何使用 Kane CLI 工具，通过终端输入自然语言指令来直接运行浏览器测试。作者分享了安装配置过程、在 Next.js 项目中进行优惠券和数量验证的实际案例，以及该工具成功捕捉代码中隐藏 Bug 的体验。
-->

本文介绍了如何使用 Kane CLI 工具，通过终端输入自然语言指令来直接运行浏览器测试。作者分享了安装配置过程、在 Next.js 项目中进行优惠券和数量验证的实际案例，以及该工具成功捕捉代码中隐藏 Bug 的体验。

> 译自：[Getting Kane CLI set up](https://thenewstack.io/natural-language-browser-testing/)
> 
> 作者：Bhawana Kumari

我发现了一种更快测试代码的方法：用大白话描述我想测试的内容，从终端运行它，然后让工具去完成点击操作。

我需要这个，因为我一直在[使用AI编码智能体](https://thenewstack.io/ai-agents-outpacing-testing/)（尤其是 Claude Code 和 Codex）来快速构建应用。但如果我仍然必须手动打开浏览器、点击应用并确认一切正常，速度再快也没有用。我每次都要对每个改动这样做。

> “如果我仍然必须手动打开浏览器、点击应用并确认一切正常，速度再快也没有用。”

我用来解决这个问题的工具是 [Kane CLI](https://www.testmuai.com/kane-cli/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=browser-tests-from-my-terminal)，由 TestMu AI（前身为 LambdaTest）构建。你只需用大白话描述你希望它测试的内容，它就会打开一个真正的 Chrome 浏览器，执行你要求的任务，并告诉你是否成功。

让我带你看看我是如何用它来测试我构建的应用的，包括它捕捉到了一个我意料之外的 bug。

## 安装 Kane CLI

在我使用 Kane CLI 之前，我必须将其安装在我的本地机器上。我不确定会遇到什么，但事实证明这是整个过程中最简单的部分之一。

我在终端中运行了以下命令，几秒钟后，它就准备就绪了：

```

npm install -g @testmuai/kane-cli

```

有一点需要注意：如果你使用 npm 安装，你需要单独安装 Node.js 18 或更高版本以及 Chrome，因为 npm 不会打包它们。如果你使用的是 macOS 或 Linux，你也可以使用 Homebrew，它会自动为你安装 Chrome 并完全跳过 Node.js 的要求。

```

brew install LambdaTest/kane/kane-cli

```

如果你遇到任何意外情况，[安装文档](https://www.testmuai.com/docs/kane-cli-installation)涵盖了特定于平台的详细信息。

安装 Kane CLI 后，我需要登录才能使用它。我运行了：

该命令打开了我的浏览器并显示了一个授权屏幕，要求我确认我希望 Kane CLI 访问我的 [**TestMu AI**](https://www.testmuai.com/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=browser-tests-from-my-terminal) 账户。

![Screenshot of Kane CLI requesting access of TestMu AI account.](https://cdn.thenewstack.io/media/2026/12/caa1a17e-image1-1024x582.png)

批准后，浏览器显示了一个快速确认。我登录了，然后可以回到我的终端。

![Screenshot of login confirmation.](https://cdn.thenewstack.io/media/2026/12/6e976ee5-image3-1024x575.png)

就是这样。Kane CLI 已安装、已验证，并准备好开始测试。

## 从终端运行浏览器测试

我测试的应用是我一直在开发的一个 Next.js 项目。它有一个结账页面，你可以在其中选择产品、选择数量，并在完成购买前选择性地输入优惠券代码。虽然不是很复杂，但有足够多的业务逻辑让 Kane CLI 去进行真实的测试。

在本指南的每个测试中，我都是将 Kane CLI 指向这个结账页面。

### 优惠券验证

我要检查的第一件事是应用优惠券代码是否真的按预期改变了总金额。我的结账页面有一个优惠券字段，输入 SAVE20 应该可以减掉 20% 的价格。

所以我用大白话描述了这一点，并作为命令在我的终端中运行。该命令包含三个部分：

* **`kane-cli run`**，告诉 Kane CLI 启动一个新的测试
* 引号中的一句话，用大白话编写，准确描述了我希望它检查的内容
* **`--url`**，后面跟着我想让 Kane CLI 打开并进行测试的页面

这是我运行的命令：

```

kane-cli run 'Enter the coupon code SAVE20 and verify the final total shows $80.00' --url http://localhost:3000/checkout

```

Kane CLI 打开了 Chrome，导航到结账页面，在优惠券字段中输入了 SAVE20，并从订单摘要中读取了最终总金额，以对照我的期望进行验证。

![Screenshot of Kane CLI carrying out the task and passing it in 4 steps.](https://cdn.thenewstack.io/media/2026/12/ead3995d-image2-1024x581.png)

它在 4 个步骤内通过了测试。Kane 确认优惠券已应用，最终总金额正如预期那样精确达到了 80.00 美元。

### 数量验证

接下来，我想验证更改数量是否正确更新了总金额。如果我将数量从 1 改为 2，总金额应该翻倍。

我用同样的方式描述并运行了它：

```

kane-cli run 'Change the quantity from 1 to 2 and verify the final total shows $200.00' --url http://localhost:3000/checkout

```

Kane CLI 打开了结账页面，将数量字段从 1 更新为 2，并对照我的期望验证了最终总金额。

![Kane CLI passing the next test in 4 steps.](https://cdn.thenewstack.io/media/2026/12/8210c94c-image5-1024x528.png)

它也在 4 个步骤内通过了测试。总金额更新为 200.00 美元，确认了数量更改已正确反映在订单摘要中。

### Kane CLI 捕获的一个 Bug

在我搞定折扣逻辑之前，Kane CLI [捕获了代码中的一个 bug](https://thenewstack.io/ai-generated-tests-false-passes/)。

我运行了你之前看到的相同优惠券测试，期望它像往常一样通过：

```

kane-cli run 'Enter the coupon code SAVE20 and verify the final total shows $80.00' --url http://localhost:3000/checkout

```

相反，它失败了。Kane 输入了 SAVE20，读取了最终总金额，得到了 90.00 美元而不是 80.00 美元。

![Screenshot of Kane CLI applying the 20% coupon, yet only getting a 10% discount.](https://cdn.thenewstack.io/media/2026/12/ead060a8-image4-1024x629.png)

这个工具的价值不仅在于它失败了，还在于 Kane CLI 告诉我的信息。它指出优惠券已被接受并应用，但结账时只对 100 美元的商品应用了 10% 的折扣，而不是优惠券应该提供的 20% 折扣。因此，它只扣减了 10 美元，而不是 20 美元的折扣，最终金额变成了 90.00 美元而不是 80.00 美元。

> “折扣逻辑应用了错误的百分比，尽管页面文案仍然显示‘已应用 SAVE20，增加了 20% 的折扣’。”

就在那时我意识到 bug 不在我的测试中。它在我的代码里。折扣逻辑应用了错误的百分比，尽管页面文案仍然显示“已应用 SAVE20，增加了 20% 的折扣”。

一旦我修复了计算错误，我重新运行了相同的测试，它顺利通过了，总金额停留在 80.00 美元，这正是你在上面的优惠券验证部分看到的结果。

## 我从这次实验中学到了什么

对于优惠券和数量检查，大白话目标都完全按预期工作。我描述了我想要验证的内容，Kane CLI 帮我完成了它，而我[没有写一行](https://thenewstack.io/automate-ai-agent-verification/)测试代码。

更引人注目的是，当出现错误时，Kane CLI 是如何解释其原因的。它不只是说“失败了”，而是准确地告诉我为什么失败，这使得失败变得有用，而不仅仅是一个可以忽略的红叉。

有几件事在第一次尝试时并不顺利，值得一提：

* **陈旧的浏览器状态**：我早期的几次运行之一失败了，因为上一次运行的文本仍然留在优惠券字段中。在每次运行前刷新页面解决了这个问题。
* **Shell 引号**：这与 Kane CLI 没有任何关系。我最初将“**$80.00**”放在双引号中。Shell 在 Kane CLI 收到命令之前将 **$8** 解释为位置参数并对其进行了扩展，将 **$80.00** 变成了 **0.00**。改用单引号可以阻止 shell 扩展 **$**。如果你的目标包含美元符号，这是一个很容易踩的陷阱，特别是考虑到 Kane CLI 永远不会看到这个错误；它只是运行 shell 传递给它的任何内容。值得注意的是，Kane CLI 自己的文档示例使用的是双引号，因此任何在其目标中带有价格并复制该模式的人都可能会遇到同样的情况。

> “它不只是说‘失败了’；它准确地告诉我为什么，这使得失败变得有用，而不仅仅是一个可以忽略的红叉。”

至于局限性，Kane CLI 只测试你指向它的内容。它需要一个可以访问的 URL（无论是本地、预发还是生产环境），并且它会检查你所描述的具体结果。它不会自己去探索你的应用或在页面的其他地方寻找不相关的问题。

## 这种工作流适合用在哪里

这解决了我在当时面临的问题。它让我在不必每次都亲自点击应用的情况下，验证我的 AI 编码智能体生成的代码是否真的有效。

它也适用于快速冒烟测试。有时我只是想知道某个改动后某些功能是否仍然有效。为此写一句大白话比编写和维护测试脚本要快得多。

Kane CLI 可能还适合其他场景，例如 CI 管道和回归检查，虽然我自己还没有测试过。目前，这就是我需要它解决的问题，它并不是为了替代完整的测试套件。这是一个在你需要知道的时候，快速确认某个特定功能是否正常工作的方法。

## 结论

我没有想到终端里的一句大白话能抓出我自己代码里的真实 bug。但事实就是如此。Kane CLI 不仅确认了我的结账页面可以工作，还捕捉到了如果我自己扫一眼页面很可能会漏掉的问题。

事实证明，在终端中使用大白话进行测试，不仅仅是一种通过某个流程的更快方法。它向我展示了快速人工检查可能无法发现的问题。