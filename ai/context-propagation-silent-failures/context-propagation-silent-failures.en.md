![Dark abstract halftone art representing dropped context propagation and missing trace baggage in distributed systems.](https://cdn.thenewstack.io/media/2026/12/d9083f3d-abdillah-studio-1-lm2ipkt9i-unsplash-1024x640.jpg)

**Every request that crosses a service boundary** must carry its context: the trace ID that ties its spans together and the baggage downstream services read. We built an open-source harness to measure how reliably that happens across tracers, languages and protocols.

Two kinds of tools need that context. The first is observability. OpenTelemetry-based tracing and application performance monitoring (APM) products such as Datadog, New Relic, and Elastic APM can join spans into one trace only if each service passes the trace ID. The second is any tool that makes decisions from the W3C baggage header, such as routing a tenant’s traffic, choosing a feature-flag cohort or sending a test request to a particular service version. Neither does the handing on itself. That falls to the language, tracer and client libraries each service runs.

When a value is dropped, nothing errors. The request succeeds, the dashboards stay green, and a service several hops away makes its decision with a default.

> “When a value is dropped, nothing errors. The request succeeds, the dashboards stay green, and a service several hops away makes its decision with a default.”

We’re interested in the second group. We build a tool for testing changes on a [shared Kubernetes cluster](https://thenewstack.io/virtual-clusters-kubernetes-cost-isolation/), and it routes test requests by a key carried in baggage. At each hop, requests with the key go to the version under test, and all others go to the shared stable version. If one service on the path drops the key, every hop after it goes to the stable version, and the test passes against code that isn’t the change.

Our customers kept asking a narrow question. In a given language, with a given tracer, does context survive a hop from one protocol to another? We couldn’t find a neutral answer, so we built an [open-source harness](https://github.com/signadot/context-propagation-matrix) that measures it on the wire and published the results at [contextpropagation.io](https://contextpropagation.io/?utm_source=tns&utm_medium=sponsorship&utm_campaign=q4_26_sponsored_content).

## The question kept coming back with no stable answer

It started with baggage. Customers on Datadog kept finding that the W3C baggage header did not make it through their services, while the older ot-baggage-\* headers did.

Whether a stack will carry the key depends on four things: the language, the tracer and how it is attached, the client library for each protocol, and the protocols on each side of the hop. Vendor compatibility pages list supported libraries, which tells you a span will be created. They rarely say which headers get written [into a Kafka record](https://thenewstack.io/the-new-look-and-feel-of-apache-kafka-4-0/), or whether the context extracted on receipt becomes current for the code that handles the message.

> “Tracers ship releases every few weeks, so a reply correct in March could be wrong by June.”

For a long time we answered case by case, by reading instrumentation source and running one-off experiments. Tracers ship releases every few weeks, so a reply correct in March could be wrong by June.

## The standards stop at HTTP

W3C Trace Context, which defines traceparent and tracestate, became a W3C Recommendation in 2020. W3C Baggage is still a Candidate Recommendation. Both are written as HTTP header specifications.

gRPC metadata maps cleanly onto HTTP headers, so most propagators treat the two the same way. Kafka record headers and Advanced Message Queuing Protocol (AMQP) message properties have no W3C specification. [OpenTelemetry’s messaging semantic conventions](https://thenewstack.io/opentelemetry-roadmap-sampling-rates-and-collector-improvements-ahead/) say to reuse the same header names, but leave the behavior to each implementation.

Messaging sets two traps, one on each side. On the produce side, some instrumentation injects headers from its own send span instead of the current context, so the trace headers come out right and the baggage never reaches the message. On the consume side, a poll loop has no obvious moment to make a message’s context current. Several instrumentations attach the producer’s context to a consumer span as a link and never make it current for the handler, so the handler’s next outbound call carries no baggage.

![Workflow diagram illustrating the process inside one Kafka consumer.](https://cdn.thenewstack.io/media/2026/12/b4019096-image-1024x512.png)

With no standard to settle it, the answer can change with any release, as it did for Datadog’s Java tracer. When a user reported in May that it dropped baggage at Kafka, [a Datadog maintainer explained that W3C baggage support was scoped to HTTP to begin with](https://github.com/DataDog/dd-trace-java/issues/11286) and that other transports were under consideration. Version 1.69.1 continued the trace on all 16 protocol pairs we test but carried W3C baggage only from HTTP to HTTP.

Published results give users and maintainers something concrete to work from. On Dec. 3, Joe Horsnell, the Signadot engineer who built the harness, posted ours in that issue, showing that Datadog’s tracers for several other languages carried baggage over gRPC and Kafka. Support for both, plus RabbitMQ, shipped in [version 1.70.0](https://github.com/DataDog/dd-trace-java/releases/tag/v1.70.0) on Dec. 14, and our rerun that day showed baggage on all 16 pairs. An answer written a week earlier was already outdated.

## The failure a tracing UI won’t show you

The obvious failure is a missing traceparent. The trace breaks in two, and someone notices.

The common failure is quieter. In our [Dec. 14 run](https://contextpropagation.io/results/runs/run-2026-12-14.2/?utm_source=tns&utm_medium=sponsorship&utm_campaign=q4_26_sponsored_content), 97 results show the trace continuing while the baggage is lost. New Relic’s Python agent is the clearest case. Version 14.4.0 continues traceparent and forwards tracestate across all 16 pairs, but the W3C baggage header arrives on none of them. New Relic’s tracing model does not include baggage, so the agent is working as designed. A team checking its dashboard sees complete traces.

> “The most misleading outcome is a traceparent carrying a trace ID the sender never issued. We see this in 61 results, 55 of them on hops that start at a Kafka or RabbitMQ consumer.”

The most misleading outcome is a traceparent carrying a trace ID the sender never issued. The receiving instrumentation started a fresh trace and then propagated it faithfully, so every downstream header is well formed, and the incoming baggage is gone. We see this in 61 results, 55 of them on hops that start at a [Kafka or RabbitMQ consumer](https://thenewstack.io/testing-microservices-message-isolation-for-kafka-sqs-more/).

![Diagram comparing passed, dropped baggage, and new trace headers across services.](https://cdn.thenewstack.io/media/2026/12/7671f357-image-1024x597.png)

In routing terms, a test request enters with its key, crosses a gRPC call into a Python service running the New Relic agent, and lands on the stable version of every service after that. The trace is intact, and the test verified nothing about the change.

![Flowchart showing dropped baggage routing test requests to stable code silently.](https://cdn.thenewstack.io/media/2026/12/7b0f7ae5-image-1024x529.png)

## Async hops and language choice decide the answer

Across the 24 default setups that need no code changes or only an initializer, traceparent survived 90% of HTTP and gRPC boundaries and 52% of boundaries that touch a broker. For baggage, the split was 59% against 37%.

Results also vary inside a single tool. OpenTelemetry’s default setups carried baggage across all 16 protocol pairs in Java and Node.js, 12 in Python, eight in .NET and Ruby, and two of the 12 that PHP can run. Python’s Kafka consumer instrumentation loses everything while its RabbitMQ instrumentation passes everything, which points to library design rather than the language. New Relic’s agents for six of the seven languages we test carry no baggage across any boundary. Only six of the 24 default setups carried baggage across all 16 pairs.

## Why we measured instead of asking

The answer had to come from the wire, and anyone had to be able to rerun and dispute it.

The harness runs one plain application per language. It accepts a message over HTTP, gRPC, Kafka or RabbitMQ and forwards a new one over whichever protocol the payload names, without reading or writing a header itself. The tracer is attached the way its vendor documents, so anything that arrives on the far side was carried by the instrumentation.

Every language also runs with nothing attached. Seven of the eight control rows are empty. With no tracer, .NET carries trace context and baggage over HTTP and gRPC on its own, and without the control we would have credited that to the tracer. Real brokers keep consumer code in the test, and every tracer and client library is pinned to an exact version recorded with each result.

Reruns catch regressions too. In November, RabbitMQ.Client 7.3.0 changed a private method that Datadog’s .NET tracer hooks into, and messages published through it stopped carrying trace context. The harness caught it the day after the client shipped. We filed [an issue with the failing combination](https://github.com/DataDog/dd-trace-dotnet/issues/9818), and Datadog added support for the new client in [version 3.60.0](https://github.com/DataDog/dd-trace-dotnet/releases/tag/v3.60.0), which carries context across all 16 pairs. Signadot maintains the harness under the Apache 2.0 license, so instrumentation maintainers have a reproduction they can run.

## What the results changed in our guidance

We now tell teams to seed the routing key in both baggage and tracestate at the edge, because where a tracer drops one, it often carries the other. We tell them not to treat a complete trace as proof the key arrived. And we tell them to add a single-hop propagation check in continuous integration (CI) for every path their routing depends on, so a tracer or client upgrade that breaks it fails a build.

## Check the wire, not the trace

Context propagation fails without errors, most often at asynchronous hops. Tracing UIs only see the context that survived. The results at [contextpropagation.io](https://contextpropagation.io/?utm_source=tns&utm_medium=sponsorship&utm_campaign=q4_26_sponsored_content) and the [harness on GitHub](https://github.com/signadot/context-propagation-matrix) show what each stack carries on the wire. If your stack is missing or a result does not match what you see in production, open an issue or pull request. We want the community to help keep this resource up to date. [Our launch post](https://www.signadot.com/blog/measuring-context-propagation/?utm_source=tns&utm_medium=sponsorship&utm_campaign=q4_26_sponsored_content) walks through how the site and the harness fit together.

The post [Your traces look fine. Your context propagation is broken.](https://thenewstack.io/context-propagation-silent-failures/) appeared first on [The New Stack](https://thenewstack.io).