# ALAN-1: a 3:1 gated-linear-state / attention hybrid, trained from scratch

> Public benchmark showcase. **No weights and no training code are published here.**

ALAN-1 by ALAN replaces three of every four attention layers with a gated linear-state mixer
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
| 1024 | 64.5 / 69.8 | 0.92x | 7.5 / 18.0 | 2.40x | 840 / 847 | 46,664 / 47,680 |
| 2048 | 69.5 / 79.8 | 0.87x | 11.5 / 34.0 | 2.96x | 889 / 901 | 48,661 / 75,205 |
| 4096 | 69.5 / 78.0 | 0.89x | 19.5 / 66.0 | 3.38x | 985 / 1,009 | 71,664 / 71,479 |
| 8192 | 60.2 / 80.1 | 0.75x | 35.5 / 130.0 | 3.66x | 1,179 / 1,229 | 66,670 / 59,499 |

![Benchmark chart](alan_1_benchmark.png)
![Evaluation chart](alan_1_eval_chart.png)

## Honest caveats

- Small models, small benchmarks: differences of a few points are not statistically conclusive.
- The Transformer baseline had a shorter pre-training budget than ALAN-1 (see the benchmark
  report); the post-training update in this release gives both models the identical data and
  step budget.
- Decode is slower than the Transformer in this eager PyTorch implementation; the gain is memory.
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

(c) ALAN - owner: ardagoktas-ai
