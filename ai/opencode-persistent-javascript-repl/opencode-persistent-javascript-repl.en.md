![Indication of repetition](https://cdn.thenewstack.io/media/2026/12/5fa34357-alexander-mils-wmyekb1-xq4-unsplash-1024x576.jpg)

**An AI coding agent working through a stubborn bug can end up writing the same JavaScript helper** several times during a debugging session. Anomaly, the company behind the popular open source coding agent OpenCode, is experimenting with a way for agents to write that function once and call it whenever they need it throughout the conversation.

The experiment builds on Psychoscript, a JavaScript interpreter that Anomaly spun out of OpenCode late last month and released as a standalone open source project.

> “initially when we decided to spin out psychoscript from opencode we thought it was just a fun thing to do.”

“initially when we decided to spin out psychoscript from opencode we thought it was just a fun thing to do,” OpenCode co-creator [Dax Raad](https://thdxr.com/) [wrote on X on Sunday](https://x.com/thdxr/status/2132273623981285536).

Raad, who [recently rebuilt OpenCode’s browser tool in Rust and dropped its Node runtime for an embedded JavaScript engine](https://thenewstack.io/opencode-browse-rust-rewrite/), explained in a [Dec. 10 post](https://x.com/thdxr/status/2131043007960928320) that improvements to Psychoscript’s snapshot and resume capabilities let the team give OpenCode a read-eval-print loop (REPL).

> “we’ve seen it use this to write a helper function once and then continue to use it across turns.”

“we’ve seen it use this to write a helper function once and then continue to use it across turns,” he wrote. Developers can ask OpenCode to enable the experimental feature, according to Raad.

OpenAI’s Codex CLI already offers a feature-gated JavaScript REPL that keeps a Node.js kernel running across tool calls. OpenCode’s bytecode virtual machine can serialize execution state and restore it in a separate process.

## Reusing code across turns

When Anomaly detailed its [architectural overhaul of OpenCode 2.0 in October](https://thenewstack.io/opencode-2-shared-service/), one addition was Code Mode, which lets models write JavaScript to orchestrate calls to existing tools. Until now, the code an agent generated for those calls had a limited lifespan.

Reusing a 500-token helper function could save nearly 500 output tokens each time the model would otherwise regenerate it. The original definition remains in the conversation history, and OpenCode already supports filtering tool outputs through Code Mode.

Anomaly hasn’t published figures showing whether the experimental REPL reduces inference costs or improves task completion rates.

## A sandboxed JavaScript interpreter

Developers building their own agent harnesses can also use [Psychoscript independently of OpenCode](https://github.com/anomalyco/psychoscript). The interpreter compiles JavaScript into bytecode and executes it inside a virtual machine without direct access to system resources.

> Harness developers expose individual host functions to the interpreter, letting agents combine existing tools into new functions within the permissions the developer has granted.

Harness developers expose individual host functions to the interpreter, letting agents combine existing tools into new functions within the permissions the developer has granted.

## Cutting the token bill

[MiniMax recently ran the same 230 tasks through eight agent harnesses](https://thenewstack.io/minimax-harness-token-benchmark/) and found that its M4 model consumed nearly three times as many tokens in Claude Code (48.23 million) as it did in pi (17.35 million).

Since OpenCode already supports filtering tool outputs through Code Mode, any additional token savings from the REPL would depend in part on how often agents reuse their functions. The original function definitions remain in the conversation history, and Anomaly hasn’t published data on inference costs or task completion rates.

## Snapshots break on upgrade

[Psychoscript’s snapshot format](https://github.com/anomalyco/psychoscript) ties execution state to a hash of the interpreter’s build. An incompatible runtime upgrade triggers a `SnapshotError`, even if the original JavaScript remains valid.

A [Dec. 8 GitHub issue](https://github.com/anomalyco/opencode/issues/69260) identified code paths that could delete recoverable REPL state after a failed restore.

The post [OpenCode wants to stop AI coding agents from rewriting the same code over and over](https://thenewstack.io/opencode-persistent-javascript-repl/) appeared first on [The New Stack](https://thenewstack.io).