# ALAN — ALAN-1 Blind Evaluation Report

Evaluation seed: `20261214` (all parameterized items are regenerated from this seed; no item comes from a public benchmark).

## Models

| Model | Parameters | Layer pattern |
|---|---|---|
| ALAN-1 (previous) | 370.51M | `LLLALLLALLLALLLA` |
| ALAN-1 (updated) | 370.51M | `LLLALLLALLLALLLA` |
| Transformer baseline (previous) | 370.31M | `AAAAAAAAAAAAAAAA` |
| Transformer baseline (updated) | 370.31M | `AAAAAAAAAAAAAAAA` |

## Benchmark scores

| Benchmark | ALAN-1 (previous) | ALAN-1 (updated) | Transformer baseline (previous) | Transformer baseline (updated) |
|---|---|---|---|---|
| GSM8K-style math (exact accuracy %) | 0.0 | 2.0 | 0.0 | 2.0 |
| HumanEval-style Python (pass@1 %) | 0.0 | 0.0 | 0.0 | 0.0 |
| CFQ-style compositional reasoning (%) | 3.3 | 3.3 | 6.7 | 3.3 |
| CFG / JSON compliance (%) | 0.0 | 3.3 | 0.0 | 0.0 |
| Multiple-choice log-likelihood (acc_norm %) | 46.7 | 46.7 | 43.3 | 40.0 |
| Needle-in-a-Haystack (mean %) | 0.0 | 0.0 | 0.0 | 0.0 |

### Multiple-choice breakdown

| Category | ALAN-1 (previous) | ALAN-1 (updated) | Transformer baseline (previous) | Transformer baseline (updated) |
|---|---|---|---|---|
| science | 70.0 | 70.0 | 60.0 | 55.0 |
| logic | 25.0 | 30.0 | 25.0 | 30.0 |
| commonsense | 45.0 | 40.0 | 45.0 | 35.0 |

### Needle-in-a-Haystack by context length

| Context | ALAN-1 (previous) acc % / peak VRAM MB | ALAN-1 (updated) acc % / peak VRAM MB | Transformer baseline (previous) acc % / peak VRAM MB | Transformer baseline (updated) acc % / peak VRAM MB |
|---|---|---|---|---|
| 1024 | 0 / 845 | 0 / 845 | 0 / 841 | 0 / 841 |
| 2048 | 0 / 900 | 0 / 900 | 0 / 897 | 0 / 897 |
| 4096 | 0 / 1,009 | 0 / 1,009 | 0 / 1,007 | 0 / 1,007 |
| 8192 | 0 / 1,227 | 0 / 1,227 | 0 / 1,227 | 0 / 1,227 |

## Contamination check

Method: word-level 8-gram overlap of every evaluation prompt against all records of `data/alan_all_post_training_union.jsonl` (items shorter than 8 words: whole-text containment).

| Benchmark | Candidates generated | Overlapping (discarded) | Final items |
|---|---|---|---|
| gsm8k | 150 | 3 | 50 |
| humaneval | 90 | 0 | 30 |
| cfq | 90 | 0 | 30 |
| cfg | 90 | 11 | 30 |
| mc | 100 | 0 | 60 |
| judge | 34 | 0 | 30 |

Raw candidate overlap before filtering: 14/554.
**Final training-test contamination: 0.0% (0/230 items).**

Notes: greedy decoding (repetition penalty 1.0), chat-formatted prompts (`User: ...\nAssistant:`). Code is executed in an isolated subprocess with a 10 s timeout. The 8192-token needle prompt reserves 24 tokens for the answer.

![ALAN-1 evaluation chart](alan_1_eval_chart.png)

© ALAN AI, PBC
