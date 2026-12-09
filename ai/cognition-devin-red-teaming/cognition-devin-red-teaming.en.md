**Cognition on Monday launched Devin Red Teaming, a managed penetration testing service** that uses swarms of autonomous coding agents to find and fix security vulnerabilities in live applications.

## Agents that prove the bug

Under the supervision of Cognition’s security researchers, the agents map exposed hosts, exploit vulnerabilities in an authorized environment, and trace them back to the source code before generating pull requests with proposed fixes. The service uses a combination of Anthropic’s Claude Mythos, Cognition’s proprietary cybersecurity model and other frontier models.

Cognition began offering Mythos-powered scans across large codebases with its [October expansion of Devin Security](https://cognition.com/blog/devin-security). By testing applications in production, Devin can now uncover vulnerabilities stemming from infrastructure and deployment configurations that a source code scan might miss.

> “There’s this small window that organizations have to act to reduce their attack surface.”

“There’s this small window that organizations have to act to reduce their attack surface,” [Jack Cable](https://www.linkedin.com/in/jackcable/), head of security products at Cognition, tells [Axios](https://www.axios.com/2026/12/07/cognition-ai-hacking-business), adding that the company has completed assessments in hours that previously would have taken weeks or months.

Cable joined Cognition in October through its acquisition of Corridor, the AI code security startup he co-founded with [Ashwin Ramaswami.](https://www.linkedin.com/in/ashwin-r/) Last week, when Cognition [announced it had raised more than $3 billion at a $78 billion valuation](https://cognition.com/blog/cognition-at-78b), the company disclosed that roughly 20% of Devin sessions already involve security work and that its security scans have grown fivefold over the past two months.

## Fixes that reach production

Engineering teams receive a video replay and reproduction steps for each validated vulnerability, along with a reference to the code responsible. Cognition’s Security Bot consolidates findings that share a root cause and works with the relevant code owners on remediation. Devin can then retest the application once the patch reaches production.

During the private beta, which included Parallel, Gumloop, and Pylon, Cognition says it disclosed hundreds of high-severity vulnerabilities through bug bounty and disclosure programs. Some of those discoveries earned payouts from Adobe, Coinbase and Uber, according to Axios.

[Aashish Kapur,](https://www.linkedin.com/in/aashishkapur/) security and infrastructure lead at Pylon, says the agents uncovered subtle vulnerabilities his team hadn’t expected an automated assessment to find.

> “We didn’t see a single false positive.”

“We didn’t see a single false positive,” he says.

Devin Red Teaming is generally available, with Cognition offering one free comprehensive assessment per organization through January 2027 as part of its commitment to more than $100 million in free security scans.

## Inside the cyber model

Among the models powering the service is SWE-2.1 Cyber, a security-tuned variant of the model Cognition [introduced on Nov. 24](https://cognition.com/blog/swe-2-1). The company used pure reinforcement learning on Moonshot AI’s open-weight Kimi K3 and gave the cyber variant more permissive safeguards to accommodate authorized offensive security work.

SWE-2.1 Cyber scored 80% on ExploitBench compared with SWE-2’s 36.1%, combining flags captured across five attempts per task with a three-hour time limit. Its intended-exploit success rate on ExploitGym increased from 12.1% to 27.3%.

> Cognition’s canary evaluation detected four sandbox escapes involving previously unknown vulnerabilities.

Cognition’s canary evaluation detected four sandbox escapes involving previously unknown vulnerabilities. The company restricts agents’ network access to authorized targets and does not give customers direct access to the underlying cyber models.

## The pull request backlog

The UK’s National Cyber Security Centre [reported on Nov. 24](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks) a marked increase in AI-assisted cyberattacks since September, attributing much of the threat to the falling cost of exploiting known vulnerabilities that previously wouldn’t have justified an attacker’s time or resources.

With some developers pushing code to production several times a day, Cognition offers recurring penetration tests, though it has yet to publish remediation success rates or comparative results against human testers.

Cognition tells *The New Stack* that its team was unavailable to answer technical questions before publication.

Security fixes that span multiple services or require extensive regression testing will add to an already growing backlog of agent-generated pull requests. The engineering hours spent getting those patches into production may prove a better measure of Devin Red Teaming’s effectiveness than the number of vulnerabilities it discovers.

[Cyber Security Expert
Step by step guide to becoming a Cyber Security Expert in 2026

Fundamental IT Skills
CTFs (Capture the Flag)
Operating Systems
Networking Knowledge
Certifications
Security Skills and Knowledge
Cloud Skills and Knowledge
Programming Skills](https://roadmap.sh/cyber-security?utm_source=the+new+stack&utm_medium=referral&utm_campaign=roadmap-card&utm_content=cognition-devin-red-teaming)

[YOUTUBE.COM/THENEWSTACK

Tech moves fast, don't miss an episode. Subscribe to our YouTube
channel to stream all our podcasts, interviews, demos, and more.

SUBSCRIBE](https://youtube.com/thenewstack?sub_confirmation=1)

Group
Created with Sketch.

[![](https://thenewstack.io/wp-content/uploads/2026/06/c176528b-cropped-54a705ce-amandacaswellheadshot_4-600x600.jpeg)

Amanda Caswell is an AI journalist, certified prompt engineer, and technology commentator whose work and expertise have been featured on Fox News and CBS News. She covers artificial intelligence, developer tools, foundation models, and emerging technologies, with a particular focus...

Read more from Amanda Caswell](https://thenewstack.io/author/amanda-caswell/)