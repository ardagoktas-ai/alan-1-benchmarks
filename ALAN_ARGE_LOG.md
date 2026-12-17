# ALAN Ar-Ge: research progress log

Public summary of **ALAN**'s internal R&D lab. Production **ALAN-1 by ALAN** is unchanged. Experiments run on a ~15M-parameter
micro model so ideas can be benchmarked in minutes; results are indicative and must be re-validated at production scale.
No code, formulas or weights are published here.

## Experiment 001 (2026-12-18): decode acceleration and longer-context scaling

Hardware: NVIDIA GeForce RTX 5070 Ti. Batch 1, greedy decoding, 128 generated tokens, median of 5 runs. Micro model: 15.47M parameters.

| Context (tokens) | Baseline decode tok/s | Candidate decode tok/s | Speed-up | Baseline cache MB | Candidate cache MB |
|---|---|---|---|---|---|
| 512 | 60.3 | 1,132.3 | 18.77x | 0.59 | 0.59 |
| 1024 | 54.1 | 1,014.3 | 18.77x | 0.84 | 0.84 |
| 2048 | 57.5 | 880.4 | 15.31x | 1.34 | 1.34 |
| 4096 | 52.6 | 723.1 | 13.74x | 2.34 | 2.34 |

Output equivalence: the candidate path reproduces the baseline's greedy tokens exactly (100.0% fp32, 100.0% bf16).

| Evaluation length | Baseline validation loss | Candidate validation loss | Change |
|---|---|---|---|
| 512 tokens (1x the training length) | 5.5682 | 5.5682 | +0.0000 |
| 1024 tokens (2x the training length) | 5.5640 | 5.5639 | -0.0002 |
| 2048 tokens (4x the training length) | 5.5691 | 5.5712 | +0.0022 |

## Experiment 002: the same candidate path on production-size weights (read-only lab measurement)

Hardware: NVIDIA GeForce RTX 5070 Ti. bf16, batch 1, greedy, 128 generated tokens, median of 5 runs. Production weights were only read; production is unchanged.

| Context (tokens) | ALAN-1 baseline path tok/s | ALAN-1 candidate path tok/s | Transformer baseline path tok/s | Transformer candidate path tok/s | Cache MB (ALAN-1 / Transformer) |
|---|---|---|---|---|---|
| 1024 | 51.6 | 274.6 | 26.6 | 214.8 | 7.5 / 18.0 |
| 2048 | 29.4 | 270.5 | 24.7 | 185.2 | 11.5 / 34.0 |
| 4096 | 23.9 | 218.8 | 25.6 | 121.6 | 19.5 / 66.0 |
| 8192 | 29.5 | 154.1 | 25.3 | 67.4 | 35.5 / 130.0 |

Output equivalence with the baseline path: ALAN-1 100%, Transformer baseline 100% of generated tokens identical.
Status: validated end to end (Experiment 003) and shipped to production for GPUs; CPUs keep the verified eager path.

## Experiment 003: validation of the candidate path (gate for production)

Official evaluation items (contamination 0.0% (0/230)), needle-in-a-haystack up to 8192 tokens and held-out demo tasks, greedy decoding, for both models: **640 of 640 generated sequences identical** to the baseline path, with identical scores. Robustness checks (300 repeated runs, interleaved decoders, memory stability, capacity edges, varied prompt lengths) and sampling support also passed. Result: shipped to production on GPUs; CPUs keep the verified baseline path.

![ALAN Ar-Ge experiment 001](alan_arge_chart.png)

Longer-context loss: no measurable difference at this scale, so that part of the experiment is inconclusive (the micro model is too lightly trained for its loss to depend on context length).
Caveats: single seed and short training for Experiment 001; Experiment 002 is a read-only lab measurement on production-size weights and is not shipped.

© ALAN AI, PBC
