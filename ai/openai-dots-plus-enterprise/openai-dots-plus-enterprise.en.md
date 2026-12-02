![](https://cdn.thenewstack.io/media/2026/09/7922f74a-screenshot-2026-09-29-at-13.38.46-1024x562.png)

**On Wednesday, OpenAI is enabling dots by default in ChatGPT Enterprise** and expanding access to Plus subscribers and all Business seats, including eligible users in the European Economic Area, the U.K., and Switzerland. These background agents inherit the app permissions users have already granted ChatGPT.

> These background agents inherit the app permissions users have already granted ChatGPT.

Since [launching dots on Pro in September](https://thenewstack.io/openai-dots-gpt6-agents/), OpenAI has expanded the family of models that powers them. Plus and Pro subscribers have different daily usage limits, with Pro receiving a higher allowance, though OpenAI hasn’t published either figure.

## Agent permissions and scope

OpenAI says dots are now “better at knowing when to follow through and when to check in” and are less likely to request approval for actions users have already authorized. Users still determine when human approval is required.

> “better at knowing when to follow through and when to check in.”

## Codex and bug triage

Engineering teams already use dots during bug bashes to triage reports, run tests, and update Linear tickets, according to OpenAI. A dot can also start and manage threads in Codex and ChatGPT Work on a user’s behalf.

The announcement doesn’t specify which tasks, if any, those teams delegated to Codex or when a dot can open a Codex thread without further approval.

## Signing in and checking out

With the user’s approval, a dot can sign in to a website from its cloud computer using a login saved in a personal 1Password vault or ChatGPT’s Password Manager. Once it’s in, the dot still needs separate authorization for every purchase it makes through ChatGPT Wallet.

At checkout, ChatGPT Wallet requires users to review the order and payment details before authorizing each purchase with a security check such as Face ID. Neither the merchant nor the dot sees the actual card details, according to OpenAI. In the U.S., OpenAI is expanding Wallet access beyond Pro to eligible Plus subscribers.

## More than 10,000 plugins and a cloud browser

ChatGPT’s plugin directory now has more than 10,000 entries, according to OpenAI, but dots can also interact with supported websites directly through a browser on their cloud computers.

A team using [OpenAI’s MCP-based Apps SDK](https://thenewstack.io/openais-apps-sdk-a-developers-guide-to-getting-started/) for bug triage could restrict its integration to appending test results to Linear issues, yet a dot with browser access could potentially reassign or close those same issues depending on the account’s permissions.

## Prompt injection risk

Disabling browser access doesn’t eliminate the risk of [indirect prompt injection](https://thenewstack.io/securing-ai-agent-systems) either, since an external bug report could contain instructions that manipulate what the dot posts through the integration.

The company says it has run independent checks on agent actions and will continue to evaluate their effectiveness alongside the model’s safeguards through human red teaming and automated testing.

## What a dot remembers

OpenAI tells *The New Stack,* “disabling ChatGPT Memory prevents the exchange of new memories between ChatGPT and a dot.” A dot can still draw on the context it has accumulated and learn from subsequent conversations and authorized apps.

> Users can ask a dot to stop referencing certain information, though the information may remain in its memory.

The company has no mechanism for deleting individual dot memories, so users must delete the dot itself to erase its retained context and manage any associated chats, files, and ChatGPT memories separately. OpenAI tells *The New Stack*, “Users can ask a dot to stop referencing certain information, though the information may remain in its memory.”

## The Enterprise clock is already ticking

Enterprise teams have until January 13, 2027, to evaluate dots at no additional charge before billing starts on January 14. During the trial, work a dot initiates in Codex or ChatGPT Work counts toward existing usage allowances and incurs charges at the organization’s usual billable rates.

OpenAI hasn’t said whether its planned Activity view, which gives users oversight of a dot’s work across ChatGPT, Slack and text, will be available before the trial ends.

The post [OpenAI just turned on AI agents by default in ChatGPT Enterprise. Here’s what they can access.](https://thenewstack.io/openai-dots-plus-enterprise/) appeared first on [The New Stack](https://thenewstack.io).