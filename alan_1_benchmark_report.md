# ALAN — ALAN-1 Benchmark Report

ALAN-1 (3 gated linear-state mixers : 1 grouped-query attention layer) versus an all-attention Transformer baseline with a near-identical parameter budget.

## Models

| Model | Layer pattern (L = gated linear state, A = attention) | Parameters | Training |
|---|---|---|---|
| ALAN-1 hybrid | `LLLALLLALLLALLLA` | 370.51M | 4500 steps (Stage 1) + 2500 steps (Stage 2) + 350 steps distilled SFT (Stage 3) + 220 steps targeted SFT update (Stage 4, identical data and steps for both models) |
| Transformer baseline | `AAAAAAAAAAAAAAAA` | 370.31M | 1000 steps (Stage 1) + 450 steps distilled SFT (Stage 3) + 220 steps targeted SFT update (Stage 4, identical data and steps for both models) |

## Validation loss

Like-for-like re-evaluation on the cached FineWeb-Edu held-out set:

| Checkpoint | FineWeb-Edu val loss |
|---|---|
| ALAN-1 Stage 1 (backup) (carried forward from the original run; that checkpoint is not on this machine) | 3.5452 |
| ALAN-1 previous checkpoint (before the SFT update) | 3.4409 |
| ALAN-1 updated checkpoint (after the SFT update) | 3.5936 |
| Transformer baseline previous checkpoint (before the SFT update) | 6.3802 |
| Transformer baseline updated checkpoint (after the SFT update) | 6.6386 |

Both checkpoints in the first rows were already post-trained with distilled SFT (checkpoint metadata, stage 3), which raises language-model loss on web text; that is why the baseline's FineWeb-Edu loss here is far above its step-1000 training-log value. The SFT update shifts both models further toward instruction data in the same way, so their web-text loss rises while task behaviour improves.

Matched-step comparison from the original training logs (step 1000, identical data order and LR schedule; carried forward from the verified report because the CSV logs are not on this machine):

| Metric | ALAN-1 hybrid | Transformer baseline |
|---|---|---|
| Val loss | 3.4960 | 4.1048 |
| Train loss (last 20-step mean) | 3.0998 | 4.1437 |
| Mean training throughput (tok/s) | 35,385 | 95,410 |

Stage-2 mid-training (2500 steps, Cosmopedia + Alpaca validation mix): val loss 2.6966 -> 2.3833.

## Autoregressive generation with caching

Each prompt is prefilled, then 128 tokens are generated step by step (batch 1, greedy, bfloat16 weights, eager PyTorch; speeds are the median of 5 runs). The hybrid keeps a standard KV cache only in its attention layers; its linear-state layers keep a fixed `[1, H, D, D]` FP32 state whose size does not depend on the context length.

| Prompt | Decode tok/s (hybrid / baseline) | Speed-up | Cache MB (hybrid / baseline) | Cache reduction | Peak GPU MB (hybrid / baseline) | Prefill tok/s (hybrid / baseline) |
|---|---|---|---|---|---|---|
| 1024 | 73.2 / 83.0 | 0.88x | 7.5 / 18.0 | 2.40x | 840 / 847 | 42,725 / 38,515 |
| 2048 | 72.1 / 82.1 | 0.88x | 11.5 / 34.0 | 2.96x | 889 / 901 | 64,796 / 74,157 |
| 4096 | 75.0 / 90.0 | 0.83x | 19.5 / 66.0 | 3.38x | 985 / 1,009 | 69,195 / 64,374 |
| 8192 | 71.4 / 87.4 | 0.82x | 35.5 / 130.0 | 3.66x | 1,179 / 1,229 | 59,514 / 57,844 |

At a 8192-token prompt the hybrid cache is 35.5 MB (32.5 MB KV + 3.00 MB state) versus 130.0 MB for the Transformer.

## CUDA-graph decode path (GPU)

The same weights decoded through the production CUDA-graph decoder (all per-token state in pre-allocated buffers, one graph replay per token; batch 1, greedy, bfloat16, median of 5 runs). Fairness: ALAN-1 and the Transformer baseline run through the identical decoder code, precision, graph capture, warm-up and hardware, with no model-specific tuning, and both are checked token for token against their own eager output. On CPUs (for example the live demo Space) the eager path above is used automatically.

| Prompt | Eager decode tok/s (hybrid / baseline) | CUDA-graph decode tok/s (hybrid / baseline) | Graph speed-up vs eager (hybrid / baseline) | Hybrid vs Transformer (graph) | Cache MB (hybrid / baseline) | Token match vs eager (hybrid / baseline) |
|---|---|---|---|---|---|---|
| 1024 | 73.2 / 83.0 | 416.9 / 327.0 | 5.69x / 3.94x | 1.27x | 7.5 / 18.0 | 100% / 100% |
| 2048 | 72.1 / 82.1 | 383.3 / 246.8 | 5.32x / 3.01x | 1.55x | 11.5 / 34.0 | 100% / 100% |
| 4096 | 75.0 / 90.0 | 331.1 / 164.9 | 4.41x / 1.83x | 2.01x | 19.5 / 66.0 | 100% / 100% |
| 8192 | 71.4 / 87.4 | 248.8 / 101.4 | 3.48x / 1.16x | 2.45x | 35.5 / 130.0 | 100% / 100% |

At 8192 tokens ALAN-1 decodes 248.8 tok/s versus 101.4 tok/s for the Transformer on this path (2.45x) while keeping the cache at 35.5 MB versus 130.0 MB. Absolute speeds vary with GPU clocks and background load (an earlier lab run on a busier machine measured 154.1 vs 67.4 tok/s, 2.29x, at 8192 tokens; the ordering and the widening gap with context length were the same).

Notes: prompts are random token ids (speed and memory are content-independent); contexts above the trained length use NTK-scaled RoPE for both models, and no quality evaluation is made at those lengths. Cache MB is the exact size of the pre-allocated buffers; peak GPU MB also includes weights and activations.

Hardware: NVIDIA GeForce RTX 5070 Ti.

![Benchmark chart](alan_1_benchmark.png)

© ALAN AI, PBC
