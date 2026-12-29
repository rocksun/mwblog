![Nvidia hardware](https://cdn.thenewstack.io/media/2026/12/bfb7fb7c-dao-hi-u-mawuy34pakc-unsplash-1-1024x576.jpg)

**On Wednesday, VectorWare published its first performance benchmarks for running ordinary Rust code on Nvidia GPUs.**

The startup says that after making two changes to [hyalite](https://github.com/Psy-Fer/hyalite?), an open source Rust library originally written for CPUs, it outperformed a highly optimized CUDA library by up to 18%.

VectorWare benchmarked hyalite against [CUDASW++ 4.0](https://github.com/asbschmidt/CUDASW4), a library developed by researchers at Germany’s Johannes Gutenberg University Mainz in cooperation with Nvidia engineers. While CUDASW++ has separate implementations customized to different generations of Nvidia GPUs, [VectorWare ran the same Rust code across all of the five GPU models it tested](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust).

> The unmodified version of hyalite had actually run slower on an Nvidia GPU than it did on a CPU…

The unmodified version of hyalite had actually run slower on an Nvidia GPU than it did on a CPU, according to the company.

## One Rust build wins

Both hyalite and CUDASW++ implement the Smith-Waterman algorithm, which researchers use to search large protein databases for similar sequences. With its Hopper architecture, Nvidia established a set of hardware instructions called DPX to accelerate algorithms like Smith-Waterman.

In a [2024 paper published in BMC Bioinformatics](https://link.springer.com/article/10.1186/s12859-024-05965-6), the CUDASW++ researchers noted the way they incorporated the instructions into the library. The same datasets and search queries from the paper were used by  VectorWare, expanding testing from a single GPU of each model to dozens of each to account for variations in hardware performance.

> …the team saw improvements to power efficiency as well with hyalite reportedly drawing between 6% and 14% less power than CUDASW++ on the H100, B200 and A100 at identical clock speeds.

The company’s benchmarks put hyalite 16% ahead of CUDASW++ on both Nvidia’s H100 and B200, with smaller gains of 6% on the L40S and 4% on the A100. The most notable improvement came on the GB10 powering Nvidia’s DGX Spark, indicating hyalite was 18% faster. In addition, the team saw improvements to power efficiency as well with hyalite reportedly drawing between 6% and 14% less power than CUDASW++ on the H100, B200 and A100 at identical clock speeds.

## Benchmark caveats

These figures come from VectorWare’s own testing and cover only the core database search, however, the original CUDASW++ researchers also published separate results that accounted for the overhead of transferring data between the CPU and GPU, among other operations.

VectorWare hasn’t published equivalent end-to-end benchmarks, which does make it difficult to fully conclude how much of the reported 18% performance gain would carry over to a full application.

## Portable SIMD unlocks the GPU

Part of the reason hyalite initially ran slower on the GPU had to do with how the library handles single instruction, multiple data (SIMD) operations, which allow processors to perform the same calculation on multiple values simultaneously.

According to [hyalite’s GitHub repository](https://github.com/Psy-Fer/hyalite), the library supports SIMD instructions for x86-64 and Arm processors, falling back to processing one value at a time on unsupported architectures; that included Nvidia GPUs.

VectorWare has spent the past year bringing features of Rust’s standard library, including threading and asynchronous programming, to GPUs. Its implementation assigns each Rust thread to a group of 32 Nvidia GPU threads, called a warp. Without SIMD, most of those 32 lanes go unused.

To address this, VectorWare switched hyalite to Rust’s [portable SIMD API](https://doc.rust-lang.org/std/simd/index.html), which is a trial feature that’s currently limited to nightly builds of Rust. The startup also adopted CUDASW++’s method of comparing multiple protein sequences concurrently to keep more GPU threads occupied.

Both changes relied on Rust’s `std::thread` and `std::simd` modules, with no GPU-specific instructions or, `unsafe` blocks, the company says. Combined, they also made hyalite more than three times faster on the CPU.

## BLAKE3 hashing triples on GPU

VectorWare reported similar results with [BLAKE3](https://github.com/BLAKE3-team/BLAKE3), a cryptographic hash function whose Rust implementation also relies on CPU-specific SIMD instructions.

Switching to portable SIMD alone brought hashing throughput on the DGX Spark’s GPU to 76.8 GB per second, compared with 31.3 GB per second on its CPU. Further improvements to how threads distributed work and accessed memory raised GPU throughput to 103.3 GB per second.

The company says it’s working on automatically translating CPU-specific SIMD instructions into portable SIMD, reducing the need to manually rewrite that portion of accessible Rust libraries.

## What it means for agents

VectorWare believes its approach could make GPU programming more accessible to AI coding agents that are already competent at enhancing CPU code.

> “AI coding agents are especially well suited to this kind of work because they are very good at writing CPU code.”

“AI coding agents are especially well suited to this kind of work because they are very good at writing CPU code,” the company wrote Wednesday.

Both [GitHub and Anthropic have used their own coding agents](https://thenewstack.io/github-copilot-anthropic-rust-migration/) for large-scale Rust rewrites. VectorWare, however, didn’t disclose whether it used coding agents to optimize either hyalite or BLAKE3.

There’s also little indication yet of how these performance gains would translate to AI workloads. Despite reporting a 16% improvement on both Nvidia’s H100 and B200, VectorWare has yet to publish benchmarks for training or running AI models. The startup says it plans to share those results in future posts.

The post [Ordinary Rust beat hand-tuned CUDA by up to 18% on Nvidia GPUs — but there’s a catch](https://thenewstack.io/rust-beats-cuda-gpus/) appeared first on [The New Stack](https://thenewstack.io).