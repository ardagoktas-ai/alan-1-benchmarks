# ALAN — ALAN-1 Benchmark Report

ALAN-1 (3 gated linear-state mixers : 1 grouped-query attention layer) versus an all-attention Transformer baseline with a near-identical parameter budget.

## Models

| Model | Layer pattern (L = gated linear state, A = attention) | Parameters | Training |
|---|---|---|---|
| ALAN-1 hybrid | `LLLALLLALLLALLLA` | 370.51M | 4500 steps (Stage 1) + 2500 steps (Stage 2) |
| Transformer baseline | `AAAAAAAAAAAAAAAA` | 370.31M | 1000 steps (Stage 1) |

## Validation loss

Like-for-like re-evaluation on the cached FineWeb-Edu held-out set:

| Checkpoint | FineWeb-Edu val loss |
|---|---|
| ALAN-1 Stage 1 (backup) | 3.5452 |
| ALAN-1 current checkpoint | 3.4409 |
| Transformer baseline | 6.3802 |

Matched-step comparison from the training logs (step 1000, identical data order and LR schedule):

| Metric | ALAN-1 hybrid | Transformer baseline |
|---|---|---|
| Val loss | 3.4960 | 4.1048 |
| Train loss (last 20-step mean) | 3.0998 | 4.1437 |
| Mean training throughput (tok/s) | 35,385 | 95,410 |

Stage-2 mid-training (2500 steps, Cosmopedia + Alpaca validation mix): val loss 2.6966 -> 2.3833.

## Autoregressive generation with caching

Each prompt is prefilled, then 128 tokens are generated step by step (batch 1, greedy, bfloat16 weights, eager PyTorch). The hybrid keeps a standard KV cache only in its attention layers; its linear-state layers keep a fixed `[1, H, D, D]` FP32 state whose size does not depend on the context length.

| Prompt | Decode tok/s (hybrid / baseline) | Speed-up | Cache MB (hybrid / baseline) | Cache reduction | Peak GPU MB (hybrid / baseline) | Prefill tok/s (hybrid / baseline) |
|---|---|---|---|---|---|---|
| 1024 | 58.1 / 71.4 | 0.81x | 7.5 / 18.0 | 2.40x | 816 / 822 | 30,068 / 61,194 |
| 2048 | 58.5 / 72.0 | 0.81x | 11.5 / 34.0 | 2.96x | 865 / 878 | 62,554 / 108,748 |
| 4096 | 58.7 / 72.6 | 0.81x | 19.5 / 66.0 | 3.38x | 961 / 985 | 107,636 / 123,226 |
| 8192 | 58.6 / 71.3 | 0.82x | 35.5 / 130.0 | 3.66x | 1,154 / 1,205 | 108,787 / 112,293 |

At a 8192-token prompt the hybrid cache is 35.5 MB (32.5 MB KV + 3.00 MB state) versus 130.0 MB for the Transformer.

Notes: prompts are random token ids (speed and memory are content-independent); contexts above the trained length use NTK-scaled RoPE for both models, and no quality evaluation is made at those lengths. Cache MB is the exact size of the pre-allocated buffers; peak GPU MB also includes weights and activations.

Hardware: NVIDIA GeForce RTX 4090.

![Benchmark chart](alan_1_benchmark.png)

© ALAN
