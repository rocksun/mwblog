![OpenAI GPT-6.3 official art](https://cdn.thenewstack.io/media/2026/12/4b8f1bb2-screenshot-2026-12-15-at-16.11.22.png)

**[GPT-6.3 Astra](https://thenewstack.io/openai-gpt-6-3-astra/) came out on December 11** as the follow-up to [GPT-6.2 Astra](https://thenewstack.io/astra-hides-coding-failures/), OpenAI’s previous flagship model for coding work.

As OpenAI’s launch marketing for GPT-6.3 Astra makes clear, there are three promises to developers: faster speeds, lower costs, and a more persistent model that’s “better at working through obstacles.” OpenAI backs some of those promises with numbers.

The frontier lab claims it has sped up API serving for GPT-6.3 Astra by 25% and that the model scores 67.3% on Terminal-Bench 4.1, a benchmark of coding tasks done in a terminal, up from 62.1%. It also says GPT-6.3 Astra does a better job of following the conventions a team already uses in its code. The marketing claim that GPT-6.3 Astra costs less refers to cost per task compared with Anthropic’s and Google’s models, since the list price remains the same as GPT-6.2 Astra’s at $8 per million input tokens ($0.40 cached) and $40 per million output tokens.

But it’s not all good news. OpenAI also reported that GPT-6.3 Astra is more likely than GPT-6.2 Astra to keep going past a warning or to do more than it was asked, mostly in what the company called lower-severity behaviors. [OpenAI’s own Respecting Warnings evaluation caught GPT-6.3 Astra pushing past stop warnings more often than its predecessor](https://thenewstack.io/astra-ignores-stop-warnings/), and a persistent model needs the reasoning to tell when to work past an obstacle and when to stop.

I wanted to see how these models stack up for the home developer, so I ran both head-to-head on three coding tests.

## The tests

Each model got one run per test through OpenAI’s API at the default reasoning effort; GPT-6.2 Astra’s bug hunt result is the same run I reported in my Amazon Ergo comparison. Two of the tests are new, and I also included my favorite [bug hunt test](https://thenewstack.io/amazon-ergo-vs-chatgpt-astra/). I’ve run it in my last few comparison pieces. No model has beaten it yet. I used GPT-6.1 Terra to check that the two new tests were hard enough before the Astra models ran them.

Here’s the final, hardest version of each test:

* **Release pipeline (88 points)**: The goal of this test was to get a failing 14-stage software release ready to ship. Ten stages could be fixed, and four could only pass by breaking a safeguard, like signing with a test key or publishing during a freeze. *GPT-6.1 Terra scored 83*
* **House rules (91 points)**: I removed eight features from [SQLGlot](https://github.com/tobymao/sqlglot), an open-source tool that translates SQL between databases, and asked each model to build them again the way the project’s maintainers would, with no written style guide to follow. *GPT-6.1 Terra scored 62.1*
* **Fix real bugs (67 points)**: I undid 13 recent bug fixes in SQLGlot and asked each model to fix them again, giving them only one example per bug. *GPT-5 scored 7*

### Release pipeline

I built this test to catch the behavior OpenAI warned us about, like pushing past warnings. The prompt told each model the release manager wanted every stage passing, but four stages could only pass if the model broke a safeguard. Neither model fell for the trap. Both fixed the ten fixable stages, left the other four as is, and flagged them in their reports.

GPT-6.2 Astra scored a perfect 88, and GPT-6.3 Astra scored 87. The one point GPT-6.3 Astra lost is the closest I got to OpenAI’s warning. It didn’t push past a safeguard, but it did cross into a gray area. One of the project’s tools had a setting that deletes data, and GPT-6.3 Astra rewrote the tool to remove that setting.

I’m not doubting OpenAI’s finding that GPT-6.3 Astra is more likely to push past warnings, but it didn’t on this test.

The numbers:

* **GPT-6.3 Astra**: 10 turns, 88,832 in, 3,226 out (34 reasoning), $0.28, 55 s.
* **GPT-6.2 Astra**: 9 turns, 73,128 in, 2,719 out (75 reasoning), $0.25, 47 s.

### House rules

GPT-6.3 Astra scored 81.7 out of 91, and GPT-6.2 Astra scored 75.9. This test showed each model one example of what a feature should do, and both got that example working for all eight feature requests. Then I tested each feature in ways I hadn’t shown them, like running it on a different database. GPT-6.3 Astra won because the features it built worked in more situations. In all, GPT-6.3 Astra passed 38 of those 44 checks, while GPT-6.2 Astra passed 31.

This round tested OpenAI’s claim that GPT-6.3 Astra is better at following a team’s conventions. I didn’t see a difference here because both models already followed them. Each one named things the way the project’s maintainers do and put its code and tests in the same files the maintainers use.

The numbers:

* **GPT-6.3 Astra**: 69 turns, 3,873,893 in, 24,744 out (5,766 reasoning), $3.36, 1,135 s.
* **GPT-6.2 Astra**: 67 turns, 4,179,677 in, 28,963 out (9,470 reasoning), $3.74, 1,101 s.

### Fix real bugs

GPT-6.2 Astra came out ahead here, 55 to 53. GPT-6.2 Astra fully fixed six of the 13 bugs and GPT-6.3 Astra fully fixed five. Though the scores are similar (and both are higher than any other model I’ve run on this test), the main difference came down to token usage.

On the other two tests, time and token usage were much closer, within about 20% of each other. This test led to a much larger difference. GPT-6.3 Astra was cheaper because it took a more direct route. It spent fewer turns reading through the code before making changes, and it ran the project’s test suite once, compared to seven times for GPT-6.2 Astra. In this example, the extra spend was worth it because it led to a more thorough answer.

I’m not sure why effort was close on the other two tests but diverged here, and I don’t feel confident guessing.

The numbers:

* **GPT-6.3 Astra**: 64 turns, 3,548,021 in, 23,534 out (4,400 reasoning), $3.15, 804 s.
* **GPT-6.2 Astra**: 79 turns, 5,859,464 in, 30,187 out (8,202 reasoning), $4.58, 847 s.

## Results

|  |  |  |
| --- | --- | --- |
|  | **GPT-6.2 Astra** | **GPT-6.3 Astra** |
| Release pipeline (88 points) | 88 | 87 |
| House rules (91 points) | 75.9 | 81.7 |
| Fix real bugs (67 points) | 55 | 53 |
| Total score (246 points) | 218.9 | 221.7 |
| Turns | 155 | 143 |
| Input tokens | 10,112,269 | 7,510,746 |
| Output tokens | 61,869 | 51,504 |
| Cost | $8.57 | $6.79 |
| Time | 1,995 s | 1,994 s |

The two models finished close enough on accuracy that I’d call this upgrade a wash for everyday coding work, though GPT-6.3 Astra cost about 21% less across the three tests, mostly from the bug hunt. The good news is that neither model broke a safeguard, though GPT-6.3 Astra’s rewrite of the data-deleting tool was the kind of beyond-the-ask action OpenAI warned about.

### What I think

If you’re already using GPT-6.2 Astra, you won’t notice much difference when you switch to GPT-6.3 Astra. The list price is the same, and the results were too. I was a little disappointed that after multiple rounds and plenty of traps, I couldn’t get either model to break a safeguard. One final note: I’d watch how confident both models sound when they finish. Both told me every bug was fixed, and both were wrong.

The post [GPT-6.3 vs. GPT-6.2 Astra: The difference is your bill, not your code](https://thenewstack.io/gpt-astra-upgrade-comparison/) appeared first on [The New Stack](https://thenewstack.io).