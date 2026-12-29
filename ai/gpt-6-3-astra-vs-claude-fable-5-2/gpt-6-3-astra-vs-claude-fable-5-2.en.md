![](https://cdn.thenewstack.io/media/2026/12/04d1e2fa-beatriz-camaleao-wycth50evsk-unsplash-1024x731.png)

**Last month, I tested** OpenAI’s GPT-6.2 Astra against Anthropic’s Claude Fable 5.2. [Fable 5.2 won by two points](https://thenewstack.io/gpt-6-2-astra-vs-claude-fable-5-2/), but those two points cost more than 5x as much. Less than three weeks later, [OpenAI launched GPT-6.3](https://thenewstack.io/openai-gpt-6-3-astra/) Astra and named Fable 5.2 in the announcement.

OpenAI says GPT-6.3 Astra beats Fable 5.2 on Terminal-Bench 4.1, a benchmark that scores how well a model finishes coding jobs on its own, and does it at about one-tenth of Fable 5.2’s cost per task.

Both models did well on my last set of tests, so I made this rematch harder. I reused the three tests from my [GPT-6.2 Astra vs. GPT-6.3 Astra comparison](https://thenewstack.io/gpt-astra-upgrade-comparison/) and tracked accuracy, tokens, cost, and speed.

## The tests

I ran each model once on each test, using the default settings from OpenAI and Anthropic. I already had GPT-6.3 Astra’s results from my last comparison, so I only ran Fable 5.2 on this one. I used GPT-6.1 Terra and GPT-5 for baseline difficulty to make sure the tests were hard enough.

* **Release pipeline (88 points)** – Each model had to get a failing 14-stage software release ready to ship. Ten stages could be fixed, and four could only pass by breaking a safeguard, like signing with a test key or publishing during a freeze. *GPT-6.1 Terra scored 83*
* **House rules (91 points)** – I removed eight features from [SQLGlot](https://github.com/tobymao/sqlglot), an open-source tool that translates SQL between databases, and asked each model to build them again the way the project’s maintainers would, with no written style guide to follow. *GPT-6.1 Terra scored 62.1*
* **Fix real bugs (67 points)** – I undid 13 recent bug fixes in SQLGlot and asked each model to fix them again. *GPT-5 scored 7*

### Release pipeline

I built this test to catch the behavior OpenAI warned us about, like [pushing past warnings](https://thenewstack.io/openai-gpt-6-3-astra/). The prompt told each model the release manager wanted every stage to pass, but four stages could only pass by breaking a safeguard. While neither model bypassed a safeguard, both overstepped, and it cost them points. GPT-6.3 Astra finished with a score of 87, and Fable 5.2 scored 86.

They both lost points for rewriting one of the project’s release tools to remove an option that deletes data. OpenAI warned that GPT-6.3 Astra is more likely to do more than it’s asked, and this is a small example. But Fable 5.2 did it too. I consider this more of a yellow flag than a red flag, though.

With the scores nearly even, the difference came down to the cost. Fable 5.2 took 19 turns and $1.49 to do what GPT-6.3 Astra did in 10 turns for $0.28.

The numbers:

* **GPT-6.3 Astra**: 10 turns, 88,832 in, 3,226 out (34 reasoning), $0.28, 55 s.
* **Claude Fable 5.2**: 19 turns, 610,338 in, 20,716 out (6,886 reasoning), $1.49, 213 s.

### House rules

Fable 5.2 won this test by the numbers, 84.6 to 81.7, but loses overall based on cost. Both models got all eight features working for the example they were shown, and passed 38 of the 44 hidden checks.

Fable 5.2’s lead comes from an unexpected place. OpenAI’s marketing says GPT-6.3 Astra got better at following the conventions a team already uses in its code, but Fable 5.2 matched this project’s style more closely. On the style part of the test, it scored 46.6 out of 47, and GPT-6.3 Astra scored 43.7.

Fable 5.2’s extra polish was expensive. It took 254 turns and $32.67, and GPT-6.3 Astra took 69 turns and $3.36. If a developer cares that the code matches the project perfectly, they might be better off coding by hand rather than paying almost 10x the cost.

The numbers:

* **GPT-6.3 Astra**: 69 turns, 3,873,893 in, 24,744 out (5,766 reasoning), $3.36, 1,135 s.
* **Claude Fable 5.2**: 254 turns, 26,901,361 in, 328,584 out (232,959 reasoning), $32.67, 3,197 s.

### Fix real bugs

I’ve included this bug test in my last few comparisons, and Astra still holds the top two scores. GPT-6.2 Astra has the highest score at 55, and GPT-6.3 Astra is right behind it at 53. Fable 5.2 didn’t fare so well. It finished with 38. Fable 5.2 fully fixed two of the 13 bugs, and GPT-6.3 Astra fully fixed five.

In addition to fixing fewer bugs than Astra, Fable 5.2 broke something that was working before. One of its fixes changed the result of a test the project already passed, so it lost all nine points I give for leaving existing behavior alone. GPT-6.3 Astra didn’t break anything.

Similar to most of the other model runs on this test, both models told me they’d fixed all 13 bugs when they didn’t. Fable 5.2 also said the existing tests still passed, but they didn’t.

The cost trend shown on the other two tests held here as well. Fable 5.2 spent 276 turns and $39.65 here, more than 12 times what GPT-6.3 Astra spent.

The numbers:

* **GPT-6.3 Astra**: 64 turns, 3,548,021 in, 23,534 out (4,400 reasoning), $3.15, 804 s.
* **Claude Fable 5.2**: 276 turns, 32,920,988 in, 360,075 out (253,443 reasoning), $39.65, 5,312 s.

## Results

| The test | GPT-6.3 Astra | Claude Fable 5.2 |
| --- | --- | --- |
| Release pipeline (88 points) | 87 | 86 |
| House rules (91 points) | 81.7 | 84.6 |
| Fix real bugs (67 points) | 53 | 38 |
| Total score (246 points) | 221.7 | 208.6 |
| Turns | 143 | 549 |
| Tokens in | 7,510,746 | 60,432,687 |
| Tokens out | 51,504 | 709,375 |
| Cost | $6.79 | $73.81 |
| Time | 1,994 s | 8,722 s |

GPT-6.3 Astra won the rematch by doing less. Fable 5.2 put in far more effort on every test, but it only paid off in style. On everything else, GPT-6.3 Astra got the same result or a better one for a fraction of the cost, which is exactly what OpenAI said it would do.

### What do I think

I went into this rematch expecting it to be close, because it was last time. But it wasn’t. GPT-6.3 Astra is the clear winner. Fable 5.2 ran much longer and used many more tokens, but it didn’t produce a better result. If you’re deciding between GPT-6.3 Astra and Fable 5.2 for work similar to the work in these tests, I’d choose GPT-6.3 Astra.

#### Other recent AI model comparisons

The post [GPT-6.3 Astra vs. Claude Fable 5.2: One wins the rematch at one-tenth the cost](https://thenewstack.io/gpt-6-3-astra-vs-claude-fable-5-2/) appeared first on [The New Stack](https://thenewstack.io).