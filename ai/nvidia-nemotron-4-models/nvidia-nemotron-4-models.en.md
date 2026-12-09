**Nvidia wants its next set of open-weight AI models to keep pace with coding agents that run for days at a time.** At GTC in Washington, D.C., on Tuesday, the company announced a new family of open-weight models built for long-running coding sessions and knowledge work.

[Nemotron 4 Super](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries) is due in early 2027. There’s no confirmed release date for the Ultra and Lightning variants yet, but they are expected to follow soon after. These are not to be confused with Nemotron-4 340B, an unrelated 340-billion-parameter model released by the company back in 2024.

With the Nemotron 4 model family, Nvidia’s pitch rests on higher speeds and consistent throughput across long-running sessions with lots of accumulated context. The company promises a completely new architecture from the [Nemotron 3 model family](https://thenewstack.io/nvidia-launches-nemotron-3-super-a-120b-open-model-for-large-scale-ai-systems/) that will keep “agents running fast as context grows and serves more users per GPU.”

Nvidia claims 5x higher throughput across coding, mathematics, and multilingual tasks. Presentation slides from Nvidia’s GTC session also reveal details about model size, parameter count, and GPU memory requirements.

## Designed for long-horizon work

“Agents now work for days and very soon weeks,” Kari Briski, vice president of open models and software at Nvidia, said during her [GTC spotlight session](https://www.nvidia.com/en-us/on-demand/session/gtcdc26-dc61079/). The company calls this long-horizon work, where a single session can last days or even weeks as developers use AI coding agents to write, review, and modify code for complex business applications.

> “Agents now work for days and very soon weeks.” — Kari Briski, VP of open models and software at Nvidia.

But as the context window grows, so does the time it takes to process new prompts and the token cost of re-reading the existing history of files and conversations. That’s why long-horizon work currently relies heavily on coding harnesses and agent architectures to offset model-related issues like context drift, compounding errors, and cheating or [reward-hacking](https://alignment.anthropic.com/2026/reward-seeker/).

Briski said Nemotron 4 can cut compute demands by up to 90% by carefully choosing which parts of the accumulated context matter at a given moment and only recalling those. This is thanks to Nvidia’s use of a [sparse attention transformer technique](https://developer.nvidia.com/blog/co-designing-sparse-attention-for-efficient-long-context-inference/) for these models.

Bryan Catanzaro, Nvidia’s vice president of applied deep learning research, [echoed on X](https://x.com/ctnzr/status/2127787937102450847) that Nemotron 4 is “much smarter, much faster.”

The company is yet to publish any technical reports, but Briski shared benchmarks and model specs during her GTC presentation that tell us more about what to expect.

Compared to Nemotron 3 Ultra Base, Nemotron 4 Super Base generated tokens five times faster at a similar intelligence score on benchmarks like MMLU-Pro and Math-500.

Nemotron 4 Ultra, which is built for planning and advanced reasoning, comes in at 2 trillion total parameters and about 100 billion parameters active during compute, Briski shared. That means it can run on approximately eight Nvidia Blackwell Ultra B300 GPUs.

Meanwhile, Nemotron 4 Super has 422 billion total parameters with 24 billion active. It fits neatly on a single B300, and the Super model is expected to launch in Q1 2027. Finally, there’s a smaller [Lightning](https://thenewstack.io/nvidia-nemotron-lightning-switchyard/) variant designed for routine tasks with a 100 billion parameter count and approximately 5 billion active. This model can run on a single H100 GPU.

## Powered by NVIDIA’s global AI coalition

In March 2026, Nvidia announced the [Nemotron Coalition](http://nvidianews.nvidia.com/news/nvidia-launches-nemotron-coalition-of-leading-global-ai-labs-to-advance-open-frontier-models) in another GTC event at the San Jose McEnery Convention Center. It’s a multi-lab collaboration outfit for open-weight AI development, with Black Forest Labs, Cursor, LangChain, Mistral AI, Perplexity, Reflection AI, Sarvam and Thinking Machines Lab as its founding members. At the time, Nvidia said that the coalition’s first project would be an open-base model co-developed with Mistral AI.

According to the press release from Tuesday, the Nemotron Coalition is heavily involved in the development of this model family. Baseten, H Company, Mistral, NAVER, Nous Research, and Perplexity are all contributing datasets, agent traces, and training environments to the development of Nemotron 4.

While the throughput claims are impressive, the coalition’s contribution to the project is just as significant. A model trained on traces from companies that run coding agents in production likely has a better chance of handling the long-running sessions that Nvidia is attempting to solve for.

Exact license terms are yet to be revealed, but Nvidia has confirmed that the Nemotron 4 model family will have open weights. It’s also worth noting that in June 2026, Nvidia released the last-generation Nemotron 3 Ultra model under a [OpenMDW 1.1 license](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-BF16).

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
Evaluation & Observabiity](https://roadmap.sh/ai-engineer?utm_source=the+new+stack&utm_medium=referral&utm_campaign=roadmap-card&utm_content=nvidia-nemotron-4-models)

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://cdn.thenewstack.io/media/2026/11/f254ce9d-1788644582453.jpg)

Ritoban Mukherjee is a tech and innovations journalist reporting for The New Stack on vibe coding, AI/ML automation, multi-agent orchestration, enterprise AIOps, and corporate cybersecurity. He is also a contributing writer on B2B tech, software-as-a-service platforms, AI innovations, DIY computing,...

Read more from Ritoban Mukherjee](https://thenewstack.io/author/ritoban-mukherjee/)