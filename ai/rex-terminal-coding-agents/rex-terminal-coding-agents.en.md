**Superlogical, whose founders include HashiCorp co-founder and Ghostty creator [Mitchell Hashimoto](https://www.linkedin.com/in/mitchellh/),** [opened Rex to the public](https://www.superlogical.com/updates/rex-available-to-everyone) on Thursday after two months of beta testing and nearly 140,000 early-access signups.

The free, self-hostable terminal combines a native frontend built around libghostty with a multiplexer backend that lets developers disconnect from a remote machine or switch between devices, including an iPhone, without interrupting active coding agents.

Rex gives coding agents programmatic access to terminal sessions so they can execute commands in separate panes and use the results without interrupting their primary workflow.

> Superlogical says tens of thousands of people already use Rex daily.

Superlogical says tens of thousands of people already use Rex daily. *The New Stack* reached out to the Rex team for comment but had not received a response at the time of publication.

## Agents take the terminal

Rex brings these capabilities into a native terminal application with a CLI and server API. An [agent skill](https://www.superlogical.com/rex/docs/automate/agent-skill) compatible with Claude Code, Codex, OpenCode, and Pi gives agents instructions for using Rex commands.

Superlogical demonstrates how an agent can run a test suite in a separate pane and retrieve failures from the output.

```
rex run --label tests --split=below -- make testrex wait tests; echo $?rex capture -b tests | grep -- '--- FAIL'
```

Developers can also use Lua scripts to respond to process exits or changes in program status without repeatedly polling sessions.

A primary agent could use these capabilities to coordinate other agents outside [a single coding harness](https://thenewstack.io/google-antigravity-orchestration-terms/), although developers would still need to implement the orchestration logic themselves.

## When agents need you

A developer [running half a dozen coding agents](https://thenewstack.io/claude-code-agent-view/) may have no reason to examine five of them but need to respond immediately to the sixth.

Rex addresses this through its Activity Mode and an open specification called the [Program Status Protocol](https://www.superlogical.com/rex/docs/build/program-status), which allows programs to communicate their current state to the terminal using the OSC 7501 escape sequence.

The open source terminal runtime [Herdr Core](https://github.com/herdrdev/herdr-core) already implements OSC 7501, giving developers a common protocol for monitoring program state independently of the coding harness.

## Surviving a server restart

Rex separates the terminal interface from the server that executes programs and maintains session history.

> Closing a client application does not terminate the processes running on the server.

Closing a client application does not terminate the processes running on the server. Developers can reconnect from another device and access the same running sessions.

Recovering from a server restart, however, is more complicated. Superlogical’s [Program Resume Protocol](https://www.superlogical.com/rex/docs/build/program-resume) lets applications report the command needed to reconstruct their sessions after a restart, subject to configurable trust rules.

Rex installs a hook to restore Claude Code sessions after a server restart but does not preserve manually exported environment variables.

Automatic recovery of [unattended workflows](https://thenewstack.io/claude-code-can-now-do-your-job-overnight/) depends on the agent’s integration with Rex. Codex and OpenCode do not yet report the information required for automatic restoration. Without a matching detection rule, Rex restores only the shell and its working directory.

## The security trade-off

Giving agents access to other terminal sessions raises security concerns in environments with tightly controlled permissions.

> Superlogical says Rex does not collect usage analytics or terminal contents, requires no account, and can run entirely on infrastructure controlled by the developer.

Superlogical says Rex does not collect usage analytics or terminal contents, requires no account, and can run entirely on infrastructure controlled by the developer. The application itself, however, is not open source.

According to the company’s [remote access documentation](https://www.superlogical.com/rex/docs/linux/remote-access), Rex currently relies on the connection mechanism to establish a caller’s identity. A more comprehensive authentication and authorization system is planned.

The company recommends SSH for remote connections, allowing developers to use their existing credentials without exposing an additional network listener.

Rex also provides configurable trust rules that determine which programs can restart automatically, the directories in which they can run, and which command-line arguments can be retained.

According to the [Session Restore documentation](https://www.superlogical.com/rex/docs/features/session-restore), resume commands and their retained arguments are stored in plain text with restricted file access on supported Unix-based systems. Superlogical plans to introduce encryption where key storage is available.

## Beyond the terminal

“The Rex Server has no concept of a terminal,” Hashimoto [writes on Hacker News](https://news.ycombinator.com/item?id=50749139&utm_), suggesting that the architecture could accommodate applications beyond command-line tools.

“I suspect in less than 12 months we’re going to see Rex screenshots with zero terminals,” he writes.

Hashimoto identifies enterprise access management and on-demand remote computing resources as potential commercial opportunities, although Superlogical has not formally announced its business model.

Native clients are available for Apple devices, with a Windows client expected in early 2027 and a Linux client planned. Rex already supports servers on Linux, Windows, and FreeBSD.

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
Evaluation & Observabiity](https://roadmap.sh/ai-engineer?utm_source=the+new+stack&utm_medium=referral&utm_campaign=roadmap-card&utm_content=rex-terminal-coding-agents)

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://thenewstack.io/wp-content/uploads/2026/06/c176528b-cropped-54a705ce-amandacaswellheadshot_4-600x600.jpeg)

Amanda Caswell is an AI journalist, certified prompt engineer, and technology commentator whose work and expertise have been featured on Fox News and CBS News. She covers artificial intelligence, developer tools, foundation models, and emerging technologies, with a particular focus...

Read more from Amanda Caswell](https://thenewstack.io/author/amanda-caswell/)