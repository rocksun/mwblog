![](https://cdn.thenewstack.io/media/2026/12/8a13eaa9-img_6173-1024x768.jpg)

At [AWS re:Invent](https://reinvent.awsevents.com/) on Wednesday, AWS and Anthropic announced that enterprises and governments can now run Anthropic’s Claude models inside their own data centers.

But there’s a catch: this is a solution for some of the world’s largest enterprises that can afford a 5- to 10-megawatt commitment to support all of the dedicated hardware and thousands of GPUs in a data center.

Still, this is the first time Anthropic is making its proprietary models available on-premises, and for now, the only way to get them there is [AWS AI Factories](https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/), the managed on-prem AI infrastructure service AWS launched at last year’s re:Invent conference.

In addition, the two companies also launched a preview of [Claude Managed Agents for Amazon Bedrock](https://aws.amazon.com/bedrock/). Anthropic [launched Managed Agents](https://thenewstack.io/with-claude-managed-agents-anthropic-wants-to-run-your-ai-agents-for-you/) in April as a service that runs on its own platform, and it added a [self-hosted version](https://thenewstack.io/self-hosted-claude-managed-agents/) in private beta in November. The new Bedrock version now runs this same agent harness inside customers’ own AWS accounts.

As for the AI Factories, though, AWS and Anthropic will allow customers to run Claude Opus, Sonnet, and Haiku, with Claude Fable limited to certain geographies.

Customers access the models through Bedrock running in those local deployments (AWS will work with every customer to create a bespoke solution that will typically include other AWS services they need as well), just as they would in an AWS region, and can run Claude Code, Claude Cowork, and the Claude chat app on top of that.

Turkish bank Akbank and Brazilian legal tech company Forlex are among the first customers, while Brazilian energy company Petrobras says it’s still exploring the option.

### AI Factories aren’t for everyone

In terms of hardware, AI Factories put AWS-managed racks, with either [Trainium chips](https://thenewstack.io/openai-bedrock-trainium-silicon/) or Nvidia GPUs, and a set of AWS services like Bedrock and [SageMaker AI](https://aws.amazon.com/sagemaker/) into a customer’s own facility. The customer has to bring the building, the power, and the cooling. AWS runs everything else.

Obviously, this is not a product for the average enterprise. A typical AI Factory starts at thousands of GPUs and somewhere between 5 and 10 megawatts of power, Thierry Pellegrino, director of advanced computing in AWS’s Worldwide Specialist Organization, tells *The New Stack*.

“It’s not for everybody. It’s not for me. I’m going to assume it’s not for you,” he says. Even among the Fortune 500, he notes, not every company has the appetite for GPU deployments at that scale.

But there is interest from healthcare, financial services, and manufacturing companies, he says, as well as from countries with strict sovereignty rules.

Sometimes, Pellegrino notes, the reasons for keeping data on-premises aren’t even strictly technical.

“If I’m a company and my business is running on my data, I may be told every day your data is secure, it’s encrypted, it’s all that. The emotional aspect might be so tough to overcome that you decide I got to keep my data in my environment,” he says.

That’s an expensive emotion to have, but as Pellegrino points out, some of those companies are very successful and can afford it.

Setting up an AI Factory isn’t fast, either, and it’s quite a process. AWS first vets the customer’s data center and its available power, cooling, and physical security, which Pellegrino says can take around six months. Deploying the racks and loading the AWS services a customer needs takes another three to six months.

“We don’t compromise on those aspects because it will still be running AWS, the platform on top of it,” Pellegrino says. “And if you compromise, then you just created a Trojan horse for our security claim. We hate that.”

AI Factories build on AWS’s Dedicated Local Zones, which put a subset of an AWS region into a customer’s facility, he explains. Each installation is scoped to what that customer needs instead of shipping every service AWS offers in its regions.

### Why Anthropic picked AWS

For a model provider, putting its weights into someone else’s building is a big ask, too, and not something they will likely take lightly.

AWS argues that its [Nitro System](https://aws.amazon.com/ec2/nitro/), which now provides what it calls Zero Operator Access for Nvidia GPUs as well as its own Trainium chips, is one of the reasons Anthropic agreed. AWS even claims it’s the only provider that meets Anthropic’s security requirements.

“The customer cannot peek into the [closed-weight] model from our partners at Anthropic,” Pellegrino says, “and then Anthropic cannot see the data that the customer uses and cannot train or retrain or continue to train on the data.”

As for physical security, Pellegrino notes that the AI Factory sits in a locked enclosure inside the data center that only approved AWS employees can enter.

“I can’t go in that cage,” Pellegrino says.

### Bespoke deals, not just Claude

How customers then pay for Claude is another question.

There’s “no cookie-cutter answer,” Pellegrino says. Because AI Factory customers make large commitments, each contract is negotiated individually — and that includes how they consume Claude.

Customers aren’t limited to Claude, though. They can also run open-weights models, including Amazon’s new [Ergo model](https://thenewstack.io/aws-ergo-model/), as well as their own workloads on EKS, EC2 bare metal, or SageMaker.

Most of the conversations so far have centered on Nvidia-based AI Factories, Pellegrino notes, but AWS’s own Trainium chips are an option, and he says AWS already has a long list of interested customers, including several in Europe.

The largest deployment Pellegrino can name is Saudi AI company Humain’s, which he says will come online in 2028 at 58 megawatts.

### Google got there first

Anthropic isn’t the first frontier model maker to [go on-prem](https://thenewstack.io/frontier-ai-models-now-becoming-available-for-takeout/), though. Google made Gemini generally available on the air-gapped version of [Google Distributed Cloud](https://cloud.google.com/blog/topics/hybrid-cloud/gemini-is-now-available-anywhere) (GDC) in August 2025, and [Gemini 3.5 Flash](https://itbrief.com.au/story/google-adds-ai-partner-tools-to-air-gapped-cloud) became generally available there in October.

Google’s air-gapped option runs on Google-supplied hardware and is fully disconnected from Google Cloud and the public internet. Google says it can’t remotely shut those systems down, and GDC air-gapped is authorized for U.S. government Secret and Top Secret missions. GDC as a whole also scales down much further, from a single server to hundreds of racks.

AI Factories, however, connect to a customer-selected AWS region over AWS’s own [network](https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/faqs/), and with a starting point of thousands of GPUs, they are in a different weight — and cost — class.

The post [Anthropic’s Claude goes on-prem for the first time, locked in an AWS cage](https://thenewstack.io/claude-aws-on-prem/) appeared first on [The New Stack](https://thenewstack.io).