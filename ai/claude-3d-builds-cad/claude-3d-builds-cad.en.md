![3D rendering](https://cdn.thenewstack.io/media/2026/12/92012183-hj-project-nju4ruxx_rm-unsplash-1024x640.jpg)

**Anthropic on Monday introduced Claude 3D Builds, a new type of artifact that lets users work with CAD** models directly in Claude and simulate how a mechanical assembly might function before manufacturing it.

In one of the demonstrations Anthropic shared with *The New Stack* ahead of the announcement, Opus 5.6 designed a wall-mounted enclosure for an LED display. Users can pull the enclosure apart to see how the individual components fit together and run a stress test to identify potential points of failure.

> “This is an early look at how Claude can help you engineer physical things.”

“This is an early look at how Claude can help you engineer physical things,” the company writes in its announcement, attributing the feature to improvements in visual reasoning and spatial awareness in Claude Opus 5.6 and Sonnet 5.6, both of which also launched Monday.

## Moving parts, simulated

Users working on a design in another CAD program can upload their files to Claude and request changes by commenting directly on the model. Anthropic also supports version history so users can revert to an earlier design if needed.

> The simulations allow users to interact with moving parts.

The simulations allow users to interact with moving parts. For example, Anthropic demonstrated a mechanical toy whose internal gears move its legs and wings when pushed along a surface.

## From design to download

Once a user finishes working with Claude, they can download the files for use in their existing CAD or 3D printing software. Claude also provides assembly instructions and can generate printable templates for projects that don’t require a 3D printer.

## Tested on real engineering

Ahead of Monday’s release, Anthropic customers were already evaluating Claude’s ability to work within [real-world engineering constraints](https://thenewstack.io/anthropic-arm-hardware-standard/).

Cosmon, for example, asked Opus 5.6 to design a bracket that minimized weight while meeting strength requirements and remaining suitable for common manufacturing processes. According to Cosmon CTO [Noah Weber](https://www.linkedin.com/in/noahweber123/), the model came back an hour later with a 484-gram component that passed the company’s manufacturing and strength checks.

> “An engineer would be very happy, because there’s verifiable proof for why this design will survive the real world.”

“An engineer would be very happy, because there’s verifiable proof for why this design will survive the real world,” Weber says in a statement shared with The New Stack.

The team at SketchPro also found improvements in CAD generation during blind comparisons conducted by its architects. When tasked with reviewing construction drawings for errors, Opus 5.6 identified 36% of known issues, compared with 19% for Opus 5.5.

It’s worth noting that these companies were evaluating Opus 5.6 itself, rather than the new 3D Builds artifact.

## Availability and technical limitations

The company cautions that users should still physically test any components that bear weight or affect safety.

Anthropic also hasn’t disclosed which physics engine powers 3D Builds or how it has validated the accuracy of its stress tests. The company cautions that users should still physically test any components that bear weight or affect safety.

The same usage policy restrictions that apply to Claude extend to 3D Builds, meaning the model is designed to refuse requests to generate weapons or copyrighted characters.

For now, 3D Builds is available in beta to Claude Pro, Max, and Ultra subscribers, with no announced plans for API access. Users won’t need a separate subscription, though Anthropic notes that generating a design consumes more of their existing usage allowance than a typical conversation.

The post [Anthropic’s Claude can now design 3D objects and simulate how they work](https://thenewstack.io/claude-3d-builds-cad/) appeared first on [The New Stack](https://thenewstack.io).