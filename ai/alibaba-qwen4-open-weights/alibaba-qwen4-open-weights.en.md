As promised, Alibaba has launched the first open-weight model in its Qwen4 family, with a focus on enabling AI agents to tackle complex professional tasks.

Available [via Hugging Face now](https://huggingface.co/blog/qwen4), Qwen4-35B-A3B is a multimodal mixture-of-experts (MoE) model released under the Apache 2.0 license, with Alibaba claiming that it can match the performance of its considerably larger [Qwen3.8-Flash-Next](https://thenewstack.io/qwen38-flash-previews-qwen4/) model and run on a single GPU when quantized.

The model can process text, images and video, and supports a one-million-token context window.

The launch comes just weeks after [Alibaba unveiled Qwen4-Max](https://thenewstack.io/qwen4-max-alibaba-open-weights/), its proprietary flagship model, alongside a commitment to release the weights of smaller models in the Qwen4 family.

However, while independent testing suggests that Qwen4-35B-A3B sets a new intelligence benchmark among similarly sized open-weight models, it also has a voracious appetite for tokens.

## Punching above its weights

Qwen4-35B-A3B comprises around 35 billion main model parameters, with 3 billion activated for each token it processes, according to Alibaba, though Hugging Face puts the latter figure at approximately 3.8 billion.

As with its larger Max sibling, the model incorporates additional parameters dedicated to N-gram embeddings — some 20 billion in this instance. Factoring in another 2 billion parameters for multi-token prediction (MTP) brings the overall parameter count to around 57 billion.

According to [benchmark results published by Alibaba](https://huggingface.co/Qwen/Qwen4-35B-A3B), Qwen4-35B-A3B matches or outperforms the company’s previous-generation dense [Qwen3.8-27B model](https://thenewstack.io/qwen38-27b-local-inference/) across a range of evaluations, while also surpassing the considerably larger Qwen3.8-Flash-Next on several benchmarks.

On DeepSWE v1.1, which assesses AI agents’ software engineering capabilities, Qwen4-35B-A3B scored 61.8 compared with 58.7 for Qwen3.8-Flash-Next and 42.2 for Qwen3.8-27B. The new model also performed better than both on AutomationBench-AA, which evaluates agents on business automation tasks.

Qwen3.8-Flash-Next retained an advantage on several other benchmarks, however, including Terminal-Bench 4.1 and FrontierCode-AA 2.0.

![Qwen4-35B-A3B benchmark results](https://cdn.thenewstack.io/media/2026/12/bbcb270e-qwen-frontier-list-benchmarks-1024x499.png)

*Qwen4-35B-A3B compared with Qwen3.8-Flash-Next, Qwen3.8-27B and Inkling2 Mini.*

## A voracious appetite for tokens

Independent [testing by Artificial Analysis](https://artificialanalysis.ai/models/qwen4-35b-a3b) offers further evidence of the new model’s capabilities, awarding Qwen4-35B-A3B a score of 25 on its Intelligence Index when configured to use its highest reasoning setting. That puts it first among 17 evaluated open-weight models with between 4 billion and 40 billion main model parameters, with a score more than double the group’s median of 11.

However, the model generated some 175 million output tokens across Artificial Analysis’s evaluations, around 82% more than the median of 95.9 million and more than any of the 15 other models ranked for verbosity in its class.

That high token consumption is also apparent when comparing Qwen4-35B-A3B with some of the industry’s leading proprietary models. On a per-task basis, it generated a weighted average of 205,000 output tokens, including 160,000 reasoning tokens. That’s nearly twice as many output tokens as Alibaba’s flagship Qwen4-Max and five times as many as [OpenAI’s GPT-6.2 Astra](https://thenewstack.io/astra-hides-coding-failures/) at its highest reasoning setting.

![Output Tokens per Intelligence Index Task](https://cdn.thenewstack.io/media/2026/12/50e89d01-outputtokensperintelligencetask-1024x548.png)

*Qwen4-35B-A3B uses an average of 205,000 output tokens per task, including 160,000 reasoning tokens.*

Such verbosity has implications for developers deploying AI agents in production, where generating more tokens can increase computational costs and reduce the number of tasks that can be handled with a given amount of computing resources. This is particularly relevant for developers running models on their own hardware, where they bear the computational cost directly.

Qwen4-35B-A3B is already [available through Vercel’s AI Gateway](https://vercel.com/ai-gateway/models/alibaba/qwen4-35b-a3b), with the company highlighting several efficiency improvements over earlier generations of Qwen models.

In a [blog post](https://vercel.com/changelog/qwen4-35b-a3b-now-available-on-ai-gateway), Vercel’s [Jerilyn Zheng](https://www.linkedin.com/in/jerilynzheng/) and [Zachary Chen](https://www.linkedin.com/in/zypx/) note that the model’s combination of linear and sparse attention mechanisms reduces the computational and memory overhead associated with processing large amounts of information, which they say “suits long documents, large codebases, and long-running agent sessions.”

They also highlight improvements in the model’s reasoning efficiency.

“Thinking is more concise than in earlier Qwen models, so tasks finish in fewer tokens,” they write.

That may seem at odds with the other findings, but Vercel is describing improvements relative to earlier Qwen models. Artificial Analysis’s figures show that, whatever gains Alibaba has made over previous generations, the new model remains particularly verbose relative to its peers when operating at its highest reasoning setting.

For developers accessing the model through an API, however, Alibaba’s pricing helps offset that additional token usage. At $0.06 per million input tokens and $0.36 per million output tokens, Qwen4-35B-A3B costs an average of $0.55 per task across Artificial Analysis’s evaluations. That compares with $3.27 for Alibaba’s flagship Qwen4-Max model.

There are models that score higher on the Intelligence Index while costing less per task, however, including OpenAI’s [GPT-6 Luna](https://thenewstack.io/openai-gpt-6-sol-luna-release/) and [Xiaomi’s MiMo-V2.6-Pro](https://thenewstack.io/xiaomi-mimo-vs-6-open-source/), according to Artificial Analysis.

With an output speed of 218 tokens per second, Qwen4-35B-A3B takes an estimated 15.7 minutes per task, in line with the median for comparable models.

![Qwen4-35B-A3B scores 25 on Artificial Analysis's Intelligence Index at $0.55 per task.](https://cdn.thenewstack.io/media/2026/12/57280f90-intelligence-index-vs.-cost-per-task-1024x672.png)

*Qwen4-35B-A3B scores 25 on Artificial Analysis’s Intelligence Index at an average cost of $0.55 per task.*

## Waiting for Qwen4-27B

While the arrival of the first open-weight Qwen4 incarnation fulfills Alibaba’s promise to make smaller models in the family available for download, [some in the community](https://x.com/harshvdev/status/2128722912555507869?a=5IvTS5BSmRURP7InvzM&s=20) are [already looking ahead](https://x.com/HenryAILab/status/2128763495172784515?a=0nbrx1--OXq3mevw64A&s=20) to the next release, with [discussions on Reddit](https://www.reddit.com/r/LocalLLaMA/comments/1ycjqla/qwen427b_might_be_out_soon/) pointing to references to a Qwen4-27B model in [Hugging Face’s Transformers documentation](https://huggingface.co/docs/transformers/main/en/model_doc/qwen4).

There is precedent here, of course. Alibaba released Qwen3.8-27B back in August, offering developers a dense multimodal model with adjustable reasoning capabilities that could be deployed on their own hardware.

A dense 27B model would give developers an alternative to the MoE architecture of Qwen4-35B-A3B, potentially requiring less memory to run locally. However, Alibaba has yet to formally announce such a model.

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
Evaluation & Observabiity](https://roadmap.sh/ai-engineer?utm_source=the+new+stack&utm_medium=referral&utm_campaign=roadmap-card&utm_content=alibaba-qwen4-open-weights)

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://thenewstack.io/wp-content/uploads/2026/02/bd93adde-cropped-9c2ecfc5-a-600x600.jpg)

Paul is an experienced technology journalist covering some of the biggest stories from Europe and beyond, most recently at TechCrunch where he covered startups, enterprise, Big Tech, infrastructure, open source, AI, regulation, and more. Based in London, these days Paul...

Read more from Paul Sawers](https://thenewstack.io/author/paul-sawers/)