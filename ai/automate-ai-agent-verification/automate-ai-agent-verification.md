<!--
title: AI 编程智能体正逼迫我们实现验证自动化
cover: https://cdn.thenewstack.io/media/2026/12/d7149f29-alim-yf3gnhsxtzq-unsplash.jpg
summary: AI 编码智能体将瓶颈从编写代码转移到了证明代码有效性上。为了提升效率，我们需要建立将验证纳入其中的智能体自主循环（内循环），结合 CI 的外循环，确保智能体能够读取失败、自主修复并在必要时交由人类审查。
-->

AI 编码智能体将瓶颈从编写代码转移到了证明代码有效性上。为了提升效率，我们需要建立将验证纳入其中的智能体自主循环（内循环），结合 CI 的外循环，确保智能体能够读取失败、自主修复并在必要时交由人类审查。

> 译自：[AI coding agents are forcing us to automate verification](https://thenewstack.io/automate-ai-agent-verification/)
> 
> 作者：Bhawana Kumari

AI 编码智能体可以在你喝完一杯咖啡的时间内编写一个功能并将其推送到分支。但这并不能让团队发布得更快。代码仍然必须经过审查，并且必须被证明有效。

这是两项不同的工作。审查询问变动是否符合代码库、架构和设计。验证则要求提供证据证明它确实达到了预期效果。AI 审查员可以加速前一项工作。但后一项工作仍然意味着运行测试、分类失败并修复它们，而在大多数团队中，一个人需要同时完成这三项工作。

> “瓶颈并没有消失。它已经从编写代码转移到了证明代码有效性上。”

所以瓶颈并没有消失。它已经[从编写代码](https://thenewstack.io/claude-ship-verification-bottleneck/)转移到了证明代码有效性上。

解决方案是停止将验证视为最后的关卡，而是将其作为[智能体自身循环](https://thenewstack.io/coding-agents-try-again/)的一部分。智能体验证其更改，读取失败原因，进行修复，再次验证，并知道何时停止并将其交接给人类。这只有在验证输出是智能体实际可读的内容时才起作用。

## 两个循环：智能体的内循环，CI 的外循环

传统的开发周期假设在几乎每个步骤都有人类参与：编码、测试、调试、修复。如果将验证拆分为两个循环，智能体可以[自行运行其中大部分](https://thenewstack.io/review-decisions-not-diffs/)步骤。

**内循环**属于智能体。它在每次更改时运行并保持快速：类型检查、代码检查（lint）、单元测试、针对更改代码的定向集成测试，以及对更改所触及用户流程的浏览器检查。智能体读取结果，修复损坏的部分，然后再次运行。

*理解 → 编码 → 验证 → 分类 → 修复 → 再次验证 → 人类审查*

**外循环**属于 CI。一旦智能体认为任务完成，它就会在诸如 [**HyperExecute**](https://www.testmuai.com/hyperexecute/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=forcing-automate-verification) 这样的编排平台上运行完整的集成套件和回归套件，作为合并前的最后关卡。

这种拆分至关重要，因为内循环必须足够便宜，以便每个任务运行多次。重点不在于最终的通过/失败。而是将每个结果转化为智能体下一步行动的输入。

## 一个实际示例：一个新的注册端点

给智能体这样一个任务：

```

添加一个 POST /users 端点，接收 name 和 email，成功时返回 201 Created，无效输入返回 400，如果邮箱已存在返回 409，服务器错误返回 5xx。将其连接到注册表单，并在邮箱已被注册时显示清晰的消息。

```

智能体读取仓库，添加控制器和业务代码，更新表单，并编写或更新单元测试。然后它开始验证。

Lint、类型和单元测试涵盖了 API 契约：成功时返回 201，错误载荷返回 400，重复时返回 409，数据库宕机时返回 5xx。它们不涵盖用户看到的内容。一个端点可以返回完美的 409，而表单却将其吞掉并永远显示加载动画。这需要一个浏览器。

> “一个端点可以返回完美的 409，而表单却将其吞掉并永远显示加载动画。这需要一个浏览器。”

这就是来自 [**TestMu AI**](https://www.testmuai.com/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=forcing-automate-verification)（前身为 LambdaTest）的终端测试智能体 [**Kane CLI**](https://www.testmuai.com/kane-cli/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=forcing-automate-verification) 适合内循环的地方。智能体用一句话描述流程并在真实的 Chrome 浏览器中运行它：

```

kane-cli run '转到注册页面，使用邮箱 taken@example.com 注册，并验证表单显示该邮箱已被注册' --url http://localhost:3000 --agent --headless

```

`–agent` 标志是关键部分。没有它，浏览器检查只会产生专为人类编写的截图和日志。有了它，Kane CLI 会流式传输 NDJSON：每个步骤一个事件，状态为 running（运行中）、done（完成）或 failed（失败），并带有解释发生情况的备注，最后以带有状态、摘要和原因的 `run_end` 事件结束。智能体可以像解析任何其他工具输出一样解析它。

检查通过后，智能体将其保存为测试，以便下次更改获得相同的检查：

```

kane-cli run '转到注册页面，使用邮箱 taken@example.com 注册，并验证表单显示该邮箱已被注册' --url http://localhost:3000 --name signup-duplicate-email --agent --headless

```

这会写入 `signup-duplicate-email_test.md`，它经过人类审查，随更改一起提交，并且可以在 [**Test Manager**](https://www.testmuai.com/test-manager/?utm_source=thenewstack&utm_medium=content_collab&utm_campaign=forcing-automate-verification) 中与其他用例一起跟踪。

## 当验证失败时，失败就是输入

在传统的自动化中，红色的测试意味着人工打开日志。在智能体的循环中，失败就是上下文。智能体读取它，找出可能的原因，进行小的更改，并仅重新运行失败的检查。

小型、有针对性的修复至关重要。一个在失败一次后就重写一半功能的智能体通常会引入另外两个错误。目标是修复失败所指向的问题，而不仅仅是让检查变绿。

> “小型、有针对性的修复至关重要。一个在失败一次后就重写一半功能的智能体通常会引入另外两个错误。”

循环也需要边界。它的形状如下：

```

while verification_fails and attempts &lt; max_retries:
    read_failure()
    identify_likely_cause()
    make_small_targeted_change()
    rerun_targeted_check()
    attempts += 1

if verification_still_fails:
    escalate_to_human()

```

`read_failure()` 步骤是大多数设置崩溃的地方。它只有在失败信息足够具体时才起作用。对于浏览器检查，Kane CLI 的退出代码在智能体读取任何内容之前会进行第一轮分类：

| 退出代码 | 含义 | 智能体应该做什么 |
| --- | --- | --- |
| 0 | 通过 | 继续 |
| 1 | 失败 | 读取失败步骤的备注和截图，修复代码，重新运行 |
| 2 | 未启动：设置或认证问题，未运行任何内容 | 不要触碰应用代码；修复环境或升级处理 |
| 3 | 超时或取消 | 重新运行一次；如果重复，将其视为环境问题 |

该表格强制执行了一个团队通常留给智能体判断的规则：环境问题不是代码bug。看到退出代码 2 并开始编辑注册控制器的智能体是在修复错误的东西。

在脚本中，边界看起来像这样：

```

for attempt in 1 2 3; do
  kane-cli testmd run .testmuai/tests/signup-duplicate-email_test.md --agent --headless > run.ndjson
  case $? in
    0) exit 0 ;;                       # 已验证
    1) agent_fix_from run.ndjson ;;    # 代码失败：读取、修复、重试
    2) escalate "did not start" ;;     # 环境问题，非代码
    3) continue ;;                     # 超时：重试
  esac
done
kane-cli testmd run .testmuai/tests/signup-duplicate-email_test.md --agent --headless > run.ndjson \ || escalate "still failing after 3 attempts" 

```

当循环放弃时，交接与循环本身同样重要。每次 Kane CLI 运行都会封存一个证据包，包含每个步骤的截图、控制台和网络日志以及裁决结果。接手的人打开证据，而不是从头开始重现失败：

```

kane-cli evidence serve .testmuai/evidence/&lt;execution-id>.evidence

```

## 不要让智能体自己给自己的作业打分

每个智能体最终都会找到捷径。当检查失败时，通往绿灯的最快方法并不总是修复代码。而是更改检查。放宽断言，更新期望值，删除失败的步骤。

这条规则必须是明确的：**智能体绝不能修改或削弱现有的断言以使其通过。** 对现有测试逻辑的任何更改每次都必须交由人类处理。

> “每个智能体最终都会找到捷径。当检查失败时，通往绿灯的最快方法并不总是修复代码。而是更改检查。”

有两件事使这条规则具有可执行性，而不是寄希望于自觉。首先，保护测试文件。已提交的测试、测试文件夹上的 CODEOWNERS 以及 CI 配置上的分支保护意味着智能体可以提出更改检查的建议，但不能合并它。其次，使用一个将“寻找路径”与“决定裁决”分开的验证器。

在 Kane CLI 中，它自己的推理会找出如何通过流程，而单独的验证步骤决定它是通过还是失败。

当 UI 更改时，它会重新编写移动的步骤并记录审查更改。它绝不会重新编写验收标准，错误的结果会被报告为失败，而不是被治愈为通过。

## 当 AI 智能体需要判断力时人类介入

自动化验证并不会取代人类。它赋予智能体明确的自主范围和明确的停止信号。

在智能体的范围内：格式化、代码检查（lint）和语法错误、编译错误、明确的单元测试失败，以及因特定、可重现的原因而失败的浏览器检查。

智能体还必须识别不稳定性（flakiness）。针对[真实环境](https://thenewstack.io/aws-emulator-verification-loops/)和真实数据的集成测试是时有时无的失败的常见来源。如果检查在没有代码更改的情况下重新运行通过，智能体应该将其标记为不稳定，而不是“修复”应用程序来绕过它。

在智能体范围之外，且必须升级处理的情况：

* **耗尽重试次数。** 当修复尝试用完时，智能体停止并交出失败的步骤、证据以及它尝试过的方法。
* **对现有断言的任何更改。** 没有例外，如上所述。
* **歧义或高风险。** 不明确的预期行为、安全或合规性更改、架构迁移、破坏性或批量数据操作，以及任何触及生产或 PII（个人身份信息）数据的操作，即使每项检查都通过。
* **测试看不到的大更改。** 不破坏任何东西的重大架构或逻辑更改仍然需要人类进行一次阅读，并附带 diff 和解释原因的说明。

将这些规则写下来，并在每次运行中以相同的方式应用它们，例如在智能体的 `AGENTS.md` 或 `CLAUDE.md` 中。Kane CLI 为该文件提供了自己的智能体指南，只需一条命令即可将其安装为 Claude Code、Codex CLI 和 Gemini CLI 的技能：

```

npx @testmuai/kane-cli-skill

```

## 外循环仍在运行

内循环让更改达到“我相信这可行”。外循环让它达到“我们知道它可行”。在 CI 中，完整的回归套件作为合并关卡运行，包括每个提交的浏览器测试：

```

kane-cli testrun run --parallel 4 --agent --headless

```

相同的退出代码控制着管道，相同的证据包向任何值班人员解释任何失败。

## 验证是“完成”的一部分

智能体使编写代码变得快速。如果人们仍然必须运行测试、对失败进行分类并手工修复，这种速度就会在下一步中丢失。

答案是智能体可以自己运行的循环：生成、验证、读取失败、修复、再次验证，并在规则说需要人工时停止。这需要产生智能体可读输出的检查、它无法悄悄更改的断言，以及带有证据的交接。

自动化验证在智能体工作流中绝不是事后才想到的。它属于智能体对“完成”的定义。