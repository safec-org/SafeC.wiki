# Benchmarks

[Home](Home) · [한국어](Benchmarks-ko) · **[Official benchmark data and methodology](https://safec-org.github.io/safec-docs/benchmarks.html)**

The project publishes systems, server, DSP and machine-learning training/inference benchmarks across CPUs and GPUs.

## Reading benchmark results

- Figures are **project-reported**, not independently certified.
- Compare CPU/GPU, versions, optimization flags, precision, batch size and algorithm.
- Arena allocation compared with conventional per-object allocation is a **different allocation strategy**, not a universal language speedup.
- Tiny ML benchmarks may be dominated by framework and launch overhead.
- Some PyTorch / MLX results exceed SafeC under particular configurations; benchmark leadership is workload-dependent.

The published report includes near-C results in recursive Fibonacci, a region-optimized binary tree test, and ML measurements on NVIDIA H200, AMD MI100 and Apple M1 Pro. **Consult the canonical report for current numbers**, test source, and limitations; this page intentionally avoids freezing cherry-picked performance claims.

## Reproduction checklist

1. Record hardware, OS, compiler/framework versions, input data, precision and optimization settings.
2. Share runnable benchmark sources and exact commands.
3. Use comparable memory management and mathematical workloads where possible.
4. Link PRs and raw results when proposing updates to the wiki.

[Repository](https://github.com/safec-org/SafeC) · [Issues](https://github.com/safec-org/SafeC/issues)
