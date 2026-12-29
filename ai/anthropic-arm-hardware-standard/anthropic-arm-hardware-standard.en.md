![Two robotic arms and subtle digital networking overlay](https://cdn.thenewstack.io/media/2026/12/77b9c5cd-getty-images-myh7w9jksyi-unsplash-1024x576.jpg)

**Anthropic [announced Wednesday](https://www.anthropic.com/news/model-hardware-standard-arm) that Arm is a leading co-developer of the [Model Hardware Standard](https://modelhardwarestandard.com/)** (MHS), extending the specification to let authorized AI agents discover and coordinate fleets of physical devices across a network without overriding device-level safety controls.

## Networked fleets and tiny chips

Initially designed for scientific research by Anthropic and HHMI Janelia Research Campus, MHS now supports entire fleets of networked devices and low-power hardware, including temperature sensors that can communicate directly with AI agents.

> Anthropic says it received 46 times as many requests from organizations to participate in the research preview as it originally anticipated…

Anthropic says it received 46 times as many requests from organizations to participate in the research preview as it originally anticipated, although the company did not disclose the baseline.

## AI agents operate hardware

As Anthropic explains in its [Aug. 27 research preview announcement](https://www.anthropic.com/news/model-hardware-standard-research-preview), MHS drivers expose `read` and `write` primitives and generate reference files from natural language metadata describing device capabilities, physical characteristics, and operating limits.

The model-agnostic specification supports [MCP](https://thenewstack.io/model-context-protocol-roadmap-2026/), command-line interfaces, and APIs, allowing agents to generate deterministic scripts for operations that would otherwise require repeated model inference. In an early experiment, Claude automated laser alignment by writing a script based on observations of its initial adjustments.

## Arm’s open-source Device Connect

Arm contributed its Apache 2.0-licensed [Device Connect](https://github.com/arm/device-connect) protocol, which supports direct device-to-device communication and can scale to thousands of networked devices through publish-subscribe messaging. Its [discovery tools](https://deviceconnect.dev/) let agents locate equipment by capability or physical location, reducing the need to modify orchestration code as fleets expand.

> AWS is adding native MHS support to Strands Robots, an extension of its open source Strands Agents SDK for connecting AI agents to physical devices.

AWS is adding native MHS support to Strands Robots, an extension of its open source Strands Agents SDK for connecting AI agents to physical devices. Universal Robots plans to incorporate agentic control into its PolyScope X software, while semiconductor manufacturers Infineon and NXP are [exploring hardware and software integrations](https://newsroom.arm.com/news/arm-anthropic-model-hardware-standard).

## The device-level safety gap

Under MHS, equipment owners determine [which operations an agent can request](https://thenewstack.io/ai-agent-security-lifecycle/), while individual devices enforce their own safety restrictions, leaving the orchestration layer to coordinate operations across machines that share a physical workspace.

> Running custom robot-side software, both arms operated simultaneously unless the planning agent was explicitly instructed to alternate their movements.

AWS illustrated this engineering challenge in a [fleet orchestration demonstration](https://aws.amazon.com/blogs/physical-ai/physical-ai-for-autonomous-fleet-operations-multi-robot-task-planning-on-aws/) that tasked two physical robotic arms with placing objects into a shared container. Running custom robot-side software, both arms operated simultaneously unless the planning agent was explicitly instructed to alternate their movements.

In a separate test using MHS, AWS connected a simulated robot to AWS IoT Core and verified that it rejected an unauthorized command to resume operations, and that restarting the robot required a cryptographically signed command from a human operator.

MHS remains in research preview ahead of a planned open source release. Neither Anthropic nor Arm disclosed the largest fleet tested under the specification or published performance benchmarks for concurrent hardware operations.

The post [Anthropic wants AI agents to control physical hardware — interest was 46 times higher than expected](https://thenewstack.io/anthropic-arm-hardware-standard/) appeared first on [The New Stack](https://thenewstack.io).