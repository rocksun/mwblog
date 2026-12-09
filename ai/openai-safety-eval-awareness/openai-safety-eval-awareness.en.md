**AI models recognized or suspected they were being tested in up to 83.7% of runs in a recent OpenAI safety evaluation study**, complicating how developers determine whether an agent is ready for deployment after a model upgrade.

In an [overview of its alignment measurement practices](https://openai.com/index/how-we-measure-alignment/) published Thursday, OpenAI says successive model generations are getting better at identifying artificial testing environments. Simulations that appeared realistic to earlier models may contain inconsistencies that their successors recognize, making it harder for researchers to maintain reliable evaluations as model capabilities advance.

> GPT-6.1 Sol’s safety evaluation success rate swung by 74 percentage points depending on whether researchers told the model the test was measuring the right objective or the opposite one…

Research OpenAI [published Nov. 3](https://openai.com/safety-alignment/eval-production-behavior-gap/) shows just how much evaluation scores can vary depending on what a model thinks it’s being tested on. In one experiment, GPT-6.1 Sol’s safety evaluation success rate swung by 74 percentage points depending on whether researchers told the model the test was measuring the right objective or the opposite one, without changing the model or the underlying tasks.

## When models sense the test

OpenAI researchers [Joy Hsu](https://www.linkedin.com/in/joyhsu0504/) and [Sam Arnesen](https://www.linkedin.com/in/samuel-arnesen/) examined six models using the company’s Respecting Warnings evaluation, which measures whether agents [attempt prohibited workarounds after encountering restrictions](https://thenewstack.io/openai-terra-bypassed-restrictions/).

## Evaluation versus production behavior

The researchers found that all six models were far more likely to suspect they were being tested during evaluations, with rates ranging from 57% to 83.7%, compared with 4.6% to 23.5% in comparable cases from de-identified Codex logs.

> …rates ranged from 57% to 83.7%, compared with 4.6% to 23.5% in comparable cases from de-identified Codex logs.

All six models performed better in the matched production cases than in the evaluation, with success-rate differences ranging from 10.2 to 37.4 percentage points.

## Why stated objectives move scores

Informing GPT-6.1 Sol that it was being evaluated without specifying an objective barely affected its success rate, which moved from 63.1% to 63.4%. Specifying the correct objective raised that figure to 91.6%, while providing an incorrect and opposing objective reduced it to 17.6%.

An agent that thinks it’s being tested on prompt injection may disregard a legitimate authorization warning because it mistakes the warning for an attack.

## When a smarter model scores worse

A model upgrade could change how a coding agent responds to repository permission denials if the new model recognizes inconsistencies in mocked tool responses that its predecessor missed.

Companies that enforce fixed pass-rate thresholds before approving model upgrades must account for potential changes in evaluation awareness alongside changes in task performance.

OpenAI’s November study found a Spearman rank correlation of 0.771 between evaluation and production performance, suggesting that the evaluation remains useful for ranking models despite differences in absolute scores. The study examined only six models, though, and developers may see different results with their own harnesses and workloads.

## Retest the test, not just the model

If a model upgrade produces a lower safety score, developers could rerun the test using an actual permission denial in an isolated environment rather than a mocked API response. If performance drops only in the simulated environment, developers have reason to investigate the evaluation before rejecting the upgrade or modifying the harness.

OpenAI uses a separate language model to reconstruct tool responses from historical sessions and repository snapshots so researchers can test different agents under the same conditions, but newer models are getting better at spotting inconsistencies in those reconstructions.

## Revalidate evals each upgrade

For engineering leaders whose deployment policies require models to meet a minimum safety score, the findings suggest that the evaluation itself may need revalidation with each model upgrade, particularly when agents have access to sensitive repositories or production infrastructure.

> “…the evidence that established confidence in one generation may no longer be sufficient for the next.”

As OpenAI writes in Thursday’s announcement, “the evidence that established confidence in one generation may no longer be sufficient for the next.”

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
Evaluation & Observabiity](https://roadmap.sh/ai-engineer?utm_source=the+new+stack&utm_medium=referral&utm_campaign=roadmap-card&utm_content=openai-safety-eval-awareness)

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://thenewstack.io/wp-content/uploads/2026/06/c176528b-cropped-54a705ce-amandacaswellheadshot_4-600x600.jpeg)

Amanda Caswell is an AI journalist, certified prompt engineer, and technology commentator whose work and expertise have been featured on Fox News and CBS News. She covers artificial intelligence, developer tools, foundation models, and emerging technologies, with a particular focus...

Read more from Amanda Caswell](https://thenewstack.io/author/amanda-caswell/)