![Swarm of blue, pink, and purple lights](https://cdn.thenewstack.io/media/2026/12/0703d08e-getty-images-itaxr436zou-unsplash-1024x576.jpg)

In [research published Wednesday](https://www.letta.com/blog/swarm-harness/), Letta found that an agent swarm combining Anthropic’s Claude Opus 5.5 and Google’s Gemini 4 Carbon improved vLLM decoding speed by 11.5% in six hours, compared with 7.7% for an all-Claude swarm, 7.9% for an all-Gemini swarm and 3.7% for a single Opus 5.5 agent.

The memory-focused AI startup is exploring whether distributing context across [concurrent agents](https://thenewstack.io/cursor-google-multiplayer-swarm/) can improve performance on long-horizon engineering tasks.

> “Many people think of agent swarms as a way to brute-force scale compute. We think swarms are better understood as horizontal context scaling.”

“Many people think of agent swarms as a way to brute-force scale compute. We think swarms are better understood as horizontal context scaling,” Letta writes [in a post on X](https://x.com/Letta_AI/status/2133302534852993458).

## Beyond a single context window

Letta’s experimental harness assigns four workers separate context windows and Git branches, with cross-agent messaging and a shared memory repository.

> Workers can build on each other’s discoveries without inheriting the full history of unsuccessful experiments.

Workers can build on each other’s discoveries without inheriting the full history of unsuccessful experiments. The implementation extends Letta’s [Context Repositories](https://www.letta.com/blog/context-repositories/), introduced in February.

## Mixing models in one harness

Each benchmark run used an eight-GPU Nvidia B300 node serving DeepSeek V4.1 Flash. Agents could modify vLLM’s source code but not model weights or numerical precision.

The best-performing swarm consisted of an Opus 5.5 coordinator, two Opus 5.5 workers and two Gemini 4 Carbon workers. Letta replayed 170 requests from SemiAnalysis’ [AgentX benchmark](https://inferencex.semianalysis.com/infx/agentx) to measure decoding speed while checking for identical outputs and latency regressions.

In November, vLLM’s creators reported similar benefits from combining the two models while developing [Inferact’s Agent V 2.0](https://inferact.ai/news/agent-v-connecting-people-and-agents-for-autonomous-inference).

> The company is also exploring whether workers running in different harnesses.

The company is also exploring whether workers running in different harnesses, such as Claude Code and [Google Antigravity](https://thenewstack.io/google-antigravity-orchestration-terms/), could collaborate on the same task.

## Scaling memory with swarms

Letta applied the swarm architecture to memory consolidation using its Letta Dream harness, distributing the analysis of historical agent trajectories across multiple workers.

On [FrontierMemory v1.2](https://www.frontiermemory.com/), Letta Dream achieved 82.2% with Claude Fable 5.2, 73.3% with Gemini 4 Neon and 66.7% with Opus 5.5. By comparison, Opus 5.5 scored 44.4% using Claude Managed Agents, with both Opus configurations recording the same downstream task cost of $0.49.

## The economics of swarms

With only one six-hour run per configuration and no disclosed token consumption or inference costs, the research has yet to establish whether allocating the same inference budget across concurrent workers would outperform a single agent.

The post [Claude and Gemini worked better together — Letta’s agent swarm shows why](https://thenewstack.io/letta-multi-model-swarm/) appeared first on [The New Stack](https://thenewstack.io).