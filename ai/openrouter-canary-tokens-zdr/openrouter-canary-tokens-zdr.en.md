![Illustration of a laptop with documents, a magnifying glass, a checkmark and a cross, representing digital security and verification.](https://cdn.thenewstack.io/media/2026/12/94a4146f-naila-conita-_enl-oaqx7u-unsplash-1024x576.png)

[OpenRouter](https://openrouter.ai/) has revealed that it’s now sending test prompts containing trackable credentials and links to all 1,436 inference endpoints on its platform, part of a broader security overhaul following [the disclosure of data exposure incidents](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens) involving several AI inference providers last month.

In a [blog post](https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/), OpenRouter also announced Verified Zero Data Retention ([ZDR](https://openrouter.ai/docs/guides/features/zdr)), which introduces independent audits of providers’ data handling practices; a [new four-tier provider classification system](https://openrouter.ai/blog/announcements/provider-security-transparency/); encrypted inference using trusted execution environments ([TEEs](https://openrouter.ai/blog/announcements/tee-encrypted-inference/)); and [endpoint fingerprinting](https://openrouter.ai/blog/announcements/provider-canary-testing/) to detect everything from undisclosed third-party routing to unauthorized model substitutions.

## Putting privacy promises to the test

OpenRouter’s new security measures have their roots in a months-long investigation into the AI inference supply chain by cybersecurity firm [Dragos](https://www.dragos.com/). Between July and November, its researchers sent around 2 million prompts containing trackable credentials and URLs to AI services.

[HD Moore](https://www.linkedin.com/in/hdmoore/), chief research officer at Dragos, detailed the findings in a [blog post](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens) last month.

“We wanted to understand what happens to inference data after it leaves the customer’s environment,” Moore wrote at the time.

The researchers uncovered security breaches at three unnamed inference providers, none of which were aware of the incidents before Dragos contacted them. They also found evidence of undisclosed intermediaries handling inference requests and providers failing to honor customers’ data retention settings.

As *The New Stack* [reported at the time](https://thenewstack.io/vercel-audited-zdr-inference/), Vercel subsequently [announced](https://vercel.com/blog/introducing-audited-zdr-on-ai-gateway) an Audited ZDR tier for its AI Gateway, requiring providers to publish independent security audits substantiating their data retention claims.

OpenRouter, meanwhile, [said at the time](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/) that it had removed three providers from its platform, revoked ZDR eligibility for 125 endpoints, and notified potentially affected customers. The company also committed to adapting Dragos’ testing methods to monitor its inference providers on an ongoing basis — something that has now come to fruition.

## Beyond the privacy policy

OpenRouter’s [canary testing program](https://openrouter.ai/blog/announcements/provider-canary-testing/) spans 88 inference providers, regardless of whether they offer ZDR. The company periodically sends its own test requests containing traceable links or credentials that carry no access privileges. Each contains a unique identifier, allowing OpenRouter to establish *which* endpoint received the data if someone subsequently attempts to use it.

[Sasha Blumenfeld](https://www.linkedin.com/in/alexandrablumenfeld/), director of product marketing at OpenRouter, explains in the company’s blog post that the canaries remain active beyond the completion of an inference request, potentially exposing data retrieved from logs or backups days later.

“Because each trap is minted for one probe, every hit maps straight back to the exact endpoint that received the prompt,” Blumenfeld writes.

Fetching a link during inference can be legitimate, but accessing it *after* the request has been completed could indicate that a prompt was retained and subsequently exposed or misused.

> “Because each trap is minted for one probe, every hit maps straight back to the exact endpoint that received the prompt.”

OpenRouter is also testing endpoints for discrepancies in their behavior, examining factors such as network connections, response times and caching patterns. This could help identify providers that forward inference requests to undisclosed third parties, serve a different model than advertised, or inaccurately report token consumption.

“You do not have to take a provider’s word for it,” Blumenfeld adds. “A provider that keeps and touches prompts gets caught by its own behavior and will be removed.”

> “A provider that keeps and touches prompts gets caught by its own behavior and will be removed.”

Under ZDR, providers commit to discarding prompts and responses once a request has been processed. Canaries cannot, however, detect data that is stored but never accessed. This is where OpenRouter’s new Verified ZDR tier comes in, with independent security firms conducting quarterly audits of providers’ source code and infrastructure to establish whether prompts and responses are being retained.

Cloud infrastructure company [Modal](https://openrouter.ai/provider/modal) is the first such provider to qualify through an independent audit. However, major cloud companies and model developers can qualify through a separate third-party risk assessment process, a route that Google Vertex AI, Amazon Bedrock, and OpenAI have already taken.

While Vercel requires providers to publish their full independent audit reports, OpenRouter receives those reports directly and publishes a summary of the methodology and findings, alongside a signed pass/fail attestation. Developers can also see when each audited provider last underwent an audit.

Verified ZDR is available at no additional cost, with customers able to restrict inference requests to eligible endpoints through their account settings.

![OpenRouter’s privacy settings allow customers to restrict inference to Verified ZDR endpoints. ](https://cdn.thenewstack.io/media/2026/12/6ffb4984-securing-the-inference-supply-chain-zdr-settings-1024x328.png)

*OpenRouter’s privacy settings allow customers to restrict inference to Verified ZDR endpoints. (Image credit: OpenRouter.)*

Starting Thursday, OpenRouter will also introduce four provider classifications: Provisional, Safety Retention, Standard ZDR and Verified ZDR. New or unverified providers will be excluded from default routing, requiring customers to explicitly opt in, while those in the Safety Retention category can retain data for abuse prevention purposes but cannot use it for training.

OpenRouter’s [provider directory](https://openrouter.ai/providers) also gives developers additional information about the companies handling their requests, including where their data centers are located, when they last underwent penetration testing, and whether they hold relevant security certifications.

![OpenRouter displays data retention policies alongside individual inference providers.](https://cdn.thenewstack.io/media/2026/12/0c44ec90-securing-the-inference-supply-chain-provider-shields-1024x596.png)

*OpenRouter displays data retention policies alongside individual inference providers. (Image credit: OpenRouter.)*

For particularly sensitive applications, OpenRouter has also formally [announced](https://openrouter.ai/blog/announcements/tee-encrypted-inference/) support for TEE-based encrypted inference, now available across 16 models from four providers: NEAR AI, Cohere, Tinfoil, and Chutes.

The first TEE endpoint quietly went live on Dec. 2, with OpenRouter reporting more than 1.1 million requests and roughly 76 billion tokens processed ahead of Monday’s announcement.

> “You can confidently use AI on more of your work, while still routing across providers for price and speed.”

Developers can append `:tee` to a model identifier to ensure their requests are routed to hardware-isolated environments designed to prevent inference providers from accessing prompts and responses. OpenRouter itself still handles the data in plaintext, however.

“The result: you can confidently use AI on more of your work, while still routing across providers for price and speed,” Blumenfeld adds.

The security overhaul comes some four months after payments infrastructure giant Stripe announced [plans to acquire OpenRouter](https://thenewstack.io/stripe-acquires-openrouter-tokens/) for a reported $7 billion-plus, with Stripe [confirming](https://x.com/stripe/status/2120240651778355306) the deal’s completion on November 10.

The post [Inference providers were caught exposing user prompts. So OpenRouter is now planting canary credentials to catch leaks.](https://thenewstack.io/openrouter-canary-tokens-zdr/) appeared first on [The New Stack](https://thenewstack.io).