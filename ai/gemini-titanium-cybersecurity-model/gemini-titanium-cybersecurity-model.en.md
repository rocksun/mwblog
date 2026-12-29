![Abstract illustration of a glowing digital globe surrounded by interconnected circuits and neon data streams, representing AI-powered cybersecurity.](https://cdn.thenewstack.io/media/2026/12/872c74d5-ghariza-mahavira-1rix0p5j17g-unsplash-1024x614.jpg)

**Five security researchers and research groups discovered and reported more than 100 zero-day** vulnerabilities during 48 hours of early access to Gemini Titanium, Google’s new frontier cybersecurity model, which the company introduced Wednesday. Google says the researchers are working through the responsible disclosure process.

> “cybersecurity model built for the hardest security tasks.”

Google CEO [Sundar Pichai](https://www.linkedin.com/in/sundarpichai/) describes [Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) in a LinkedIn post as a “cybersecurity model built for the hardest security tasks,” and the model extends Google’s earlier cybersecurity work with specialized training in malware reverse engineering, enterprise security operations and AI red teaming, with access locked behind Fairwind Beacon, a new tier of the company’s existing cybersecurity program.

## Finding bugs in Chrome

Google’s Chrome security team ran Titanium through [CodeMender](https://cloud.google.com/security/codemender), the company’s autonomous security agent, on Chromium’s multi-process C++ codebase. The model uncovered five times as many verified vulnerabilities as comparable models, including 140 previously unknown flaws, some involving interactions between components that earlier models had missed.

## Titanium’s benchmark scores

Titanium achieves a 92.2% pass@1 score for vulnerability discovery on [SEC-bench Pro](https://sec-bench.github.io/) and 63.5% on [ExploitBench PLUS](https://exploitbench.ai/). Google also reports leading performance on [CWE-bench v2](https://cwe-bench.com/), which measures vulnerability patching.

> Titanium averaged a 76.19% pass@1 score across three runs, compared with 46.03% for Gemini 4 Neon and 11.90% for Gemini 4 Carbon.

Working with [Wiz](https://www.wiz.io/blog/gemini-titanium-offensive-security-wiz), Google DeepMind developed an autonomous penetration testing benchmark comprising 42 simulated environments based on real-world security scenarios. Titanium averaged a 76.19% pass@1 score across three runs, compared with 46.03% for Gemini 4 Neon and 11.90% for Gemini 4 Carbon.

Wiz is integrating Titanium into Red Agent’s multi-agent capabilities, initially limiting access to launch partners testing verified domains.

Titanium also reduces the attack success rate on [Gray Swan’s Indirect Prompt Injection Benchmark 2.0](https://grayswan.ai/hazards/prompt-injection) from 2.3% for Gemini 4 Neon to 0.3% at 15 attempts.

## Patching inside the pipeline

Fairwind Beacon partners will get access to Titanium through CodeMender in the coming weeks. CodeMender runs inference and orchestration in Google’s cloud but executes builds and tests in customer-managed environments. Teams can run the agent headlessly in CI/CD pipelines and feed it vulnerability reports from third-party security tools.

In Google’s [documented integration with Wiz](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/codemender/integrate-with-cicd), CodeMender discards patches that fail the repository’s configured build and test requirements before submitting changes for developer review.

A security patch can pass validation and still break functionality that the repository’s regression tests don’t cover. If the flaw originates in an open source dependency, engineers also need to work with upstream maintainers to get the fix released.

Chainguard, one of Google’s early Titanium partners, has [previously raised concerns about the industry’s capacity to remediate AI-discovered vulnerabilities](https://thenewstack.io/chainguard-mythos-security-harness/).

> “The bad news is that we all now have a lot more bugs to fix in everything we’ve scanned.”

“The bad news is that we all now have a lot more bugs to fix in everything we’ve scanned,” the company says in a testimonial accompanying Google’s announcement.

## Who gets access

Titanium costs $6 per million input tokens and $30 per million output tokens, with direct API access restricted to approved critical infrastructure operators, allied governments and authorized security researchers through [Fairwind Beacon](https://deepmind.google/fairwind-program/).

Fairwind requires phishing-resistant multifactor authentication and employee access tracking, and limits model use to authorized security personnel. Beacon applicants face additional background checks and reviews of their security controls. Organizations outside the program can still use CodeMender with publicly available Gemini models.

Google hasn’t disclosed the cost of the 48-hour research exercise in inference or how many of the reported zero-days have since been patched. The company also hasn’t published regression rates for Titanium-generated fixes, leaving the cost per successful remediation unknown.

The post [Google gave researchers 48 hours with Gemini Titanium — they found more than 100 zero-days](https://thenewstack.io/gemini-titanium-cybersecurity-model/) appeared first on [The New Stack](https://thenewstack.io).