![Two red 3D rings side by side, each holding a small sphere inside, on a matching red-orange background](https://cdn.thenewstack.io/media/2026/12/63477dc9-point-normal-6fhd_eqhwjm-unsplash-1024x576.jpg)

**Alibaba released [Qwen4-35B-A3B](https://thenewstack.io/alibaba-qwen4-open-weights/)** last week, [announced Qwen3.8 in July](https://thenewstack.io/alibaba-qwen-anthropic-fable/), and released Qwen3.8-27B in August. Now the company says Qwen4-35B-A3B performs as well as or better than that model on all but one of its launch benchmarks. On DeepSWE, a coding benchmark, Alibaba reports that Qwen4-35B-A3B scored 61.8 and Qwen3.8-27B scored 42.2.

Qwen4-35B-A3B is an open-weights model, so developers can download it and run it on their own machines if they have enough memory (about 24GB for a compressed, quantized version). Since I only have 16GB, I ran Qwen4-35B-A3B through an API service.

Through an API, Qwen4-35B-A3B’s list price is lower than Qwen3.8-27B’s. OpenRouter lists $0.06 per million input tokens and $0.36 per million output tokens for Qwen4-35B-A3B, and $0.425 and $2.55 for Qwen3.8-27B.

> But we’ve seen many times that lower prices don’t always translate to a lower bill.

But we’ve seen many times that [lower prices don’t always translate to a lower bill](https://thenewstack.io/claude-fable-5-2-vs-gpt-6-astra/). When Artificial Analysis tested Qwen4-35B-A3B alongside other open-weights models of a similar size, it wrote about 175 million output tokens, roughly 82% more than the group’s median.

With both models launching within the same six months, I wanted to see whether Qwen4-35B-A3B really offers benefits over Qwen3.8-27B, or if Alibaba just wanted extra press before year’s end. I tested both models head-to-head on OpenRouter and tracked accuracy, speed, token use, and cost.

## The tests

I ran both models through OpenRouter on Alibaba’s servers. I first checked each test’s difficulty with OpenAI’s GPT-5. Here are the tests, with GPT-5’s score for reference.

* **Feature building (400 points)** – I wrote five tasks inside jmespath.py, an open-source library for querying JSON. Four tasks add features to its query language, and the fifth builds a tool that turns the library’s internal syntax trees back into text. This is the same test I used in my [Ergo stories](https://thenewstack.io/amazon-ergo-vs-claude-opus-5-5/). *GPT-5 scored 319*
* **Fix real bugs (67 points)** – I undid 13 recent bug fixes in SQLGlot, an open-source tool that translates SQL between databases, and asked each model to fix them again. This test is also from my [Ergo stories](https://thenewstack.io/amazon-ergo-vs-chatgpt-astra/). *GPT-5 scored 7*
* **Speed up slow code (no top score)** – Each model got a six-stage data pipeline that ran slowly and had to speed it up without changing its output. *GPT-5 scored 340.7*

### Feature building

Alibaba’s DeepSWE numbers put the new model almost 20 points ahead on work like this test. Though that lead didn’t show up here, with Qwen3.8-27B scoring 395 and Qwen4-35B-A3B scoring 393, the way the models handled this task shows me how that could have happened on a harder, lab-based test.

> Qwen4-35B-A3B finished in less time because it spent more time planning changes before it touched the code.

Qwen4-35B-A3B finished in 109 turns, and Qwen3.8-27B took 396. Late in its run, Qwen3.8-27B took a trial-and-error approach. It changed the code 110 times because it would write something, test it, and then go back and fix what didn’t work. Qwen4-35B-A3B finished in less time because it spent more time planning changes before it touched the code. It only had to change the code 25 times.

Qwen3.8-27B was more careful and didn’t break anything the library could already do, but it got two checks wrong on the new features. Qwen4-35B-A3B got all of those right but broke one of the library’s existing features. On accuracy, this test is a toss-up, but on longer, harder tests, Alibaba’s benchmarks say Qwen4-35B-A3B pulls ahead, and planning before it writes could be the reason.

On cost, Qwen4-35B-A3B was significantly cheaper. Not only was the list price lower, but it also used less than half the amount of tokens Qwen3.8-27B did.

*The numbers*

* **Qwen4-35B-A3B**: 109 turns, 21,843,176 in, 296,997 out (243,653 reasoning), $0.23, 3,549 s.
* **Qwen3.8-27B**: 396 turns, 172,617,134 in, 676,270 out (515,308 reasoning), $21.13, 22,639 s.

### Fix real bugs

This is the only test where one model finished more than 5 points ahead. Qwen4-35B-A3B scored 31, and Qwen3.8-27B scored 25, which aligns with Alibaba’s benchmarks. The lead is smaller than the score makes it look, though, because all 6 points came from the same bug. Qwen4-35B-A3B almost fixed it, but Qwen3.8-27B didn’t come close. The two models earned the same number of points on the other 12 bugs.

Neither model did well on this work. Both fully fixed 2 of the 13 bugs, and on most of the rest, they fixed the example from the bug report without fixing the other cases the same bug affects. I wouldn’t trust either model with work like this.

While I wouldn’t recommend either model for real bug fixes, Qwen4-35B-A3B was significantly cheaper, so if you had to use one, it should be Qwen4-35B-A3B.

*The numbers*

* **Qwen4-35B-A3B**: 353 turns, 51,412,211 in, 254,328 out (198,401 reasoning), $0.29, 4,260 s.
* **Qwen3.8-27B**: 466 turns, 70,291,995 in, 247,601 out (175,577 reasoning), $8.07, 9,551 s.

### Speed up slow code

I like this test because there’s no max score, which gives a stronger model a real chance to pull ahead. That didn’t happen here. Qwen4-35B-A3B scored 442.2, and Qwen3.8-27B scored 439.7.

Both models took a pipeline that ran for about 114 seconds and got it to finish in under a second, and neither one changed what the pipeline produces. Both were careful about it, too. Each wrote its own tests that ran random data through the original and new code to make sure the results still matched. I would trust them both on this kind of work.

*The numbers*

* Qwen4-35B-A3B: 81 turns, 6,263,083 in, 108,501 out (69,986 reasoning), $0.07, 2,063 s.
* Qwen3.8-27B: 51 turns, 3,150,137 in, 85,021 out (59,849 reasoning), $0.60, 2,255 s.

## Results

|  |  |  |
| --- | --- | --- |
|  | **Qwen4-35B-A3B** | **Qwen3.8-27B** |
| Feature building (400 points) | 393 | 395 |
| Fix real bugs (67 points) | 31 | 25 |
| Speed up slow code (no top score) | 442.2 | 439.7 |
| Total tokens in | 79,518,470 | 246,059,266 |
| Total tokens out | 659,826 | 1,008,892 |
| Total cost | $0.59 | $29.80 |
| Total time | 9,872 s | 34,445 s |

The two models did almost the same quality of work. The difference is what it takes to get that work: Qwen4-35B-A3B finished in less than a third of the time and cost about 50 times less. Cheaper cache pricing accounts for part of that gap: at OpenRouter’s listed rates, reused input costs $0.003 per million tokens on Qwen4-35B-A3B and $0.085 on Qwen3.8-27B. Those are huge gains, especially with no meaningful performance loss.

### So, what do I think?

If you’re using Qwen3.8-27B through an API, switch to Qwen4-35B-A3B, but not because of the marketed performance gains. Both models were nearly identical in accuracy. What I did see is that Qwen4-35B-A3B does the same work in less than a third of the time and for about 50 times less money. That’s definitely worth the switch.

The post [Qwen4-35B-A3B vs. Qwen3.8-27B: Same scores a third of the time, and a 50x smaller bill](https://thenewstack.io/qwen4-qwen38-coding-comparison/) appeared first on [The New Stack](https://thenewstack.io).