![Illustration of a person weighed down by an AI interface, symbolizing the burden of complex agent harnesses.](https://cdn.thenewstack.io/media/2026/12/d0a377ca-landscape-illustration-1024x576.jpg)

Who should decide how an AI agent tackles a task: the people who built the harness, or the model itself?  
  
That’s a question that a team of researchers from Microsoft and three Chinese universities set out to answer with [Freehand](https://microsoft.github.io/FreeHand/), an experimental open-source agent harness that gives AI models far greater autonomy over how they operate.

And, it’s fair to say, developers have taken notice. Since Microsoft quietly published the code on Dec. 1, the [Freehand repository](https://github.com/microsoft/FreeHand/) has gathered more than 11,000 GitHub stars and 900 forks. In the week to Dec. 13, it was the eighth-fastest-growing repository on all of GitHub, [according to the star-tracking site MostStarred](https://moststarred.com/trending/week), while it also ranks among the five most-starred *new* repos created in the past month, according [to GitHub’s repository search](https://github.com/search?q=created%3A%3E2026-11-13&type=repositories&s=stars&o=desc).

## The bitter lesson

In [a paper](https://arxiv.org/pdf/2612.02442) published in early December titled “*Freehand: The Bitter Lesson Comes to Agent Harnesses*,” the authors contend that many of the mechanisms built into popular agent harnesses such as Claude Code and Codex are increasingly detrimental to the performance of the models they are designed to support.

The title, in fact, is a nod to an [influential 2019 essay](https://bitterlesson.org/) by reinforcement learning pioneer and Turing Award winner [Rich Sutton](https://www.researchgate.net/profile/Richard-Sutton-6). Drawing on seven decades of AI research, Sutton argued that general-purpose methods that exploit increasing computing power ultimately outperform those that rely on human expertise explicitly encoded into systems — the “bitter lesson” being that much of the painstaking work researchers put into building knowledge into AI systems ultimately becomes redundant.

The Freehand researchers argue that a similar pattern is playing out in agent harness design. At its most basic, a harness operates a loop: it supplies context to the model, executes the actions the model requests, and feeds the results back so the model can decide what to do next.

> “Mainstream harnesses have grown heavy.”

Around this loop, the authors note that “mainstream harnesses have grown heavy.” Codex, for example, supplies thousands of words of behavioral instructions and more than 20 callable tools; Claude Code has a similarly extensive tool set and issues reminders during execution; and Gemini CLI prescribes a sequence of research, planning and execution.

Such mechanisms were introduced to compensate for the limitations of earlier generations of AI models. As those models become more capable, the researchers argue, the very mechanisms designed to support them risk getting in their way.

“For weaker models these presets are a crutch; for frontier models they become a cage,” the researchers note.

There is already some precedent for stripping back the agent harness. Projects such as [DeepSeek’s open-source agent harness](https://thenewstack.io/deepseek-harness-open-source-plugins/), which debuted in August, include a minimalist mode that exposes just two tools to the model: a Bash shell and a text editor.

And then [there is Pi](https://thenewstack.io/pi-agent-mcp-codemode/), a lightweight, extensible coding agent that has sought to conserve context space by allowing models to discover Model Context Protocol (MCP) tools as needed rather than loading their definitions upfront.

Freehand’s authors, in fact, highlight Pi as an influence on their own project.

“Among practitioner systems, Pi is a key conceptual precursor that inspired the minimalist direction, arguing that frontier models already know how to act as coding agents without heavy prompts and advocating lightweight shell tooling,” they wrote.

With Freehand, the researchers essentially sought to test what happens when models are given little more than a Bash shell, the ability to manage their own working memory, and information about their resource consumption.

“As models grow stronger, the best harness is the one that decides the least,” the researchers conclude.

> “As models grow stronger, the best harness is the one that decides the least.”

## Putting Freehand to work

Microsoft has released Freehand under a permissive MIT license, with developers able to use it as a standalone coding agent through a terminal, browser, or desktop application.

Freehand is part of Microsoft Research’s wider [AgentOpt series](https://github.com/microsoft/FreeHand/#agentopt-series), a collection of research projects exploring how different components of AI agent systems, including skills, training environments and evaluators, can be improved.

The desktop application, currently in beta, sports a familiar chat-based interface alongside a file browser, Git controls and a terminal. In one demonstration, the researchers task OpenAI’s GPT-6-astra model with adding a `word_count` function to a Python file called `textkit.py`, complete with tests. The model inspects the existing code, implements the function, writes seven new tests, and runs the full test suite, with all 12 tests passing in 22 seconds.

Developers can switch between the desktop and terminal interfaces without losing their session, or access Freehand through compatible code editors via the [Agent Client Protocol](https://agentclientprotocol.com/).

![Freehand's desktop coding agent in action.](https://cdn.thenewstack.io/media/2026/12/d8c0d71f-gifmain.gif)

*Freehand’s desktop coding agent in action.*

What happens behind the scenes, however, differs considerably from most coding agents. Freehand’s default system prompt runs to around 200 words and serves primarily to explain the environment in which the model is operating. With access to Bash, the model can devise its own tools and scripts, determine how long commands should run, and directly edit its conversation history to discard information it no longer needs.

Developers can enable automatic context compaction if they wish, though it’s disabled by default. Freehand also retains a fallback mechanism that summarizes the conversation when it can no longer fit within the model’s context window.

The researchers found that this approach could have a particularly pronounced impact on costs. Across five benchmarks using OpenAI’s GPT-6-astra and Anthropic’s Claude Opus 5.5, Freehand achieved an average score of 63.2%, compared with 58.4% for the models’ respective first-party harnesses, Codex and Claude Code. The average cost per task was $3.41, versus $6.48 — a reduction of around 47%.

Freehand also came out ahead of OpenCode, Pi, and DeepSeek Harness on both measures. The differences in execution time were less pronounced, with Freehand averaging 31.7 minutes per task, compared with 33 minutes for the first-party harnesses.

![Freehand benchmark results against rival agent harnesses.](https://cdn.thenewstack.io/media/2026/12/bad7688b-readme-header-benchmarks-1024x576.png)

*Freehand benchmark results against rival agent harnesses.*

There is an important qualification to those results, however. When the researchers ran a separate set of tests using less capable models, including Claude Sonnet 5.5 and GPT-6 Sol, those models performed better with their respective first-party harnesses. This suggests that developers considering Freehand will need to be particularly mindful of which models they use with it.

## Giving models a free hand

Freehand is available to install from the [Python Package Index (PyPI)](https://pypi.org/project/freehand-ai/) via `pip install freehand-ai`, after which developers can authenticate with their preferred model provider and launch the agent from a project directory.

Freehand supports OpenAI and Anthropic directly, as well as models available through Amazon Bedrock, Microsoft Foundry, Google Vertex AI, and OpenAI-compatible APIs. ChatGPT Plus and Pro subscribers can also sign in using their existing accounts, and developers can switch between models and providers mid-session.

Freehand supports macOS and Linux, with its terminal and browser interfaces also accessible on Windows through Windows Subsystem for Linux (WSL2). Developers can download the desktop application directly from the project’s [GitHub Releases page](https://github.com/microsoft/FreeHand/releases), with preview installers available for Apple Silicon Macs and Linux. The installers are currently unsigned, though developers can also build the application from source. Native Windows support is in development.

One of the more consequential aspects of Freehand’s design, however, concerns security. The project, which Microsoft designates as alpha-stage software, has no built-in sandboxing or command approval mechanism.

“Alpha. Freehand has no sandbox: the model’s commands run with your permissions and nothing asks first,” the developers caution in the project’s [README](https://github.com/microsoft/FreeHand/blob/main/README.md).

This means the agent can access the user’s files, network, credentials and environment variables. Microsoft recommends running Freehand inside a container or virtual machine when working with untrusted code. The project also says it collects no telemetry, and that project-specific instructions and skills are loaded only from directories the user has explicitly trusted.

The research could also have implications for how developers build their own agents. In a [blog post](https://devblogs.microsoft.com/agent-framework/freehand-with-maf/) last Thursday, Microsoft senior software engineer [Eduard van Valkenburg](https://www.linkedin.com/in/eavanvalkenburg/) demonstrated how developers can replicate Freehand’s core design using existing components of the [Microsoft Agent Framework](https://github.com/microsoft/agent-framework), without requiring any changes to the framework itself. His Python sample also uses Docker to isolate command execution.

To put the approach to the test, van Valkenburg tasked GitHub Copilot CLI and his Freehand-inspired agent, running four different models, with fixing a serialization bug in the Agent Framework codebase. All five attempts produced the same fix and passed 48 independent checks, though the estimated costs of running the four models through the experimental harness ranged from $0.79 with GPT-6-astra to half a cent with Claude Haiku 5.5.

> “What stands out is that a small assembly of existing Agent Framework components reached the same fix, and that the model choice becomes a direct cost lever you can see on the meter.”

Van Valkenburg acknowledged that the bug was relatively straightforward, and that more complex tasks might require a more capable model. But the experiment illustrates how developers might build lightweight agents of their own and adjust their choice of model according to the demands of individual tasks.

“What stands out is that a small assembly of existing Agent Framework components reached the same fix, and that the model choice becomes a direct cost lever you can see on the meter,” van Valkenburg wrote.

The post [“Mainstream harnesses have grown heavy”: Microsoft open-sourced a Bash-only agent that outscores Claude Code and Codex](https://thenewstack.io/microsoft-freehand-agent-harness/) appeared first on [The New Stack](https://thenewstack.io).