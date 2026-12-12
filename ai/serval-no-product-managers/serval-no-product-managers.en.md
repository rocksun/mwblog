![row of chairs](https://cdn.thenewstack.io/media/2026/12/9bd30e5e-graphicook-studio-gxvgvyt4axe-unsplash-1-1024x576.jpg)

**When a customer requests a new feature, [Jack Gaul](https://www.linkedin.com/in/jack-tone-gaul/) can put a coding agent to work while the customer is still explaining what they need**. By the end of the meeting, Serval’s lead deployed software engineer can have a working prototype ready for feedback.

“By the end of our conversation, I turn my screen, and I have it running in a dev environment,” Gaul said in a recent interview on [Lenny’s Podcast](https://www.lennysnewsletter.com/p/inside-techs-fastest-growing-role).

Serval, the AI-native ServiceNow competitor that [raised $150 million at a $3 billion valuation](https://www.serval.com/blog/we-raised-150m-to-make-everyone-a-builder) in October, has grown to approximately 200 employees without hiring a traditional product manager. Roughly 40 employees work in its deployment organization, which operates within engineering and reports to the CTO.

While engineering job openings at tech companies grew just 2.5% over the past year, open positions for [forward-deployed engineers (FDEs)](https://thenewstack.io/why-the-forward-deployed-engineer-is-techs-hottest-job/), a role popularized by Palantir, grew 4.6-fold to about 1,500 globally, according to a [November analysis of TrueUp hiring data](https://www.lennysnewsletter.com/p/state-of-the-tech-job-market-late) by [Lenny Rachitsky.](https://www.linkedin.com/in/lennyrachitsky/)

As coding agents reduce the time required to implement features, Serval is betting that engineers who work directly with customers can use that additional development capacity better.

## Shortening the software development lifecycle

“The drift from what the customer requested to the thing that’s actually built now has to play this game of telephone,” Gaul said of the traditional enterprise software development process.

> “The drift from what the customer requested to the thing that’s actually built now has to play this game of telephone.”

At Serval, deployed engineers determine whether a customer request can be accommodated through Catalyst, the company’s coding agent for configuring the platform and building automations, or requires changes to the underlying application. Their knowledge of the product’s data models allows them to make that determination without consulting a separate product team.

## Co-designing features with customers

Gaul describes instances in which a customer requests functionality on a Monday and is using it by Wednesday, with the customer testing the implementation directly rather than receiving another product demonstration.

> “They feel like they’re actually co-designing the product because that’s what they’re doing.”

“They feel like they’re actually co-designing the product because that’s what they’re doing,” he said.

Serval’s deployment organization consists of deployment strategists who manage customer relationships during pilots, deployed software engineers who address gaps in the product, and deployed success engineers who support customers after implementation.

## From product manager to deployment

Of Serval’s 16 deployment strategists, approximately 10 previously worked as product managers, while most of the others were founders who ran product at their own companies, according to a [December 6 blog post](https://www.serval.com/blog/at-serval-deployments-is-product) by Serval deployment strategist [Justin Condren.](https://www.linkedin.com/in/justincondren/)

Condren describes an instance in which a customer’s knowledge management team wanted reporting on which articles its help desk agent cited most frequently. The citation data already existed but wasn’t exposed through the API. Condren implemented API and SDK support that same day.

Core engineering operates in pods responsible for specific areas of the application, with designers working across teams. Pod leads participate in customer conversations, while the CEO and CTO retain ownership of the product strategy.

“We don’t have the 20 years IT experience to do that,” Gaul said of developing software for some of the world’s largest enterprises. “And so it’s a requirement that we meet with those people with 30 years of IT experience.”

## Match the rigor to work

Gaul uses an approach he calls “match the rigor to the work.” A deployed software engineer can handle a missing UI filter independently, while modifications to authentication, workflow execution, or fundamental data models are escalated to the engineering pod responsible for that subsystem.

Deployed engineers also use a technique Gaul calls “counter-excavation,” drawing on their knowledge of the application’s underlying primitives to steer customer requests toward implementations compatible with the existing architecture.

The ability to negotiate those requirements becomes particularly important when coding agents reduce the engineering cost of accommodating individual customers.

“Your favorite word kind of has to become no,” Gaul said.

## The limits of distributed software development

Serval typically runs four-week pilots in which prospective customers receive dedicated instances of the platform, connect their sandbox environments and build automations.

Gaul has spent several months embedded with a single large enterprise customer, while some of his colleagues work across six or seven accounts. Deployment strategists serving midmarket customers can manage approximately 30 simultaneous pilots because the platform’s automation capabilities reduce the need for engineering intervention.

Internally, Gaul likens the coordination of distributed product decisions to a gossip protocol, though he acknowledges that Serval’s reliance on informal communication will become harder to sustain as engineering headcount grows.

“You can’t have a thousand people merging disparate changes into the product, but for now it’s been extremely useful to have this new architecture,” he said.

## Hiring for product sense

Serval evaluates deployed engineering candidates on technical ability, communication and product sense, with Gaul identifying product sense as particularly difficult to assess during hiring.

He also cautions that some of the growth in forward-deployed engineering comes from companies rebranding existing solutions engineering and implementation consulting positions. Developers considering these roles should establish whether they will contribute to the core codebase or primarily help customers implement existing functionality.

Despite the demand for engineers with broader responsibilities, Gaul remains confident about the prospects for developers who specialize in software architecture.

> “I’m not too worried about the strong technical architects that are software engineers or will be software engineers that are currently in college or early in their career.”

“I’m not too worried about the strong technical architects that are software engineers or will be software engineers that are currently in college or early in their career,” he said. “We will always need those.”

The post [This $3 billion AI startup scaled to 200 employees without a single product manager](https://thenewstack.io/serval-no-product-managers/) appeared first on [The New Stack](https://thenewstack.io).