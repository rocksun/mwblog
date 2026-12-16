![A stack of paper bank notes and coins.](https://cdn.thenewstack.io/media/2026/12/6f3658d2-summertime-flag-0taad0nhz6q-unsplash-1024x607.png)

One of the recurring themes in the AI industry in 2026 has been the [growing competition between](https://thenewstack.io/glm54-vs-sonnet55-coding/) open-weight models [from China’s leading AI labs](https://thenewstack.io/alibaba-qwen4-open-weights/), and their closed counterparts from Anthropic, OpenAI, *et al*.

As *The New Stack* has reported throughout 2026, Chinese models have come to [dominate open-weight model downloads](https://thenewstack.io/china-leads-open-ai-models/). More broadly, open-weight models [have grown to account](https://thenewstack.io/open-weight-anthropic-spend/) for the majority of token consumption by some measures, though proprietary models still command most of the spend. Their growing popularity prompted [OpenRouter to introduce data residency controls](https://thenewstack.io/openrouter-us-region-routing/) to address enterprise concerns about *where* their data is processed.

Now, Vercel’s [year-end review of production AI](https://vercel.com/blog/the-state-of-production-ai-in-2026), based on data from its [AI Gateway](https://vercel.com/ai-gateway) which routes trillions of tokens each month, offers some insight into who is benefiting commercially from the rise of Chinese AI models.

In November, US-headquartered inference providers accounted for 96 cents of every dollar in estimated spending on Chinese open-weight models through the gateway, up from just nine cents last December. US providers were already accounting for a majority of that spending by July, three months before they were serving a majority of the tokens. Their share of spending reached 72.6% in September and 88.8% in October, according to Vercel.

![Who gets paid for Chinese open-weight models: Dec '25 to Nov '26.](https://cdn.thenewstack.io/media/2026/12/04deda6f-torn-edge-chinese-model-spending-chart-1024x623.png)

*Who gets paid for Chinese open-weight models: Dec ’25 to Nov ’26.*

This may partly reflect the expansion of Vercel’s [own inference provider network](https://vercel.com/ai-gateway/models/providers): the company confirmed that it increased the number of US-headquartered providers on AI Gateway from eight in January to 23 in November. Vercel also says it can’t determine how much of the shift resulted from customers explicitly choosing US providers or the gateway automatically routing requests to them.

The availability of model weights means that inference providers such as [Baseten](https://www.baseten.co/), fresh off a [$3 billion funding round](https://www.baseten.co/blog/announcing-our-series-g/) at a whopping $30 billion valuation, and [Fireworks AI](https://fireworks.ai/) can host Chinese-developed models on infrastructure outside China, giving enterprises greater control over where their data is processed.

While Vercel can’t quantify how much of the shift toward US providers is attributable to security and data residency requirements, it says these are important considerations for its customers.

> “Choosing the inference provider separately from the model gives customers more options to meet requirements.”

“Choosing the inference provider separately from the model gives customers more options to meet requirements such as US-based processing or zero data retention,” [Harpreet Arora](https://www.linkedin.com/in/harpreet-arora/), head of AI infrastructure at Vercel, tells *The New Stack*.

For [Jason Andersen](https://www.linkedin.com/in/jasontandersen/), VP and principal analyst at [Moor Insights & Strategy](https://moorinsightsstrategy.com/), the business of hosting open-weight models mirrors a longstanding commercial dynamic in cloud computing.

“This makes a ton of sense to me,” Andersen tells *The New Stack*. “We have seen a pattern where open software — be it open-source or open-weight — is heavily monetized by cloud providers.”

Andersen likens this to Linux, where commercial distributions generate a fraction of the money that cloud providers make from hosting the open-source operating system. Asked whether accessing Chinese AI models through US inference providers allays security concerns, Andersen says enterprises still need to establish how their data is handled.

“My sense right now is that the cloud providers are primarily hosting the models as they are,” Andersen says. “The question is how much of the request data from end customers is being shared with the model itself, which the provider can sequester. So, the customer mandate is to check what of their own data is being shared.”

## Chinese labs, American infrastructure

The extent to which Chinese developers are losing their share of the inference business is particularly striking. In September, their own APIs served 74.8% of Chinese open-weight model tokens on AI Gateway. By November, that figure had fallen to 14.9%, according to Vercel’s data.

There are caveats here: Vercel defines provider location by company headquarters, rather than where inference takes place, and its spending estimates are based on published list prices. Arora confirms that any licensing fees or revenue-sharing payments between inference providers and model developers fall outside that calculation.

While Chinese labs are losing share in the inference business for their own open-weight models, the models themselves are making significant commercial inroads. Spending on models from Z.ai and Moonshot, irrespective of which inference provider serves them, rose from under 2% of total estimated AI Gateway spending last December to 25% in November. Anthropic’s share, meanwhile, fell from 69% to 40%.

> “AI demand is growing fast enough for established labs to keep their customers and grow enormously, even as new competitors build substantial businesses on different workloads.”

Yet, spending on Anthropic’s models grew eightfold over the same period, with overall token consumption on AI Gateway increasing more than thirtyfold. The sheer growth in demand means that emerging AI labs can erode the market share of established rivals without necessarily taking away their existing customers.

“AI demand is growing fast enough for established labs to keep their customers and grow enormously, even as new competitors build substantial businesses on different workloads,” Vercel’s report authors note.

The longer-term challenge for incumbent labs, then, is winning new AI workloads to sustain their lead as competition intensifies.

## The battle for tokens and dollars

One particularly notable development in Vercel’s data is that open-weight models’ share of token consumption has gone into reverse, falling from a peak of 75.5% in September to 62.3% in November. Arora says the decline came entirely from Chinese open-weight models, with their non-Chinese counterparts gaining share over the same period. He also points to several major proprietary model launches in those two months, including [Anthropic’s Claude Opus 5.5](https://thenewstack.io/claude-opus-5-5-lifecycle/) and [Claude Fable 5.2](https://www.anthropic.com/claude-fable-and-mythos-5-2), and [Google’s Gemini 4 Neon](https://thenewstack.io/gemini-neon-antigravity-harness/).

Vercel’s data also shows that open-weight models account for a greater share of usage among teams with higher token consumption. In November, open-weight models accounted for just 9.3% of tokens and 2% of estimated spending among teams processing fewer than 10 million tokens per month, compared with 64% of tokens and 34% of spending among those processing more than 10 billion tokens. The latter group also used a median of 21 models across six labs.

“What we can see is that high-volume teams use open-weight and frontier models side by side,” Arora says.

> “High-volume teams use open-weight and frontier models side by side.”

While Vercel doesn’t track individual workloads across models, Andersen suggests that the division of labor reflects the differing economics of the tasks enterprises are handing to AI.

“What we are seeing is that you still need the ‘best’ model for certain types of work, and then you’d want to use a basic model for many tasks,” Andersen says.

Andersen also hypothesizes that the more repetitive a task is, the greater the incentive to use a cheaper model.

“The goal for those types of tasks will be cost efficiency and devs will build lattices — loops, context stores and task based agents — around the model to support that,” Andersen continues.

As open-weight models improve, this could ultimately force the leading proprietary labs to rethink how they price their models.

“What I believe we will see is a greater segmentation in the OpenAI and Anthropic pricing strategies,” Andersen says. “I could see a situation where the cost-per-token for the high end go up, and the low end go down to be more competitive. Eventually in tech, ‘good enough’ always prevails, but there is also always a very high-end market that will be irresistible to 10% of customers for drug discovery, military, security and financial services.”

The post [“96 cents of every dollar”: US inference providers cash in on China’s open-weight boom](https://thenewstack.io/vercel-us-inference-chinese-models/) appeared first on [The New Stack](https://thenewstack.io).