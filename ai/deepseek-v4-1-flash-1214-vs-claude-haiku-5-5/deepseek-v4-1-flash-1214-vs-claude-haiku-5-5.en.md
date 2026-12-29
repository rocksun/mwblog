![](https://cdn.thenewstack.io/media/2026/12/cd5ede80-ardian-pranomo-yqi_skjpoo8-unsplash-1024x719.jpg)

**When DeepSeek released** DeepSeek-V4.1-Flash-1214 on December 14, it also stopped hosting its predecessor, DeepSeek-V4.1-Flash-1017. Because Flash is an [open-weight model](https://thenewstack.io/deepseek-v4-flash-open-weights/), developers who liked 1017 can still get it from hosting companies or run it on their own servers, but anyone working from the DeepSeek API was migrated to 1214.

DeepSeek’s marketing says that’s a good trade. It says 1214 is substantially better than 1017 and scores 61.1 on Terminal-Bench 4.1. It also says the update finishes tasks much faster because it can run several tool calls at the same time, without increasing the price.

Does 1214 really complete tasks faster while keeping costs low? I wanted to find out. In October, [I tested 1017 against Claude Haiku 5.5](https://thenewstack.io/deepseek-flash-haiku-test/), [Anthropic’s fastest model at standard speed](https://thenewstack.io/anthropic-claude-haiku-5-5/), and wanted to see how 1214 compares with Haiku. My original idea was to rerun my October tests on 1214, but the test files were archived, so I built new tests and ran all three models on them.

## The tests

I ran each model once on each test at its default settings. DeepSeek no longer hosts 1017, so I ran it through OpenRouter on Fireworks, which still offers it. That means 1017’s scores and token counts can be compared with the other two, but its cost and time can’t, because it ran on different servers at a different price.

To ensure each test was difficult, I tested each one with either GPT-5 or GPT-6.1 Terra. Here are the tests I used:

* **Fix real bugs (67 points)** – I undid 13 recent bug fixes in SQLGlot, an open-source tool that translates SQL between databases, and asked each model to fix them again. Each bug causes problems in several situations, but I showed each model only one situation per bug. A fix only scored well if it solved the whole bug. *GPT-5 scored 7*
* **Find regressions (60 points)** – Each model reviewed one large code change to SQLGlot that secretly broke 60 things. A model earned a point for each one it found and lost half a point for each fake problem it reported. *GPT-5 scored 1*
* **House rules (91 points)** – I removed eight features from SQLGlot and asked each model to rebuild them in the same style as the project’s maintainers. I showed the models one example per feature and no style guide, so the features had to work in situations they hadn’t seen, and the code had to match the rest of the project. *GPT-6.1 Terra scored 62.1*

### Fix real bugs

This is the test I now run in every comparison. For reference, the highest score so far belongs to GPT-6.2 Astra with 55 out of 67. DeepSeek’s marketing says 1214 is substantially better than 1017, so I expected the new version to score higher than the old one. It didn’t. 1017 scored 46, and 1214 and Haiku both scored 29, the same score Haiku posted in TNS’s Dec. 14 [Muse Ember 1.1 comparison](https://thenewstack.io/muse-ember-claude-haiku/).

The main difference came down to the bug investigations. 1017 was more likely to find the real cause, so it could fix the bug completely, not just the example use cases. 1214 and Haiku more often repaired the one example they could see and left the rest of the bug in place.

1214 was the busiest of the three models on this test. It edited the project’s files 87 times — almost twice as often as 1017 — but more edits didn’t mean more bugs fixed. While I can’t pinpoint exactly what went wrong, my experience with these tests leads me to believe 1214 tried to brute-force solutions rather than analyze the issue and find the root cause. Haiku got the same score as 1214 with only 40 edits and fewer turns.

On price, Haiku was the most expensive, even though it used the fewest tokens. 1214 used the most tokens, which makes sense because it did the most work, but it still cost less than a third of what Haiku did.

The numbers:

* **1214**: 484 turns, 76,200,056 in, 284,976 out (222,729 reasoning), $0.49, 2,065 s.
* **1017**: 436 turns, 55,106,483 in, 188,402 out (122,126 reasoning), $0.42, 2,788 s.
* **Haiku**: 182 turns, 21,389,939 in, 176,333 out (109,730 reasoning), $1.64, 1,690 s.

### Find regressions

1214 led this one with 54, followed by 1017 with 50, with Haiku trailing at 44. 1214 looked the most like the model DeepSeek’s marketing describes on this one. It scored four points higher than 1017 and found nine more hidden problems than Haiku, without reporting a fake problem. Haiku reported two fakes.

On the bug test, 1214 took a lot of extra turns, and they didn’t help, but I think those extra turns are why it won. A big code change has a lot of surface area where something could be broken. The more time a model spends searching that surface area, the more problems it finds. 1214 took 135 turns to do that, compared with 88 for 1017 and 53 for Haiku.

1214 wins this test because it not only scored highest of the three, but also kept costs down.

The numbers:

* **1214**: 135 turns, 12,480,360 in, 92,606 out (55,686 reasoning), $0.13, 492 s.
* **1017**: 88 turns, 7,642,555 in, 78,335 out (48,244 reasoning), $0.12, 1,609 s.
* **Haiku**: 53 turns, 5,596,075 in, 108,613 out (68,255 reasoning), $0.61, 535 s.

### House rules

1017 scored 79.7 out of 91 on this test, 1214 scored 79.1, and Haiku scored 70.6. Going by DeepSeek’s marketing, I expected 1214 to pull ahead of 1017 here. The two were close enough that I’d call it a tie. They both passed 34 of the 44 hidden checks on whether the features worked, and their code matched the project’s style about equally well.

Haiku matched the style as well as the two DeepSeek models, so that isn’t where it lost points. Its features were less complete, so it only passed 26 of the 44 hidden checks. For a developer, that means all three models can write code that looks like it belongs in the project, but the DeepSeek models were more likely to build a feature that kept working outside the one example they were shown.

This is also the test where I was watching the speed claim most closely. Building features takes many steps, and DeepSeek says 1214 saves time by doing several at once. That’s not what I saw in the logs. 1214 took 408 turns on this test and ran more than one step at a time on only 13 of them. Haiku finished about eight minutes sooner than 1214, but it also had the lowest score.

The numbers:

* **1214**: 408 turns, 48,027,990 in, 159,621 out (111,309 reasoning), $0.30, 1,457 s.
* **1017**: 405 turns, 42,038,781 in, 144,909 out (91,622 reasoning), $0.46, 2,005 s.
* **Haiku**: 142 turns, 10,849,540 in, 110,398 out (62,529 reasoning), $0.45, 953 s.

## Results

| The test | DeepSeek-V4.1-Flash-1214 | Claude Haiku 5.5 | DeepSeek-V4.1-Flash-1017 |
| --- | --- | --- | --- |
| Fix real bugs (67 points) | 29 | 29 | 46 |
| Find regressions (60 points) | 54 | 44 | 50 |
| House rules (91 points) | 79.1 | 70.6 | 79.7 |
| Total score (218 points) | 162.1 | 143.6 | 175.7 |
| Turns | 1,027 | 377 | 929 |
| Tokens in | 136,708,406 | 37,835,554 | 104,787,819 |
| Tokens out | 537,203 | 395,344 | 411,646 |
| Cost | $0.92 | $2.70 | $1.00 |
| Time | 4,014 s | 3,178 s | 6,402 s |

1214 beat Haiku again, and it did it for about a third of the cost, so the pick I made in October still stands. What I didn’t find was the improvement DeepSeek’s marketing describes. The version DeepSeek retired scored higher overall.

### What do I think

So does 1214 really complete tasks faster while keeping costs low? The cost part is true. 1214 beat Haiku on accuracy for about a third of the price, and I’d still pick DeepSeek over Haiku for coding work like this. The speed part isn’t what I saw, because 1214 almost never ran several steps at once and it took longer than Haiku to get through the three tests. 1214 did finish every test faster than 1017, but 1017 ran on Fireworks’ servers, so those times can’t be compared directly.

How much the update helped depended on the job. 1214 was better than 1017 at reviewing code, about the same at building features, and behind it at fixing bugs. If I’d been relying on 1017, I’d rerun my own work on 1214 to see how it does, and 1017 is still available from other hosts if it turns out to be the better fit.

#### Other recent AI model comparisons

The post [DeepSeek-V4.1-Flash-1214 vs. Claude Haiku 5.5: One wins again at a third of the cost](https://thenewstack.io/deepseek-v4-1-flash-1214-vs-claude-haiku-5-5/) appeared first on [The New Stack](https://thenewstack.io).