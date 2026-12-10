MiniMax found that the same AI model consumed nearly three times as many tokens depending on which agent harness it ran inside, with comparatively little variation in benchmark performance.

> …the company evaluated eight agent harnesses using the same M4 model checkpoint across 230 tasks ranging from software engineering to deep retrieval.

In a [technical report announced Wednesday](https://x.com/MiniMax_AI/status/2130562277208420363), the company evaluated eight agent harnesses using the same M4 model checkpoint across 230 tasks ranging from software engineering to deep retrieval.

## Harness drives the token bill

With each harness running under its default configuration, Claude Code recorded the highest aggregate score at 58.18%, consuming an average of 48.23 million raw tokens per task.

MiniMax Code scored 57.59% using 20.68 million tokens, a 57.1% reduction in consumption with no statistically significant difference in benchmark performance, according to the company.

In [separate testing published Wednesday](https://news.sulat.com/2026/12/09/minimax-code), Sulat’s [JP Caparas](https://www.linkedin.com/in/jpcaparas/) found that token consumption varied considerably between runs of the same model on the same task, even without changing the harness.

## Browser context, cut down

In one browser automation experiment, MiniMax cut token consumption from 15.9 million to 1.43 million and model requests from 132 to 26 by batching browser actions and condensing page snapshots to one line per actionable element.

MiniMax reports that its browser optimizations saved 40% of tokens across 210 WebArena Verified tasks, where the benchmark score rose from 81.0 to 82.9. The company saw even greater savings on OSWorld 2.1, using 51% fewer tokens to achieve a score of 69.2, up from 62.8.

When an [MCP catalog](https://thenewstack.io/how-to-reduce-mcp-token-bloat/) exceeds 64 tools, MiniMax uses BM25 to search for relevant tools and loads their schemas as needed, which preserves the cached prompt prefix.

With programmatic tool calling enabled by default in [MiniMax Code](https://github.com/MiniMax-AI/minimax-code), an agent investigating a repository can run several file searches in a single JavaScript program inside a QuickJS WebAssembly sandbox. The agent filters the search results locally before sending them back to the model.

## Same task, swinging token counts

Caparas ran M4 through MiniMax Code, Claude Code, and opencode, with each harness consuming the fewest tokens on one of three tasks.

Claude Code used a median of 111,000 tokens when fixing five seeded bugs, compared with 159,000 for MiniMax Code, and 260,000 for opencode. On the repository investigation, opencode consumed just 38,000 tokens, compared with 120,000 for Claude Code and 160,000 for MiniMax Code. MiniMax Code consumed the fewest tokens when building a browser-based focus timer.

> “…my results neither confirm nor contradict its number.”

“My tasks were too small to exercise Tool Search, programmatic tool calls or the coordinator, which is where MiniMax says its savings come from,” Caparas tells *The New Stack*. “So my results neither confirm nor contradict its number.”

Caparas recommends running the same task several times before drawing conclusions about a harness’s efficiency. “The same harness on the same bug fix ranged from 93K to 173K tokens in my runs, so one run proves little,” Caparas tells *The New Stack*.

When benchmarking harnesses, Caparas recommends using tests to verify that agents have completed the assigned work and calculating inference costs based on token type.

> “opencode’s 32,000 token output limit was used up by M4’s thinking before it wrote a file, so a default can decide a run.”

“opencode’s 32,000 token output limit was used up by M4’s thinking before it wrote a file, so a default can decide a run,” Caparas tells *The New Stack*.

Caparas is an ambassador for OpenAI, Firecrawl and Devin, a relationship he discloses in his Sulat article.

## The cost advantage narrows against Codex

The open source pi harness consumed the fewest tokens of the eight at 17.35 million per task, scoring 54.19%, while OpenAI’s Codex scored 56.90% using 21.31 million tokens.

MiniMax Code consumed 3% fewer tokens than Codex, but after accounting for [prompt caching](https://thenewstack.io/claude-prompt-cache-costs/), its estimated cost advantage shrinks to just 0.4%, compared with 55.1% against Claude Code.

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
Evaluation & Observabiity](https://roadmap.sh/ai-engineer?utm_source=the+new+stack&utm_medium=referral&utm_campaign=roadmap-card&utm_content=minimax-harness-token-benchmark)

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://thenewstack.io/wp-content/uploads/2026/06/c176528b-cropped-54a705ce-amandacaswellheadshot_4-600x600.jpeg)

Amanda Caswell is an AI journalist, certified prompt engineer, and technology commentator whose work and expertise have been featured on Fox News and CBS News. She covers artificial intelligence, developer tools, foundation models, and emerging technologies, with a particular focus...

Read more from Amanda Caswell](https://thenewstack.io/author/amanda-caswell/)