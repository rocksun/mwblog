**Google DeepMind staff engineer [Philipp Schmid](https://www.philschmid.de/) reduced his coding agent from 16 tools and 12,400** tokens of system instructions and tool definitions to a single Bash tool and 574 tokens, finding that much of the infrastructure he had previously built around the model was no longer necessary.

In an [AI Engineer CODE talk published Monday](https://ai.engineer/talks/AnUH-wLTizU-i-deleted-90-my-harness-it-got), Schmid presents the results of an experiment comparing four agent harnesses across approximately 350 coding, knowledge work and terminal tasks using the same Gemini 4 Argon model.

While benchmark scores ranged from 69.4% to 74.9%, a harness equipped with Bash and a media viewer scored 72.7% and averaged $2.33 per task, compared with $4.68 for one of the configurations using dedicated filesystem tools, according to [an independent cost breakdown of the talk](https://intelligentartifact.com/posts/measure-what-your-coding-agent-spends-to-pass/).

Separate experiments with Gemini 4 Carbon and Gemini 3.5 Flash suggest that the savings available from simplifying a harness depend on the capabilities of the underlying model.

> “Models will keep eating the harness.”

“Models will keep eating the harness,” Schmid says in the [presentation](https://www.youtube.com/watch?v=AnUH-wLTizU&t=790s).

Schmid did not immediately respond to T*he New Stack*’s request for comment.

## When the model outgrows the harness

Approximately every six months, Schmid builds a new coding agent harness from scratch to determine which components remain necessary as models improve.

In mid-2025, his coding agents relied on specialized tools and extensive system prompts to guide the model through tasks it can now handle independently.

Schmid’s latest experimental harness relies exclusively on [Bash](https://thenewstack.io/deepseek-harness-open-source-plugins/), giving the model direct control over its execution environment. An agent running as a CLI can invoke another instance of itself through Bash and track its progress in the filesystem without relying on specialized tools.

In one example, Schmid demonstrates how modifying a code repository with dedicated filesystem tools takes approximately 10 turns and [consumes 10 times as many tokens](https://thenewstack.io/agent-harness-token-costs/) as making the same changes in two turns with an inline Bash script.

In a separate DeepSWE coding task, Gemini 4 Carbon successfully completes the work with either configuration, but according to the [published breakdown of Schmid’s results](https://intelligentartifact.com/posts/measure-what-your-coding-agent-spends-to-pass/), the structured-tool harness requires 47 model calls and 4.2 million tokens, compared with 18 calls and 1.7 million tokens using Bash alone.

The Bash-only configuration records both the highest benchmark score (74.9%) and the highest average cost ($5.33 per task), while adding a media viewer reduces average token consumption from 5.3 million to 3.82 million tokens per task and raises the cache hit rate to 89%, the highest of the four configurations.

Schmid cautions that he ran each task only once per harness, making it difficult to determine whether the differences in benchmark scores are meaningful.

## Stronger models need fewer tools

Using the Pi coding agent harness, Schmid demonstrates how Gemini 3.5 Flash and Gemini 4 Carbon respond to the same prompt when given access to Pi’s default tools and when restricted to Bash.

Removing dedicated tools makes relatively little difference to Gemini 3.5 Flash, which performs much the same sequence of operations through shell commands that it previously performed through individual file tools. The number of model calls, tool calls and tokens remains roughly the same.

Gemini 4 Carbon behaves differently. Rather than returning to the model between individual file edits, it writes a single Python script that applies multiple changes in one execution.

> “When models get better, they roughly need less tools.”

“When models get better, they roughly need less tools,” Schmid says.

Carbon averages between 2.2 and 3.7 commands per Bash call in Schmid’s comparisons, whereas Flash averages between 1.3 and 1.8. In some demonstrations, Carbon consumes approximately one-third of the tokens it needs when working with dedicated tools.

In another example, Gemini 3.5 Flash reads and modifies files through successive calls, while Carbon uses ripgrep to locate the relevant sections of the codebase before executing the edits through a single Python script.

## Token efficiency over accuracy

Schmid warns that improvements in model intelligence can make inefficient harnesses harder to identify through conventional accuracy benchmarks.

> “If your harness is more complex to use, the model will work around it.”

“If your harness is more complex to use, the model will work around it,” Schmid says, explaining that the model requires additional turns and tokens to achieve the same results.

He expects token efficiency to become a greater focus of model evaluations in 2027 as developers examine how much inference a model requires to complete a task alongside its ability to complete it successfully.

Schmid anticipates renewed interest in [Code Mode](https://www.philschmid.de/code-mode), particularly as structured output from MCP servers allows models to coordinate multiple operations within a single turn.

Unlike Bash, which can be difficult to inspect for security risks, Schmid suggests that a TypeScript abstraction could give developers greater oversight of the commands an agent executes.

He recommends reevaluating harness components with each model release and plans to repeat his experiment in six months.

“Delete your code before the model does,” he says.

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
Evaluation & Observabiity](https://roadmap.sh/ai-engineer?utm_source=the+new+stack&utm_medium=referral&utm_campaign=roadmap-card&utm_content=bash-only-agent-harness)

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://thenewstack.io/wp-content/uploads/2026/06/c176528b-cropped-54a705ce-amandacaswellheadshot_4-600x600.jpeg)

Amanda Caswell is an AI journalist, certified prompt engineer, and technology commentator whose work and expertise have been featured on Fox News and CBS News. She covers artificial intelligence, developer tools, foundation models, and emerging technologies, with a particular focus...

Read more from Amanda Caswell](https://thenewstack.io/author/amanda-caswell/)