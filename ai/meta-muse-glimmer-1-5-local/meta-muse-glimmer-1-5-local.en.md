![](https://cdn.thenewstack.io/media/2026/12/e01107de-muse_glimmer_1.5_blogheader-1024x576.png)

On Friday, Meta launched [Muse Glimmer 1.5](https://research.meta.ai/blog/muse-glimmer-1-5), a new dense 30B open-weight model that easily outperforms recent Chinese models in its class, while also still being small enough to run on a single high-end consumer GPU like an RTX 4090 or on 32GB M4 and M5 Macs.

What maybe stands out more, though, is that its coding performance — at least on the standard benchmarks — is up there with models like Claude Haiku 5.5 and OpenAI’s GPT-6 Luna.

Like its predecessor, Glimmer 1.5 is available under the permissive Apache 2.0 license. Developers can download the model from [Hugging Face](https://huggingface.co/meta-models?utm_source=chatgpt.com) and [Meta’s developer portal](https://dev.meta.ai/), both in full precision and in two 4-bit quantized versions. The model is natively multimodal and can handle both image and video inputs.

Meta says the new model “achieves best-in-class agentic and coding performance on a Mac or PC with a single consumer GPU.” On the benchmarks Meta provided, Glimmer 1.5 at its xhigh reasoning setting easily beats Qwen4-35B-A3B and Inkling 2 Mini, the open 26.4B model from Thinking Machines, on virtually every benchmark.

## A leap in coding performance

It’s also a huge step up from Muse Glimmer 1.0, which launched four months ago.

While Glimmer 1.0 scored a rather sad 4.4 on the DeepSWE 1.1 benchmark, for example, the new model now scores 74.1. Qwen4-35B-A3B scores 63.0 here, while Inkling 2 Mini scores 48.2. On FrontierCode-AA 2.0, Glimmer 1.5 now scores 26.2, while Glimmer 1.0 was at 1.3.

It’s worth noting that Meta tested Glimmer 1.0 at its high reasoning setting and Glimmer 1.5 at xhigh.

![](https://cdn.thenewstack.io/media/2026/12/82e5d365-artificial-analysis-intelligence-index-vs.-output-tokens-1024x608.png)

AA Index vs. Output Tokens. Credit: Meta.

On [Artificial Analysis’ Intelligence Index](https://artificialanalysis.ai/models?utm_source=chatgpt.com), Glimmer 1.5 (at xhigh) scores a 34, up from 6 for Glimmer 1.0. That puts it not too far behind models like Amazon’s much larger Ergo model (at 38) and Mistral 5 Flash (40 points at max reasoning), and right in line with Mistral 5 Nano (36) and Claude Haiku 5.5 (37), both at max reasoning.

What’s maybe even more interesting here is that Glimmer 1.5 used about 89 million output tokens to complete the Artificial Analysis benchmark suite, compared with about 175 million for Qwen4-35B-A3B and 172 million for Amazon’s Ergo.

## Glimmer vs. Claude Haiku

On Terminal-Bench 4.1, Glimmer 1.5 actually beats both Claude Haiku 5.5 (34.9 vs. 33.3) and OpenAI’s GPT-6 Luna (12.6), even with both of these models at their highest reasoning settings.

On FrontierCode-AA 2.0, it also narrowly beats Luna (26.2 vs. 25.2), though Haiku 5.5 still has a comfortable lead here at 34.9. For comparison, OpenAI’s latest flagship model, GPT-6.3 Astra, scores 66.2 on Terminal-Bench and 48.4 on FrontierCode at max reasoning.

And while Meta doesn’t include the individual benchmarks for its Muse Spark Open model — with 816 billion parameters (and 42 billion active ones) — that model only scored 25 on the AA Intelligence Index. On Terminal-Bench 4.1, it scored only 8.1, and on FrontierCode-AA 2.0, it scored 7.6 (both at xhigh reasoning).

![](https://cdn.thenewstack.io/media/2026/12/3de2bc4b-eval-table-913x1024.png)

Meta Muse Glimmer 1.5 benchmarks. Credit: Meta.

For an open model you can run locally, to compete with the likes of Claude Haiku 5.5 and GPT-6 Luna is quite the achievement.

## Running Muse Glimmer 1.5 locally

The model is launching with two quantized checkpoints for running locally (INT4 and NVFP4). To run the model efficiently on this local hardware, Meta is also launching a new inference engine (dubbed muse-inference) for Apple Silicon, Nvidia, and AMD GPUs.

![](https://cdn.thenewstack.io/media/2026/12/337a3862-support-for-4-bit-quantized-deployment-1024x641.png)

Where Muse Glimmer 1.5 runs. Credit: Meta.

For an Apple M5 Max machine, Meta expects the model to run inference at roughly 50 tokens per second. On an Nvidia RTX 5090, that number goes up to about 250 tokens per second. Even with 128,000 tokens of input, Meta says the model can still generate between 160 and 180 tokens per second on the 5090.

To achieve these speeds, Meta is also releasing a set of small DFlash-2 draft models for speculative decoding. These smaller models essentially predict the next few tokens, which the larger model can then verify in parallel.

What’s maybe most impressive here is that thanks to some additional optimizations, including a 4-bit quantized KV cache, Glimmer 1.5 can handle a context window of a million tokens on a machine with only 32GB of memory.

Even on an RTX 4090 with its 24GB of memory, the model can still handle 512,000 tokens of context, or the full million if you offload the vision encoder to the CPU.

Getting started with the new model and inference engine is a matter of running three commands, Meta says.

![](https://cdn.thenewstack.io/media/2026/12/db79c535-screenshot-2026-12-18-at-11.56.35-am-1024x214.png)

Muse Glimmer 1.5 terminal commands. Credit: Meta.

Once installed, muse-inference starts a local HTTP server that developers can point their existing AI applications at. It supports tool calling and multiple sessions.

Developers can also use Glimmer 1.5 with llama.cpp and ExecuTorch, serve it with vLLM and SGLang, and fine-tune it with TorchTitan.

Maybe given the recent discussions around AI safety and open-weight models, Meta also notes that “American open source AI can help entrepreneurs build the next generation of businesses by lowering barriers to entry, giving developers more control over deployment, and enabling wider scrutiny of the models they build on.”

The company says the new model was post-trained to “meet a strong safety bar” and evaluated based on its [Meta Superintelligence Scaling Framework](https://research.meta.ai/blog/developing-capable-models-responsibly).

The post [Meta’s Muse Glimmer 1.5 lets you run a Haiku-level coding model locally on your Mac](https://thenewstack.io/meta-muse-glimmer-1-5-local/) appeared first on [The New Stack](https://thenewstack.io).