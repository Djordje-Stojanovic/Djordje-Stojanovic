### Djordje Stojanovic

GPU inference, low-level systems, Blackwell (GB10) tuning, and agentic engineering tooling.

#### Featured Work
- **[dgx-spark-inferencetune](https://github.com/Djordje-Stojanovic/dgx-spark-inferencetune)** - Public 3-patch vLLM recipe for `Qwen4-35B-A3B` on a single NVIDIA DGX Spark (GB10): **100.2 tok/s** c1 (+62%), **284.2 tok/s** c10, **85.0 tok/s** at 100K context, **2.65M FP8 KV cache** at **0.0247 KLD** vs BF16, 16/16 NIAH to 250K, zero custom CUDA.
- **Spark Arena #1** ([`sub1796609670356`](https://spark-arena.com/benchmark/sub1796609670356)) - 108.7 tok/s c1 / 280.4 tok/s c10 / 212.6 tok/s at 100K on a single GB10 (in-progress custom heavy recipe).
- **[Sigmaskills](https://github.com/Djordje-Stojanovic/Sigmaskills)** - Reusable agent workflows for high-throughput autonomous engineering, benchmarking, and code verification.

#### Focus
- Speculative decoding (`DFlash2`), FP8 / NVFP4 serving, KV-cache efficiency, and SM121a / Blackwell kernels.
- Self-hosted GPU homelab automation, multi-agent orchestration, and custom low-level systems work (23k+ contributions/yr across public & private repos).
- Reproducible receipts over claims: every speedup ships with raw benchmark CSVs and BF16 KLD verification.

[NVIDIA Developer Forum](https://forums.developer.nvidia.com/u/djordjestojanovic1992/) · [Spark Arena](https://spark-arena.com/benchmark/sub1796609670356)
