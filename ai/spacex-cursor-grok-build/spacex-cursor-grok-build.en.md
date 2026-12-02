![A developer sitting in front of a computer terminal.](https://cdn.thenewstack.io/media/2026/12/41803776-greg-daines-rgax9iqpwmy-unsplash-1024x725.png)

Cursor, one of the most prominent players in AI coding, is no more — in name, at least.

After [mounting speculation](https://x.com/GrokInsider/status/2123867274058584472) in recent weeks that Cursor would be folded into the Grok brand, SpaceX confirmed the move on Monday, announcing that it’s bringing its two AI coding products together under the Grok Build banner.

Cursor will become the Grok Build desktop app, while the existing Grok Build terminal user interface (TUI) will serve as its companion product, incorporating Cursor’s agent harness and support for third-party AI models.

For existing Cursor users, the company says that the core experience will remain largely unchanged, including the integrated development environment (IDE), existing agent sessions, and model choice. However, in a [blog post](https://grok.com/news/cursor-is-now-grok-build) accompanying the news, the company says it has rewritten its [Agents Window](https://docs.grok.com/build/agents-window/agent/agents-window) from scratch, promising tenfold faster switching between agent sessions, threefold faster rendering, and lower memory consumption.

> “Switching between long agent chats, which used to take up to a few seconds, now feels instant.”

“Switching between long agent chats, which used to take up to a few seconds, now feels instant,” the company writes.

SpaceX is also keen to reassure developers that they *won’t* be beholden to its own Grok models, explicitly touting support for models from Anthropic and Google, as well as open-weight alternatives. However, the company’s announcement and accompanying documentation send mixed signals about the availability of models from one of Cursor’s longstanding suppliers: OpenAI.

## Two products, one company

To backtrack a little, SpaceX launched [Grok Build](https://github.com/xai-org/grok-build) in May before [open-sourcing the software in July](https://thenewstack.io/musk-spacexai-grok-open-source/), giving developers a terminal-based coding agent to rival the likes of Anthropic’s Claude Code and OpenAI’s Codex.

![Grok Build](https://cdn.thenewstack.io/media/2026/12/da88f27e-grok-build-basic.gif)

*Grok Build*

Fast-forward to August, when SpaceX [completed its $60 billion acquisition of Cursor](https://cursor.com/blog/joining-spacex), and the company effectively found itself with two distinct AI coding products — Grok Build, which was centered on the terminal, and Cursor, which had evolved from an AI-powered code editor into a broader development platform spanning desktop, cloud, and the command line.

The company, in fact, had already begun consolidating its various products commercially with the [introduction of The X Subscription](https://thenewstack.io/x-subscription-cursor-pricing/) in October, which bundled Cursor with Grok, Grok Bot, and X Premium. The move also changed the economics of using Cursor, with the new plans favoring Grok models and charging separately for those from competing providers.

## Under the hood

The unification of the two products has involved some substantial architectural changes, particularly in the desktop app. The company says it has moved computationally intensive tasks to dedicated worker threads to keep the interface responsive, while removing the Agents Window’s dependence on the underlying VS Code architecture.

The redesigned interface, available initially in open beta, also shares its underlying architecture with the browser-based version of Grok Build.

Among the other additions in recent weeks [are multiplayer projects](https://thenewstack.io/cursor-google-multiplayer-swarm/), which enable agents working for different teammates to coordinate their efforts directly; local computer use, enabling agents to interact with applications and test their own work; and a new software development kit (SDK) for building agents around the same harness.

![Grok Build's terminal and desktop interfaces.](https://cdn.thenewstack.io/media/2026/12/cb6ce408-tui-and-desktop.gif)

*Grok Build’s terminal and desktop interfaces.*

On the terminal side, the integration of Cursor’s agent harness introduces persistent memory, direct communication between subagents and the ability to control locally running coding sessions from the Grok Build mobile app.

The company’s also making it easier for developers to switch from competing terminal-based coding tools, with commands for importing Claude Code configurations and resuming previous Claude Code and OpenAI Codex sessions within Grok Build.

For example, developers can use `/import-claude` to transfer their existing permissions, environment variables, MCP servers, and hooks, while `/resume-claude` and `/resume-codex` let them continue coding tasks they had started in either of those tools.

## Model choice: What’s happening with OpenAI?

Perhaps most significant for existing Cursor users is SpaceX’s continued commitment to model choice. However, while the company explicitly name-checks “Anthropic, Google, and open models” when discussing third-party model support in the revamped terminal interface, there is no specific mention of OpenAI in this context.

OpenAI’s models are also absent from a demonstration of Grok Build’s model picker accompanying the announcement.

![Third-party models in Grok Build.](https://cdn.thenewstack.io/media/2026/12/43383b39-modelcoice.gif)

*Third-party models in Grok Build.*

Developers can also select third-party models directly from the revamped terminal interface using the `/model` command. However, OpenAI’s models are again absent from the demonstration.

![Model selection in the Grok Build terminal interface.](https://cdn.thenewstack.io/media/2026/12/d420f82d-mdoelchoisetui.gif)

*Model selection in the Grok Build terminal interface.*

On the flip side, the [accompanying changelog](https://grok.com/product/build/changelog#v2.0.5) *does* list OpenAI among the supported model providers, with availability dependent on the user’s subscription plan.

The company’s documentation also sends somewhat mixed signals. An [archived version](https://web.archive.org/web/20261129072817/https://cursor.com/docs/models-and-pricing) of Cursor’s model documentation from November 29 explicitly named OpenAI among its supported model providers, while the [equivalent Grok Build documentation](https://docs.grok.com/build/agents-window/models-and-pricing) uses almost identical wording but omits OpenAI.

Meanwhile, OpenAI is still name-checked on the [Grok Build](https://grok.com/product/build) product page, despite its omission from the dedicated model documentation.

All this is particularly noteworthy given the uncertainty surrounding OpenAI’s relationship with Cursor since the SpaceX acquisition. As *The New Stack* [reported in August](https://thenewstack.io/openai-cuts-cursor-spacex/), OpenAI announced shortly after the Cursor acquisition that it intended to terminate its model supply agreement, citing concerns about Musk’s companies’ previous compliance with its terms of service.

Anthropic, meanwhile, [has maintained its relationship with Cursor](https://thenewstack.io/anthropic-spacex-cursor-compute-openai/), with the company’s commercial ties to SpaceX extending to a multibillion-dollar agreement for computing capacity.

> Grok Build’s promise of model choice comes with a question mark over one of the biggest names in AI.

OpenAI had originally [proposed November 12](https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/) as the cutoff date for Cursor’s access to its models, though it subsequently granted a temporary reprieve. A Cursor employee noted in a [forum post on November 16](https://forum.cursor.com/t/i-heard-openai-is-about-to-cut-off-gpt-access-for-cursor-is-this-true/169876/58) that access had been extended through November 25.

With that deadline now having passed, it’s unclear what arrangements the two companies have in place for supplying OpenAI models through Grok Build.

When contacted by *The New Stack*, OpenAI referred us to its previous public statement on the matter, offering no fresh information on the status of the agreement. SpaceX has yet to respond to The New Stack’s enquiries at the time of publication.

So for now, it seems, Grok Build’s promise of model choice comes with a question mark over one of the biggest names in AI.

The post [SpaceX folds Cursor into Grok Build, touting speed and model choice. Where OpenAI fits remains unclear.](https://thenewstack.io/spacex-cursor-grok-build/) appeared first on [The New Stack](https://thenewstack.io).