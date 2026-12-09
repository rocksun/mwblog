**After an X user complained** **late Friday** that Tier 1 throttling on Google AI Studio had stretched his 52-second eval suite to 15 minutes, Google tripled the rate limits for its Gemini Decisions API.

On Saturday, [Logan Kilpatrick](https://www.linkedin.com/in/logankilpatrick/), who works on Google AI Studio and the Gemini API, [posted on X](https://x.com/OfficialLoganK/status/2129753628911308925) that he had asked his team to “triple all the rate limits.” Now Google’s rate limits page lists higher limits across all paid tiers for Gemini Decision 1, though this doesn’t extend to other models like [Gemini Neon](https://thenewstack.io/gemini-neon-antigravity-harness/) and [Carbon](https://thenewstack.io/gemini-4-carbon-swarm/), or to [Antigravity](https://thenewstack.io/google-io-antigravity-codemender-ai-agentic/).

## Developer complains about API limits

Here’s how we arrived at this rapid response to a developer complaint: [Nesters Kovalkovs](https://www.linkedin.com/in/nestersk/), a fractional CRO and ecommerce developer who builds custom Shopify solutions, [posted late Friday](https://x.com/nestersk/status/2129428019869520194) that he gets Gemini API credits through his Google AI Ultra subscription but couldn’t use them in AI Studio without making a deposit. He made a $5 deposit, which put him on Google AI Studio’s Tier 1, which throttled both his requests and token usage.

Kovalkovs said his eval suite, which took 52 seconds to complete on TypeSafe’s rival decision-making model Jev, took 15 minutes on the Gemini Decisions API because of the throttling. He added that to qualify for Tier 2, he would need to deposit $250 and wait three days for Google’s approval. Kilpatrick replied in the thread that Google already has instant tier upgrades with no wait time, and that Decisions API limits for Tier 1 “should be very high.”

It’s worth noting here that Google’s official rate limits page claims that only $100 in payments, plus three days from the first successful payment, is required for Tier 2, although the rest of the issues still apply.

This issue was already apparent when Google launched the Decisions API on November 11. AI Studio’s usage tiers are tied to cumulative spending, and at $0.10/million input tokens, the $100 needed for Tier 2 buys roughly a billion decision tokens. This means that developers and teams paying only for the Decisions API could stay confined to Tier 1 for a really long time. Google allows Tier 1 users to file exception requests for a rate limit increase, but one developer reported on Google’s developer forum that a request had gone [10 days without a decision](https://discuss.ai.google.dev/t/rate-limit-increase-request-10-days-no-answer-no-owner/206653).

Google has already been working on a solution. Kilpatrick announced on Friday that Google had rolled out instant quota tier upgrades in the Gemini API and said his team was “sprinting” to offer rate limit increases to eligible users in fewer than 10 minutes.

## Google triples rate limits for Decision 1

“I asked the team to triple all the rate limits,” Kilpatrick said in response to Kovalkovs’ post on Saturday, adding that updated limits “will be live tomorrow morning PST.” On Monday, *The New Stack* verified the limit extension on a sample Google AI Studio project. The updated API limits for the Decisions API are as follows:

|  |  |  |  |
| --- | --- | --- | --- |
| **Usage tier** | **Requests per minute** | **Tokens per minute** | **Requests per day** |
| Free | 200 (unchanged) | 50,000 (unchanged) | 10,000 (unchanged) |
| Tier 1 | 4,500 (was 1,500) | 3 million (was 1 million) | 150,000 (was 50,000) |
| Tier 2 | 15,000 (was 5,000) | 12 million (was 4 million) | Unlimited |
| Tier 3 | 90,000 (was 15,000) | 60 million (was 10 million) | Unlimited |

Tier 1 and Tier 2 rate limits have both tripled for Decision 1, whereas Tier 3 limits are now 6x the previous number. Free tier limits remain unchanged, however.

It seems only the Decisions API is affected for now, as rate limits remained unchanged for all other Google AI models as of writing, including Gemini 4 Neon, Carbon, Argon, and Hydrogen. The Antigravity agent’s API quota also remains the same as before.

A couple of caveats to note. Tier 1 users still have a $10 spending limit for every 10-minute window, though a developer maxing out the Decisions API’s 3 million tokens per minute rate limit would only spend $3 in that time. Limits also apply per project rather than per API key—that part remains unchanged.

While AI Studio’s updated API rate limits page shows the increased Decision 1 limits, Gemini API’s official [release notes](https://ai.google.dev/gemini-api/docs/changelog) do not reference them. *The New Stack* has reached out to Google’s press team for confirmation and comment, but the company did not respond by publication time.

[API Design
Step by step guide to learn how to design and build robust APIs.

Learn the Basics
Different API Styles
Building JSON / RESTful APIs
Authentication Methods
API Authentication and Authorization
Authorization Methods
API Keys & Management
API Documentation Tools
API Security
API Performance](https://roadmap.sh/api-design?utm_source=the+new+stack&utm_medium=referral&utm_campaign=roadmap-card&utm_content=gemini-decisions-limit-triples)

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://cdn.thenewstack.io/media/2026/11/f254ce9d-1788644582453.jpg)

Ritoban Mukherjee is a tech and innovations journalist reporting for The New Stack on vibe coding, AI/ML automation, multi-agent orchestration, enterprise AIOps, and corporate cybersecurity. He is also a contributing writer on B2B tech, software-as-a-service platforms, AI innovations, DIY computing,...

Read more from Ritoban Mukherjee](https://thenewstack.io/author/ritoban-mukherjee/)