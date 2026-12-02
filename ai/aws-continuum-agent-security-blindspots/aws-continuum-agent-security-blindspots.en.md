![](https://cdn.thenewstack.io/media/2026/12/e89293d1-img_6163-1024x557.jpg)

In mathematics, a continuum is a theory or model that defines and guarantees a gradual transition from one condition to another, without any abrupt changes. Appropriately then, [AWS Continuum](https://aws.amazon.com/continuum/?trk=77f1fbea-4ad5-4c1d-b16e-e5634ca5086e&sc_channel=ps&ef_id=Cj0KCQiA_bnYBhDcARIsANd3ZIoDv5GsZk0QOrm2xFjUDvnSLVuEe0lEG5fLbcHFg5LHrckRxk9XlYUaArRKEALw_wcB:G:s&gads_camp=23532472972&gads_ag=200881312961&gads_ad=832697233570&gads_kw=aws%20application%20security%20agent&gads_matchtype=p&gads_network=g&gads_device=c&gads_geo=9007872&gad_campaignid=23532472972&gbraid=0AAAAADjHtp-0RTI07d93GJ-CTaw3Grmqx&gclid=Cj0KCQiA_bnYBhDcARIsANd3ZIoDv5GsZk0QOrm2xFjUDvnSLVuEe0lEG5fLbcHFg5LHrckRxk9XlYUaArRKEALw_wcB) was introduced in June of this year as an autonomous security service that continuously discovers, prioritizes, validates, and remediates security risks to ensure the continuity of system uptime.

At its most basic level, this is a software supply chain play; the technology works to detect and block [malicious open source](https://thenewstack.io/malicious-code-in-linux-xz-libraries-endangers-ssh/) packages, [agent skills](https://thenewstack.io/ai-agents-or-skills-why-the-answer-is-both/), and connections to nefarious [MCP servers](https://thenewstack.io/mcp-best-practices-for-secure-agent-database-interoperability/) before code can be inserted into live production applications.

As part of its opening salvo of announcements at [AWS re:Invent](https://aws.amazon.com/events/reinvent/) this year, the organization announced three new capabilities in AWS Continuum on Tuesday.

New capabilities in AWS Continuum are designed to continuously secure and protect software and AI agents by challenging system defenses to check what agents can access and measure how they behave.

## There is no scalable way to find all agents

According to an AWS launch statement, “As agents spread, security teams face a new challenge: there is no scalable way to find them all. A single developer can build and deploy an agent in minutes without registering it, submitting it for security review, or applying policies and [guardrails](https://thenewstack.io/skiplabs-ai-guardrails-skipper/). This creates the problem of shadow agents that enterprise security tools cannot see or secure, which means customers cannot detect what agents are in their environment, what actions they are taking, or if they are going rogue.”

> “As agents spread, security teams face a new challenge: there is no scalable way to find them all.”

## A combo of the latest frontier models

AWS said that Continuum today combines the latest frontier models, including [Anthropic’s Mythos](https://thenewstack.io/anthropic-claude-mythos-cybersecurity/) and OpenAI’s [GPT-6 Cyber](https://thenewstack.io/openai-gpt6-cyber-exploits/), with a “deep understanding of a customer’s environment” to provide context-aware AI protection. AWS also stated that it learns from [AWS’s threat detection network](https://aws.amazon.com/blogs/security/real-time-malware-defense-leveraging-aws-network-firewall-active-threat-defense/), which it claims processes 200 billion events each minute.

The new capabilities help companies keep vulnerable and malicious packages out of their software supply chains, detect and respond to validated threats against live applications, and discover and secure AI agents running in their environments.

## The open source maintenance chasm

AWS points to the reality of developers today using open source code that they themselves don’t maintain. This can lead to the presence of a compromised package (or at least one with unpatched vulnerabilities) getting into production, which can bring that exposure straight into an application.

We can also consider scenarios where third-party agents and MCP servers that agents connect to carry hidden instructions that redirect them to steal credentials or send data to unknown servers. This turns the tools meant to speed up development into a new way for threat actors to get in.

## Behavioral detection engine blocklist

This technology uses a behavioral detection engine to vet packages, determine if they are malicious, and create a blocklist that automatically stops developers and AI agents from installing them. Amazon has further claimed to have contributed more than 195,000 malicious package reports to the Open Source Security Foundation (OpenSSF) [Malicious Packages database](https://openssf.org/projects/malicious-packages/), which amounts to over 80% of all reports in the database.

> “[Continuum] uses a behavioral detection engine to vet packages, determine if they are malicious, and create a blocklist that automatically stops developers and AI agents from installing them.”

In addition to blocking malicious packages, security teams can restrict versions of packages that contain unpatched vulnerabilities that are above a specific severity threshold or are known to be actively exploited by threat actors. These capabilities protect users from incorporating problematic open source code into their products, enabling developers and AI agents to build securely and ship quickly.

Continuum finds agents by reading code, detecting the virtual machines they are built on, and identifying data sources they are connected to. For each agent, Continuum analyzes how it was built, including the model and frameworks it uses, along with what permissions it has to access company data. This insight enables customers to see if an agent has drifted from its original scope and if an agent has more access than its scope requires.

Financial services company [Robinhood](https://robinhood.com/us/en/?wpsrc=Organic+Search&wpsn=robinhood.com) served as an early co-design partner on the project and is currently a Continuum customer.

“AI-driven attacks are moving faster than ever, and teams need defenses that move at machine speed,” said [Evan McHenry](https://www.linkedin.com/in/mchenrye/), chief information security officer at Robinhood. “Through our work with AWS on Continuum, we’re helping design solutions to the challenges our security team faces, including identifying the threats that matter most and acting on them quickly, while reducing time spent on false positives.”

## AWS vs specialist software supply chain vendors

Software application development pros will obviously have their own opinions about how effective and exhaustive an AWS tool like this will be in their daily workflow. Some will (arguably) feel that AWS offers girth, scope and scale to make its overall technology proposition here comparatively unmatched – remember, AWS did say it has contributed 195,000 malicious package reports.

Others may prefer to think of AWS as a cloud hyperscaler purist and keep software supply chain security provisioning and control in the hands of specialist vendors, where the usual suspect list might include [JFrog](https://thenewstack.io/jfrog-ai-supply-chain-security/), [Snyk](https://thenewstack.io/security-firm-snyk-tackles-ai-codings-perfect-storm/), [Chainguard](https://thenewstack.io/chainguard-repository-ai-agents/), Sonatype, Wiz ([now part of Google Cloud](https://cloud.google.com/blog/products/identity-security/google-completes-acquisition-of-wiz)), [Aqua Security](https://thenewstack.io/aqua-security-uncovers-major-kubernetes-attacks/), Cloudsmith and GitLab.

Where the niche players may win is in artifact-centric enterprise software estates where cross-cloud, multi-cloud, heterogeneous continuous integration & continuous deployment (CI/CD) deployments exist. Even where this is so, AWS has said that Continuum for agents will build its inventory across AWS, Microsoft Azure and Google Cloud, so the agent-discovery process isn’t necessarily tied to AWS workloads.

In the case of specific software supply chain management, it may be a different matter. A package check works at the point where the package is pulled and, in most enterprises, that means an artifact repository every pipeline passes through, whichever cloud it ends up on. That is where Sonatype and JFrog make their living, with fine-grained open source and package policy analysis and enforcement. Whether AWS can follow the packages out of its own estate is another question.

All of that said, AWS generally gets a good reception for every new and updated service it tables at re:Invent, so there will be plenty of AWS Continuum converts too, and that number may grow as a result of the company choosing to augment its functions this season.

The post [“There is no scalable way to find them all”: AWS Continuum wants to illuminate agent security blind spots](https://thenewstack.io/aws-continuum-agent-security-blindspots/) appeared first on [The New Stack](https://thenewstack.io).