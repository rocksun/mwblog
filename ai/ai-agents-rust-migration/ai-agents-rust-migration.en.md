![Robotic image around servers and abstract lighting](https://cdn.thenewstack.io/media/2026/12/2c4a98c4-getty-images-fmx5m3lg8oi-unsplash-1024x576.jpg)

**When autonomous software development company Blitzy rewrote the Linux Bluetooth stack**, BlueZ, from C to Rust, 4,339 tests passed without a single failure, and another 27 were marked as ignored. Yet the company’s own [project documentation](https://github.com/Blitzy-Sandbox/blitzy-bluez/blob/blitzy-f8bb386e-3c8b-4390-9101-fe00403e916e/blitzy/documentation/Project%20Guide.md) estimates another 120 hours of engineering work, including hardware integration testing and performance benchmarking against the original C implementation.

As AI agents make large-scale migrations from C and C++ to memory-safe languages such as Rust more feasible, preserving decades of accumulated business logic and undocumented dependencies remains a challenge.

> “Most of the unwritten rules aren’t actually unwritten.”

“Most of the unwritten rules aren’t actually unwritten,” [Neeraj Deshmukh](https://www.linkedin.com/in/neerajdeshmukh/), field CTO of Blitzy, tells *The New Stack*. “They’re just distributed across code and processes — like in a batch schedule that decides what runs before reconciliation, in a config file, in a copybook or header shared by 300 programs, and in a commit from 2009 that explains why a particular rounding step exists.”

## Building a software world model

Blitzy reverse-engineers an organization’s codebase into what it calls a persistent software world model, using deterministic static analysis to establish a knowledge graph’s structure before introducing LLMs to interpret the underlying business logic. Models from different families cross-check one another’s findings, while an ontology schema requires every relationship in the graph to cite the repository, commit, file, and line of code supporting it.

Rather than retrieving source files based on semantic similarity, individual agents query the shared graph for specific dependencies and business rules. According to Deshmukh, malformed queries fail without returning speculative results.

During Blitzy’s [rewrite of dnsmasq](https://blitzy.com/blog/c-to-rust-in-3-days-blitzy-autonomously-rewrote-dnsmasq), reverse engineering revealed error handling that relied on C return codes and the global errno variable, requiring engineers to decide how to preserve that behavior in Rust.

Engineers determine which behaviors to preserve and which to correct before code generation begins. Subject-matter experts can also supplement the graph with business rules that cannot be recovered from source code.

## Proving parity, not passing tests

“When the AI that writes the code also writes the tests, passing tests can just mean the code agrees with itself,” Deshmukh tells *The New Stack*. “Functional parity has to be proven against the legacy system’s real behavior.”

> “Functional parity has to be proven against the legacy system’s real behavior.”

For its [Rust implementation of zlib](https://blitzy.com/blog/zip-with-blitzy-zlib), Blitzy ported the original C library’s test/example.c and test/infcover.c test harnesses. The rewritten library prohibits unsafe code in the core Rust crate and confines unsafe operations to a foreign function interface (FFI) boundary crate, providing a C-compatible shared library, libz. so, intended to work with existing applications without requiring source code changes.so, intended to work with existing applications without requiring source code changes.

Blitzy allows engineers to restrict agents to compatibility-only migrations, deferring architectural changes to separate projects. Deshmukh recommends differential testing using historical production inputs and outputs from the legacy system to evaluate the rewritten implementation.

## Where autonomous validation stops

Blitzy’s BlueZ rewrite implemented 51 D-Bus interfaces, but runtime compatibility with the original C implementation remains unverified. Although agents produced benchmark suites, Blitzy’s CI environment lacked the Bluetooth hardware needed to determine whether the rewrite meets its latency and throughput requirements.

The [project guide](https://github.com/Blitzy-Sandbox/blitzy-bluez/blob/blitzy-f8bb386e-3c8b-4390-9101-fe00403e916e/blitzy/documentation/Project%20Guide.md) also identifies 272 unsafe Rust blocks confined to FFI boundary modules that still require a manual security audit on target hardware.

> “In a tuned system, the regression you don’t measure is the one that gets you paged at 3 a.m.”

“In a tuned system, the regression you don’t measure is the one that gets you paged at 3 a.m.,” Deshmukh tells *The New Stack.*“Benchmarks against the original, on production-shaped load, need to be run before the merge, not after go-live.”

## Approval becomes the bottleneck

Engineers approve Blitzy’s action plan before agents begin generating code and retain responsibility for merging pull requests. Each run produces a project guide detailing the outstanding engineering work and estimated time to completion.

“And as understanding gets faster, approval becomes the bottleneck, so the right move is to staff and design for review instead of pretending it can be skipped,” he says.

The post [AI rewrote legacy code and passed 4,339 tests — but the job wasn’t done](https://thenewstack.io/ai-agents-rust-migration/) appeared first on [The New Stack](https://thenewstack.io).