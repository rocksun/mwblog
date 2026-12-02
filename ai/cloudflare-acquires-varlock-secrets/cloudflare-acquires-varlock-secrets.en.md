![An illustration of a computer with files stretching out of the screen, depicting the concept of secrets management.](https://cdn.thenewstack.io/media/2026/12/8ee6d2fc-shiuly-suherni-n0u2yg0r3gq-unsplash-1024x698.png)

Cloudflare’s collection of open source developer tools is getting bigger, with news that it has snapped up the team behind [Varlock](https://varlock.dev/), a toolkit for managing application configuration and keeping sensitive credentials secure.

In a [blog post](https://blog.cloudflare.com/varlock-joins-cloudflare/) announcing the acquisition on Wednesday, [Theo Ephraim](https://www.linkedin.com/in/theo-ephraim/), co-founder of Varlock developer [DMNO](https://dmno.dev/), and Cloudflare senior director of product [Brendan Irvine-Broque](https://www.linkedin.com/in/brendanirvinebroque/), confirm that Varlock will remain under the MIT open source license and continue to support other vendors’ platforms and tools. Ephraim, meanwhile, [took to X to confirm](https://x.com/theozero/status/2128135117059350631?a=bcncU2k-01HUertEInM&s=20) that his new remit at Cloudflare will extend beyond Varlock itself.

“I’ll be working on secrets DX [developer experience] across the entire platform,” he writes.

> “I’ll be working on secrets DX across the entire platform.”

## Cloudflare’s secret sauce

Founded in 2024 by Ephraim and [Phil Miller](https://www.linkedin.com/in/themillman/), DMNO initially developed an [eponymous open source configuration engine](https://dmno.dev/) that allowed developers to define, validate, and manage application settings and secrets in TypeScript. The following year, the company [introduced Varlock](http://www.linkedin.com/posts/themillman_tldr-weve-launched-something-new-its-share-7344052794229706752-j4oZ/), designed as a simpler alternative built around the familiar `.env` file format, and has since shifted all active development to the newer project. Miller, meanwhile, left the company [in September](https://lnkd.in/p/ew4Jiw_Q).

With Varlock, developers can specify which environment variables an application requires, what constitutes a valid value, and where sensitive values should be retrieved from. A developer could, for example, configure an application to retrieve a Stripe API key directly from 1Password, without having to store the credential in plaintext on their machine. Varlock also has safeguards designed to prevent credentials from inadvertently appearing in application logs or being exposed to AI coding agents.

There was already some history between Varlock and Cloudflare, with the former [introducing](https://varlock.dev/blog/march-2026-recap/) a dedicated [integration for Cloudflare Workers](https://varlock.dev/integrations/cloudflare/) back in March. And as recently as two months ago, Ephraim was extolling the virtues of Cloudflare, particularly as an affordable platform for hosting self-built software in the AI era. He even compiled a list of open source alternatives to commercial software that developers could host on their own Cloudflare accounts.

> “I’m incredibly bullish on Cloudflare as the best place to build and host stuff.”

“I’m incredibly bullish on Cloudflare as the best place to build and host stuff in this new AI driven DIY/personalized/self-hosted/slop-forked software world,” Ephraim [wrote on LinkedIn](https://lnkd.in/p/eeXhdqt3) at the time.

Indeed, while Varlock had yet to introduce its own hosted offering, Cloudflare was already the likely home for such a service. According to Wednesday’s acquisition announcement, those development efforts will now go into [Cloudflare Secrets Store](https://developers.cloudflare.com/secrets-store/), a centralized service for storing and sharing credentials across applications [launched in April last year](https://blog.cloudflare.com/secrets-store-beta/).

## **A growing JavaScript empire**

Much of Varlock’s early development centered on the JavaScript ecosystem, with the team [introducing integrations for Vite and Astro](https://varlock.dev/blog/july-2025-recap/) within a month of its launch. And both of these open source projects, it’s worth noting, have since found a home at Cloudflare.

In January, [the company acquired the team behind Astro](https://thenewstack.io/cloudflare-acquires-team-behind-open-source-framework-astro/), the web framework for building content-driven websites, before [snapping up VoidZero in June](https://thenewstack.io/cloudflare-voidzero-acquisition-vite/), bringing the developers behind Vite, Vitest, Rolldown, and Oxc into its ranks. In October, [Cloudflare also acquired Deno](https://thenewstack.io/cloudflare-acquires-deno-ryan-dahl/), the startup co-founded by Node.js creator Ryan Dahl, whose engineers are now working on making Cloudflare’s Workers programming model easier to run on independently managed infrastructure.

And there are already signs that these acquisitions could lead to closer integration between the respective projects. Responding to one developer on X [who expressed hope](https://x.com/developerzeke/status/2128150295192522962?a=rKFOzXYCMwztZr5PZig&s=20) that Varlock would be integrated into Vite+, VoidZero’s unified JavaScript development toolchain, Ephraim [confirmed](https://x.com/theozero/status/2128150430756839580?a=_VebJY2-1Beq9Z7aC5Y&s=20) that discussions were imminent.

“Talking with the Vite+ team soon! Will try to make it happen,” he wrote.

There’s no escaping the AI elephant in the room, either. In October, [Cloudflare open-sourced Void](https://thenewstack.io/cloudflare-voidzero-void-vibe-coding/), a deployment platform for Vite applications that VoidZero had originally intended to commercialize, giving IT departments oversight of the applications employees build using AI. As with Varlock, Cloudflare’s acquisition meant the team could abandon plans for its own commercial offering, with Cloudflare standing to benefit from the use of its underlying infrastructure.

And one of the motivations behind the Deno acquisition was to make Cloudflare’s distributed computing model more accessible, with Dahl [highlighting](https://deno.com/blog/cloudflare) its particular suitability for running AI agents.

Varlock, meanwhile, brings expertise in another area where agents are creating new demands: how applications and the agents building them access sensitive credentials.

> “Secrets management underpins almost every application, yet most projects lack a single source of truth and rely on bespoke logic to load and validate configuration.”

“Secrets management underpins almost every application, yet most projects lack a single source of truth and rely on bespoke logic to load and validate configuration,” Ephraim and Irvine-Broque write. “Coding agents turned this fragile chore into an immediate security risk.”

However, Cloudflare’s growing collection of open source projects also raises questions about their long-term direction. Ephraim and Irvine-Broque, for their part, point to Cloudflare’s handling of two of these recent acquisitions to reassure Varlock users.

“Varlock isn’t going anywhere,” they write. “With the recent acquisitions of Astro and VoidZero, Cloudflare has a proven track record of supporting open source dev tools for the common good and staying neutral. Varlock will remain open source (MIT license) and is committed to being a flexible open toolkit, with first-party plugins for the most popular secret vaults and frameworks.”

There’s a notable omission here, though. While Cloudflare has committed to continuing development of Astro and Vite, Deno’s standalone runtime is [being wound down](https://thenewstack.io/cloudflare-acquires-deno-ryan-dahl/), with any further work left to the community. Varlock’s users will be watching to see which path their project ultimately follows.

The post [Cloudflare’s open source shopping spree has netted Astro, VoidZero, and Deno. Now it’s going for secrets management.](https://thenewstack.io/cloudflare-acquires-varlock-secrets/) appeared first on [The New Stack](https://thenewstack.io).