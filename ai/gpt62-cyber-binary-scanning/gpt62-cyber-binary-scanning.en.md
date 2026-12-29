![An exposed Wi-Fi router](https://cdn.thenewstack.io/media/2026/12/53845191-albert-stoynov-dyup7wpu5q4-unsplash-1024x576.jpg)

**“Scan what you ship” is OpenAI’s advice to software companies following the release of GPT-6.2 Cyber on Monday.**

The company’s latest cybersecurity model can find vulnerabilities in compiled software and firmware, write patches directly to binaries, and test its fixes on physical devices. In one instance, OpenAI had the model patch a router’s firmware without access to its original source code.

GPT-6.2 Cyber is initially available to a select group of customers through Daybreak Red, OpenAI’s trusted access program for authorized security research. The company is also making the model available through Amazon Bedrock.

## Finding flaws in firmware

While scanning source code has already helped OpenAI uncover vulnerabilities in widely used software, including the Linux kernel, the company explained that attackers often work from the compiled software itself, part of the broader shift in which [AI agents are now accelerating vulnerability discovery faster than most AppSec teams can keep pace with](https://thenewstack.io/ai-agents-appsec-strategy/).

The problem with shipping a security update is that attackers can examine the changes between software releases while customers are still updating their systems. OpenAI recommends that engineering teams analyze those changes before releasing a patch to determine what an attacker might learn from it.

![](https://cdn.thenewstack.io/media/2026/12/d6e395a2-screenshot-2026-12-21-at-11.22.16-am-1024x704.png)

GPT-6.2 Cyber benchmarks. Credit: OpenAI.

The company’s Binary ExploitBench results give some indication of how much these capabilities have improved. GPT-6.2 Cyber succeeded in 93.3% of attempts compared with 26.7% for its predecessor, and even GPT-6.3 Astra wasn’t far behind at 91.1%.

> OpenAI is looking to work with software companies, device manufacturers, and critical infrastructure operators as design partners for its new binary scanning service.

OpenAI is looking to work with software companies, device manufacturers, and critical infrastructure operators as design partners for its new binary scanning service. The service, launching in private preview, will allow participating companies to work directly with OpenAI’s security researchers, who have access to its most capable internal models.

Netgear says it plans to use its partnership with OpenAI to improve firmware security across its consumer and enterprise products. Intel also expressed interest in applying OpenAI’s models to firmware security research.

## Less hand-holding for researchers

During several weeks of internal testing, OpenAI found that its researchers could give GPT-6.2 Cyber a security research objective and leave much of the investigation to the model. In some instances where the researchers couldn’t provide a working development environment, the model built its own emulators.

OpenAI also wanted to see how the model would fare against additional security protections commonly found in production software. While these protections brought GPT-6 Cyber’s success rate on ExploitGym down by 13.7 percentage points, GPT-6.2 Cyber’s dropped only from 78.3% to 75.4%.

In one of the company’s real-world investigations, the model uncovered six vulnerabilities in a proprietary network security appliance that could be combined to compromise the device remotely. OpenAI has since notified the manufacturer.

![](https://cdn.thenewstack.io/media/2026/12/86120a2f-screenshot-2026-12-21-at-11.23.07-am-1024x704.png)

GPT-6.2 Cyber. Credit: OpenAI.

[Dan Guido](https://www.linkedin.com/in/danguido/), CEO of security research firm Trail of Bits, says that the company’s engineers have been using the model to follow up on research they previously didn’t have the time to pursue.

> “We can give them a research question and watch them develop hypotheses, run experiments, and come back with working demonstrations of security failures.”

“We can give them a research question and watch them develop hypotheses, run experiments, and come back with working demonstrations of security failures,” Guido says in documentation shared with *The New Stack.*

## Who gets access now

While access to GPT-6.2 Cyber remains limited, existing Daybreak Red customers will be able to use GPT-6.3 Astra with fewer cybersecurity-related refusals, though OpenAI notes that Astra will still refuse certain offensive security requests.

> The company is also expanding access to GPT-6 Astra and GPT-6.1 Sol through Daybreak Blue…

The company is also expanding access to GPT-6 Astra and GPT-6.1 Sol through Daybreak Blue, its program for defensive security work such as secure code review, vulnerability triage, and patch validation.

OpenAI says it took additional time to improve its safeguards before bringing these models to more customers, including additional account security measures intended to prevent unauthorized access and controls that can restrict certain activities even for approved researchers.

A separate pilot program covering cryptography research is also in the works.

## Patching what can’t be replaced

Companies running equipment that is no longer supported by its manufacturer could benefit from GPT-6.2 Cyber’s ability to modify compiled firmware, particularly when replacing that equipment isn’t financially or operationally feasible.

However, in its router demonstration, OpenAI described testing whether the original exploit still worked after the patch was installed, but the company didn’t elaborate on what regression testing was conducted to establish whether the modified firmware was suitable for production use.

OpenAI has yet to announce pricing for its binary scanning service, nor has the company disclosed how much compute was required to complete the security investigations detailed in Monday’s announcement.

The post [OpenAI’s GPT-6.2 Cyber can now patch software without access to source code](https://thenewstack.io/gpt62-cyber-binary-scanning/) appeared first on [The New Stack](https://thenewstack.io).