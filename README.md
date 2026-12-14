# ALAN-1: a 3:1 gated-linear-state / attention hybrid, trained from scratch

> Public benchmark showcase. **No weights and no training code are published here.**

ALAN-1 replaces three of every four attention layers with a gated linear-state mixer
(`LLLALLLALLLALLLA`, 370.51M parameters) and keeps grouped-query attention in the fourth.
It is compared against an all-attention Transformer with a near-identical budget (370.31M).

## Headline results (verified, blind evaluation)

| Metric | ALAN-1 hybrid (370.51M) | Transformer (370.31M) |
|---|---|---|
| Inference cache @ 8192 tokens | **35.5 MB** | 130.0 MB (**3.66x** reduction) |
| Multiple-choice (acc_norm, n=60) | **46.7%** | 43.3% |
| Science sub-benchmark (n=20) | **70.0%** | 60.0% |
| Training-test contamination | **0.0%** (0/230 items) | - |
| Decode speed @ 8192 tokens (RTX 4090, eager) | 58.6 tok/s | 71.3 tok/s (0.82x) |

![Benchmark chart](alan_1_benchmark.png)
![Evaluation chart](alan_1_eval_chart.png)

## Honest caveats

- Small models, small benchmarks: differences of a few points are not statistically conclusive.
- The Transformer baseline was trained for 1,000 steps vs. 7,000 for ALAN-1; the like-for-like
  step-1000 validation loss is 3.4960 (ALAN-1) vs. 4.1048 (Transformer).
- Both models score 0% on needle-in-a-haystack, HumanEval-style and JSON-compliance tests.
- Decode is slower than the Transformer in this eager PyTorch implementation; the gain is memory.

## Reports

- [Blind evaluation report](alan_1_eval_report.md) (seed `20261214`, 8-gram contamination filter)
- [Benchmark report](alan_1_benchmark_report.md) (cache, throughput, validation loss)

## Access

A protected live demo is available to investors and reviewers on request (access code required).

(c) ALAN - owner: ardagoktas-ai
