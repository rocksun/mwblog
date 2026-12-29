![Illustration of looking through binoculars made of money](https://cdn.thenewstack.io/media/2026/12/3efa00d4-erone-stuff-477dcw0pgpo-unsplash-1024x788.jpg)

**If you have enough credits in your Replit account to run an AI agent for five minutes, running 10 agents simultaneously at the same rate would deplete your balance in 30 seconds.** Until recently, it could take Replit several minutes to realize you were out of credits.

Replit published [an engineering blog post](https://frontier.replit.com/rebuilding-replit-billing/) on Monday, detailing how it used [two swarms of AI agents](https://thenewstack.io/replit-missions-agent-swarms/) to improve the performance of its new billing system and mathematically verify changes to the underlying code.

## Why Replit built Bookie

The company had been considering a third-party billing platform that would have cost seven figures a year before deciding to build its own, called Bookie, which has since replaced its previous billing system for all Replit customers.

> The agents managed to reduce the number of database statements used to debit customer accounts by 77%, though the changes introduced a potential billing error that Replit’s benchmark wouldn’t have detected.

Replit used [Replit Missions](https://replit.com/missions) to assign one swarm of AI agents the task of reducing latency in Bookie’s ledger. The agents managed to reduce the number of database statements used to debit customer accounts by 77%, though the changes introduced a potential billing error that [Replit’s benchmark wouldn’t have detected](https://thenewstack.io/ai-agents-rust-migration/).

## Agents speed up the ledger

When you enable automatic top-ups on your Replit account, the company needs to initiate a payment when your balance falls below a certain threshold. Depending on how many agents you’re running at the time, you could run out of credits before the payment goes through, interrupting whatever your agents were working on.

To test how well Bookie handled multiple agents drawing from the same balance, Replit’s engineers built an internal benchmarking tool called Slatebench, which simulated thousands of customer accounts using spending patterns they’d observed in production.

The engineers also established a few conditions under which the agents’ changes would be rejected. A single failed database write or a discrepancy between an account balance and one calculated independently was enough to disqualify a change. Replit also rejected changes that consistently increased latency at the 99th percentile (p99).

On their first attempt, the agents committed a separate database transaction for each customer, which increased database CPU usage from 15% to between 95% and 99% and created a three-minute backlog. Switching back to a single commit per batch brought performance back to where it was before the agents got involved.

The agents had more success changing how often the database updated a customer’s balance. For instance, if 10 calls drew from the same pool of credits, the ledger could keep a record of what each call cost and in what order it occurred while updating the remaining balance just once.

In addition to reducing debit statements by 77%, the change reduced p99 latency for batch writes by 74%. However, Replit found that most of the delay occurred before the database write began, so the end-to-end p99 latency improved by closer to 5%, which covers only this particular optimization, and the wider rebuild moved other numbers far more, with Replit clocking 95th-percentile credit lookups on its usage page at more than 40 times faster than the old system.

## Why Replit needed a second swarm of AI agents

In an example Replit shared in its blog post, say you have 15 cents left in credits included with your subscription and another $5 in credits you purchased separately. You make two consecutive calls that cost 10 cents each.

> Since Replit’s benchmark compared account balances, both calculations would have passed.

Your subscription would cover the first call in full and half of the second, leaving you with $4.95 in purchased credits. But if Replit mistakenly deducted five cents from your purchased credits for the first call instead of the second, you’d still have $4.95 left in your account. Since Replit’s benchmark compared account balances, both calculations would have passed.

The engineers initially generated random batches of transactions and compared how the original and revised versions of the code allocated credits to each call. While this allowed them to test a variety of spending scenarios, they wanted to verify that the new calculation would follow the same rules for every possible batch that met their assumptions.

## Proving the billing math

Replit used Missions to build a tool called tolean, which translates the portion of its production Go code responsible for debiting credits into [Lean](https://lean-lang.org/).

The company’s engineers wrote mathematical specifications describing how credits should be allocated. A second swarm of AI agents then [generated mathematical proofs](https://thenewstack.io/deepmind-lean-quantum-verification/) that the translated code followed those specifications, which Lean checked at each step.

Replit has since added the process to its [continuous integration pipeline](https://thenewstack.io/automate-ai-agent-verification/), so whenever someone changes the underlying Go code, the translation is automatically regenerated, and the proofs are checked again.

## What the proofs cover

The proofs are limited to how Bookie allocates credits within a batch of transactions. Replit’s engineers manually modeled the surrounding logic and still run test cases against the database to make sure the implementation behaves as expected. They also test separately for concurrent transactions and crash recovery.

Before migrating customers to Bookie, Replit ran both billing systems simultaneously using the same live customer activity, which let it measure how quickly each system noticed when an account had run out of credits.

Between August and November, as Replit rolled out Bookie and switched to prepaid billing, the company saw a 45% decline in monthly billing support tickets. Reports from customers who had already paid but were unable to resume working fell 70%.

> “If we’d asked only for matching balances, a perfectly valid proof could have missed the error.”

As Replit’s engineers explained, “If we’d asked only for matching balances, a perfectly valid proof could have missed the error.”

The post [Replit’s AI agents cut billing writes by 77% — but a 5-cent error could have slipped through](https://thenewstack.io/replit-billing-agent-swarms/) appeared first on [The New Stack](https://thenewstack.io).