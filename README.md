# ALAN-1: a 3:1 gated-linear-state / attention hybrid, trained from scratch

> Public benchmark showcase. **No weights and no training code are published here.**

ALAN-1 by ALAN AI replaces three of every four attention layers with a gated linear-state mixer
(`LLLALLLALLLALLLA`, 370.51M parameters) and keeps grouped-query attention in the fourth.
It is compared against an all-attention Transformer with a near-identical budget (370.31M).
Both models receive the same post-training data and step budget, the same evaluation prompts,
and the same decoding settings.

## Blind evaluation (every cell measured; no placeholders)

| Benchmark | ALAN-1 (previous) | ALAN-1 (updated) | Transformer baseline (previous) | Transformer baseline (updated) |
|---|---|---|---|---|
| GSM8K-style math (exact accuracy %) | 0.0 | 2.0 | 0.0 | 2.0 |
| HumanEval-style Python (pass@1 %) | 0.0 | 0.0 | 0.0 | 0.0 |
| CFQ-style compositional reasoning (%) | 3.3 | 3.3 | 6.7 | 3.3 |
| CFG / JSON compliance (%) | 0.0 | 3.3 | 0.0 | 0.0 |
| Multiple-choice log-likelihood (acc_norm %) | 46.7 | 46.7 | 43.3 | 40.0 |
| Needle-in-a-Haystack (mean %) | 0.0 | 0.0 | 0.0 | 0.0 |

Training-test contamination: **0.0% (0/230 items)**.

| Category | ALAN-1 (previous) | ALAN-1 (updated) | Transformer baseline (previous) | Transformer baseline (updated) |
|---|---|---|---|---|
| science | 70.0 | 70.0 | 60.0 | 55.0 |
| logic | 25.0 | 30.0 | 25.0 | 30.0 |
| commonsense | 45.0 | 40.0 | 45.0 | 35.0 |

## Inference cache and speed (NVIDIA GeForce RTX 5070 Ti)

| Prompt | Decode tok/s (hybrid / baseline) | Speed-up | Cache MB (hybrid / baseline) | Cache reduction | Peak GPU MB (hybrid / baseline) | Prefill tok/s (hybrid / baseline) |
|---|---|---|---|---|---|---|
| 1024 | 73.2 / 83.0 | 0.88x | 7.5 / 18.0 | 2.40x | 840 / 847 | 42,725 / 38,515 |
| 2048 | 72.1 / 82.1 | 0.88x | 11.5 / 34.0 | 2.96x | 889 / 901 | 64,796 / 74,157 |
| 4096 | 75.0 / 90.0 | 0.83x | 19.5 / 66.0 | 3.38x | 985 / 1,009 | 69,195 / 64,374 |
| 8192 | 71.4 / 87.4 | 0.82x | 35.5 / 130.0 | 3.66x | 1,179 / 1,229 | 59,514 / 57,844 |
| 1024 | 73.2 / 83.0 | 416.9 / 327.0 | 5.69x / 3.94x | 1.27x | 7.5 / 18.0 | 100% / 100% |
| 2048 | 72.1 / 82.1 | 383.3 / 246.8 | 5.32x / 3.01x | 1.55x | 11.5 / 34.0 | 100% / 100% |
| 4096 | 75.0 / 90.0 | 331.1 / 164.9 | 4.41x / 1.83x | 2.01x | 19.5 / 66.0 | 100% / 100% |
| 8192 | 71.4 / 87.4 | 248.8 / 101.4 | 3.48x / 1.16x | 2.45x | 35.5 / 130.0 | 100% / 100% |

## Decode acceleration: CUDA-graph path (same weights; identical decoder for ALAN-1 and the Transformer)

| Prompt | Eager decode tok/s (hybrid / baseline) | CUDA-graph decode tok/s (hybrid / baseline) | Graph speed-up vs eager (hybrid / baseline) | Hybrid vs Transformer (graph) | Cache MB (hybrid / baseline) | Token match vs eager (hybrid / baseline) |
|---|---|---|---|---|---|---|
| 1024 | 73.2 / 83.0 | 416.9 / 327.0 | 5.69x / 3.94x | 1.27x | 7.5 / 18.0 | 100% / 100% |
| 2048 | 72.1 / 82.1 | 383.3 / 246.8 | 5.32x / 3.01x | 1.55x | 11.5 / 34.0 | 100% / 100% |
| 4096 | 75.0 / 90.0 | 331.1 / 164.9 | 4.41x / 1.83x | 2.01x | 19.5 / 66.0 | 100% / 100% |
| 8192 | 71.4 / 87.4 | 248.8 / 101.4 | 3.48x / 1.16x | 2.45x | 35.5 / 130.0 | 100% / 100% |

Both models go through the same decoder code, precision, graph capture, warm-up and hardware (no model-specific tuning),
and each is verified token for token against its own eager output. GPUs use this path automatically; CPUs use the eager
path. Absolute speeds vary with GPU clocks and background load.

![Benchmark chart](alan_1_benchmark.png)
![Evaluation chart](alan_1_eval_chart.png)

## Honest caveats

- Small models, small benchmarks: differences of a few points are not statistically conclusive.
- The Transformer baseline had a shorter pre-training budget than ALAN-1 (see the benchmark
  report); the post-training update in this release gives both models the identical data and
  step budget.
- In the eager PyTorch implementation decode is slower than the Transformer's; the CUDA-graph path above removes most of that overhead on GPUs (verified token-for-token against the eager path), and the cache advantage is unchanged.
- The "previous" columns were re-measured on this machine (bf16, greedy) with the same items; they differ
  from the earlier RTX 4090 report by at most one item per benchmark (kernel-level numerical differences
  flip individual greedy outputs).
- The SFT update targets code, JSON, multi-step arithmetic/logic and context retrieval. On the blind
  benchmark (task families disjoint from the SFT data) it leaves ALAN-1 level with its previous scores; the
  gains show up on held-out items from the trained task families and in the live demo. It also raises
  FineWeb-Edu loss for both models (see the benchmark report).
- Needle-in-a-Haystack, HumanEval-style Python and compositional scores are at or near 0% for both models
  at this scale.

## Reports

- [Blind evaluation report](alan_1_eval_report.md) (fixed seed, 8-gram contamination filter)
- [Benchmark report](alan_1_benchmark_report.md) (cache, throughput, validation loss)

## Access

A protected live demo is available to investors and reviewers on request (access code required).

© ALAN AI, PBC
