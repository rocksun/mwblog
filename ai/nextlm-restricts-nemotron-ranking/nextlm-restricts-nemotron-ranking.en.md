![Drawing of robot tired and breaking down](https://cdn.thenewstack.io/media/2026/12/4d616639-je-design-ytrtsn23m8y-unsplash-1-1024x576.jpg)

**When NextLM tried replacing its existing prospect ranker with Nvidia’s [Nemotron 3.5 Super VL](https://thenewstack.io/nvidia-nemotron-4-models/)**, ranking performance deteriorated. Rather than abandoning the larger model, the startup limited its use to a review band covering approximately 15% of prospects and imposed deterministic constraints on its ability to alter the original ranking.

> “The pattern that held up is a cheap full-batch ranker plus an expensive model confined to the decision boundary.”

“The pattern that held up is a cheap full-batch ranker plus an expensive model confined to the decision boundary,” [Chris Anzalone](https://www.linkedin.com/in/chrisanz19/), NextLM’s co-founder and CEO, tells *The New Stack.*

The resulting architecture powers [Savant 4.0](https://nextlm.ai/articles/nvidia-nemotron-super-vl-savant), released Thursday and developed with early access to Nvidia’s Nemotron 3.5 Super VL.

The company says that the new version captures 28.55% of eventual buyers within the top decile of its prospect ranking, up from 24.6% in the previous version, representing a 16.1% relative improvement.

NextLM’s benchmark is specific to prospect ranking, so its results have limited value when comparing [general-purpose frontier models](https://thenewstack.io/ai-factories-are-among-the-most-complex-systems-ever-built-nvidia-and-palantir-turn-nvidias-supply-chain-into-a-proving-ground-for-sovereign-ai/). Developers may find more value in the company’s method for determining when a larger model should intervene and how much control it should have over the final output.

## How the cascade works

NextLM’s incumbent structured ranker scores every prospect within a business, using deterministic tie-breaking and rounding up to establish a fixed top-decile workload.

Nemotron uses a rank-256 LoRA with a scalar head to score prospects between the 5% and 20% positions in the original ranking.

> “The reorder that can change who gets seller attention is tighter than that: ±40 rows around the cutoff, intersected with the band. The direct Super overlay changes at most two people per business.”

“The reorder that can change who gets seller attention is tighter than that: ±40 rows around the cutoff, intersected with the band. The direct Super overlay changes at most two people per business,” Anzalone says.

## A tight reordering window

When Super’s score gap is 0.05 or less, the original ranking stands. Within the reordering window, the incumbent ranker retains 75% of the blended score.

## Crediting the right model

NextLM includes an incumbent-only ablation in its experimental search to avoid crediting Nemotron with improvements introduced by refitting the existing system.

> “Across the sealed run, Super on top of the same cascade added two captured positives and removed none.”

“Across the sealed run, Super on top of the same cascade added two captured positives and removed none,” Anzalone says.

At the time of publication, NextLM had not provided the equivalent cascade’s performance score without Nemotron, leaving the larger model’s contribution to the 16.1% improvement unclear.

The company evaluates performance on held-out businesses, weighting each equally and limiting how much ranking performance can decline for any individual business.

## What selective inference costs

Savant 4.0 costs an estimated $0.01 to $0.02 per 1,000 prospects, up to four times what NextLM spends running Savant 3.5. Anzalone attributes $0.004 to $0.010 of that cost to Nemotron. In NextLM’s testing, GPT-5.6 Sol cost $1.70 to score the same number of prospects, though these figures have not been independently verified

Anzalone recommends measuring the gains from changes to the existing pipeline before assessing whether additional inference is worth the cost.

“Keep an incumbent-only ablation in the same search, so a refit is not credited to the large model,” he says.

The post [NextLM switched to a bigger Nvidia AI model — and performance got worse](https://thenewstack.io/nextlm-restricts-nemotron-ranking/) appeared first on [The New Stack](https://thenewstack.io).