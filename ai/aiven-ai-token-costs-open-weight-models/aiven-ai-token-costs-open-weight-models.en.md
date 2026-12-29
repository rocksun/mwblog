![Abstract 3D render of coin-like discs between flowing rainbow chrome waves, evoking AI token pricing](https://cdn.thenewstack.io/media/2026/10/e79e6aa7-imkara-visual-fdsrt1owhzi-unsplash-1024x576.jpg)

**You might be perfectly happy to pay** for a frontier model to figure out why a test failed. How much are you willing to pay that same model to run the test in the first place?

Aiven had coding agents working around the clock and was paying frontier model prices for routine work like reading files and running tests. Over the summer of 2026, [its AI bill more than doubled](https://aiven.io/blog/aiven-ai-gateway-limited-availability) in a couple of months, even as the price per token fell.

[Join me on January 13, 2027, at 8 a.m. Pacific / 11 a.m. Eastern](https://thenewstack.io/webinar/tokens-got-cheaper-your-ai-bill-didnt/?utm_source=tns&utm_medium=promoarticle&utm_campaign=Jan+Aiven+Webinar&utm_content=promo-article), for *The New Stack*‘s one-hour webinar with [Filip Yonov](https://linkedin.com/in/filipyonov?originalSubdomain=nl), VP of AI Infrastructure at Aiven, as we dive into how it kept costs down and token volumes up.

REGISTER NOW FOR THIS WEBINAR

You have successfully registered for the webinar.

## **Which jobs could you give to a cheaper model?**

If you’re considering a cap on how much your engineers can spend on coding agents, you’ll want to hear directly from a team that [tried usage limits](https://aiven.io/blog/guilt-free-inference-table-stakes) about the tensions this creates in fast-moving engineering environments.

I’ll ask Filip how Aiven kept research and planning on frontier models while moving routine work, like reading files and running tests, to open-weight models. We’ll look at how to make that split work for your team, including what to do when a job that looks routine gets complex, fast.

## **The trouble with the second pizza**

Say your team builds an app for ordering pizza and your customer orders a large pepperoni. The kitchen gets the order, but your app times out waiting for confirmation and resends it to be sure. The most likely end result is that the customer gets two pizzas and two charges on her card, and you’re on the hook for the refund.

So you give the bug report to a coding agent using a cheaper model, because it should be a simple fix. It writes a test that reproduces the problem, then changes the code to ignore a second identical order from the same customer within five minutes. The test passes.

Now suppose two friends drop by a minute after she places the order. She opens the app and orders another pepperoni. Thanks to the fix, the kitchen never sees that order.

So then, you add a test for the customer who wants both pizzas. When that fails, do you give the cheaper model another try or pay a frontier model to figure out what went wrong? How do you make that call? When is it better to [give a frontier model a simple task](https://thenewstack.io/astra-reasoning-effort-cost/) so it doesn’t make short-sighted calls?

In the webinar, you’ll hear how Aiven makes those routing decisions and how its engineers get access to different models through [Aiven AI Gateway](https://aiven.io/blog/introducing-aiven-ai-gateway).

## **The real cost of a fix that passes both tests**

Within weeks of gaining access to open-weight models, [Aiven’s heaviest AI users spent about 80% less](https://aiven.io/blog/aiven-ai-gateway-limited-availability). And yet, across the company, token use went up. Its engineers also completed more high-value tasks over the same period.

We’ll look at what Aiven learned from tracking that cost per task and how to maximize that value-to-effort equation. For your team, that means adding up what you spent on every attempt it took to get both tests to pass. A single retry can involve sending the model everything it’s already seen, as *The New Stack*‘s [guide to production token optimization](https://thenewstack.io/production-token-optimization-guide/) illustrates.

Think of a bug your team fixed recently. How would you test a less expensive model on the original ticket? How does that compare to the cost of getting a fix you’d actually ship? Join Filip and me to learn how.  [**Register to join us live on January 13, 2027**](https://thenewstack.io/webinar/tokens-got-cheaper-your-ai-bill-didnt/?utm_source=tns&utm_medium=promoarticle&utm_campaign=Jan+Aiven+Webinar&utm_content=promo-article).

The post [How Aiven’s heaviest AI users cut their spending by 80%](https://thenewstack.io/aiven-ai-token-costs-open-weight-models/) appeared first on [The New Stack](https://thenewstack.io).