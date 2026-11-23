![Sam Altman, OpenAI CEO](https://cdn.thenewstack.io/media/2026/03/f7a6563d-screenshot-2026-03-04-at-14.29.48-1024x585.png)

**OpenAI spent approximately $1.2 million in API costs** to generate working exploits for 948 Linux kernel vulnerabilities. At *The New York Times’* DealBook Summit on Wednesday, CEO Sam Altman pointed to those results as an example of what developers could accomplish by spending substantially more on compute to solve difficult engineering problems.

“Apply that to optimizing your code, apply that to solving other hard problems. All that’s coming,” Altman says, appearing alongside OpenAI President [Greg Brockman](https://www.linkedin.com/in/thegdb/).

The Linux research is part of OpenAI’s broader investment in compute-intensive AI, which includes custom chips, infrastructure, and an agent platform that Altman wants developers to use. He believes the biggest constraint on what these systems can accomplish will be the compute available to run them.

## Hunting kernel bugs at scale

In a November 4 technical report titled “A thousand fewer paths to root,” OpenAI says its automated pipeline [reproduced 1,724 vulnerabilities](https://openai.com/index/a-thousand-fewer-paths-to-root/), then generated working exploits for more than half of them.

The agents searched for vulnerabilities, but also, reproduced bugs, tested whether they could be exploited, and wrote patches. Human security researchers reviewed the findings before sending them to Linux kernel maintainers, though OpenAI’s reported numbers do not mean all 948 vulnerabilities have been independently verified or fixed.

The company says the roughly $1.2 million in API spending represents an upper bound because the team had not optimized its harness for cost efficiency.

The results demonstrate how much engineering work agents can perform when given substantial inference budgets. OpenAI is also developing [long-running agents that can consume thousands of dollars in compute per day](https://thenewstack.io/openai-agents-api-compute/).

## OpenAI wants to own the AI stack

“I think we are set up to be like vertically integrated, to deliver the best thing across all the ways people need to use it, and we’re thrilled for people to build very successful businesses on top of us,” Altman says.

OpenAI has spent months investing across custom silicon, computing infrastructure, frontier models, and an agent platform designed to serve consumers and enterprises. The company has also moved [further down the stack with its own silicon](https://thenewstack.io/openai-jalapeno-custom-chip/).

> “We are the only company that has the entire intelligence stack.”

Altman made a broader claim about OpenAI’s position in the industry. “We are the only company that has the entire intelligence stack,” he says.

## A custom chip for inference

OpenAI’s custom Jalapeño inference chip is already in development, with [early reported benchmarks](https://thenewstack.io/openai-jalapeno-inference-chip/) showing gains in throughput per watt and token latency. At DealBook, Altman made an even bigger claim about its potential.

> “We have our own chip coming, which is I think going to be the best inference chip in the industry.”

“We have our own chip coming, which is I think going to be the best inference chip in the industry,” Altman says.

The company also wants to bring more of its software offerings together.

“My focus and our focus on product’s been to have one agentic platform that you’re getting everyone to use,” Altman says.

Altman did not announce changes to OpenAI’s developer APIs or restrictions on third-party applications, and he offered few technical details about how the proposed platform would operate.

## Compute is the real limiter

Altman believes AI models will become essential to running businesses, but how much companies can do with them will depend on the compute they can access. Recent [coding-agent harness comparisons](https://thenewstack.io/coding-agent-harness-costs/) have shown how much execution costs can vary depending on the software surrounding a model.

> “I think that the biggest limiter really just will be compute.”

“I think that the economy again is going to be massively accelerated through this technology,” he says. “I think that the biggest limiter really just will be compute.”

The post [OpenAI spent $1.2 million finding nearly 1,000 Linux security flaws. Sam Altman says this is just the beginning.](https://thenewstack.io/openai-entire-ai-stack/) appeared first on [The New Stack](https://thenewstack.io).